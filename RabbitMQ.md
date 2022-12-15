# Instalacja docker

Przykładowa konfiguracja `docker-compose`

```yaml
my-rabbitmq:
    container_name: 'my-rabbitmq'
    build: rabbitmq
    ports:
        - 5672:5672
        - 15672:15672
    environment:
        RABBITMQ_DEFAULT_USER: rabbitmq
        RABBITMQ_DEFAULT_PASS: qwerty123
    volumes:
        - ./_docker/rabbitmq/data/:/var/lib/rabbitmq/
        - ./_docker/rabbitmq/log/:/var/log/rabbitmq/
    networks:
        - my_network
```

Nadpisanie obrazu rabbitmq w celu uruchomienia skryptu do inicjalizacji użytkowników:

```docker
FROM rabbitmq:3-management-alpine

ENV RABBITMQ_PID_FILE /var/lib/rabbitmq/mnesia/rabbitmq

ADD init.sh /init.sh
RUN chmod +x /init.sh

CMD ["/init.sh"]
```

Skrypt do utworzenia automatycznego domyślnych użytkowników:

```bash
#!/bin/bash

function setup() {
  declare -A users
  users["MyUser1"]=qwerty123
  for key in ${!users[@]}; do
    rabbitmqctl add_user ${key} ${users[${key}]}
    rabbitmqctl set_user_tags ${key} application
    rabbitmqctl set_permissions -p / ${key} ".*" ".*" ".*"
  done

  # Utworzenie pliku blokującego
  echo "" > setup.lock
}

# Sprawdzenie czy plik blokujący istnieje, jeśli tak to nie tworzymy ponownie użytkowników
if [[ ! -f setup.lock ]]; then
  rabbitmqadmin --bash-completion
  ( rabbitmqctl wait --timeout 60 $RABBITMQ_PID_FILE ; \
  setup ) &
fi

rabbitmq-server $@
```

# Konfiguracja `pom.xml`

## Dependency
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
    <version>${spring.version}</version>
</dependency>
```
## Properties
```properties
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=MyUser1
spring.rabbitmq.password=qwerty123
```

## Konfiguracja

```java
@Configuration
public class RabbitmqConfiguration {
    @Autowired
    private AmqpAdmin amqpAdmin;

    @PostConstruct
    public void createQueues() {
        for(RabbitQueue queue : RabbitQueue.values()){
            amqpAdmin.declareQueue(new Queue(queue.name(), true));
        }
    }

    @Bean
    MessageConverter messageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```
Bean `MessageConverter` wykorzystywany jest do mapowania obiektów java dla kolejek rabbita.

Funkcja `createQueues` służy do utworzenia kolejek wykorzystywanych w projekcie na podstawie enum-a `RabbitQueue`

### Enum RabbitQueue:

```java
@FieldNameConstants(onlyExplicitlyIncluded = true)
public enum RabbitQueue {
    @FieldNameConstants.Include QUEUE_NAME_1,
    @FieldNameConstants.Include QUEUE_NAME_2,
    @FieldNameConstants.Include QUEUE_NAME_3;
}
```
Użyte adnotacje w powyższym enum, pozwalają użycie go w innych adnotacjach.

# Dodanie wiadomości do kolejki

Robi się to przy użyciu bean `RabbitTemplate`

```java
@Autowired
private RabbitTemplate rabbitTemplate;
```

Wywołanie funkcji `convertAndSend` do dodania elementu:
```java
rabbitTemplate.convertAndSend(RabbitQueue.Fields.QUEUE_NAME_1, anyModel);
```
Pierwszym argumentem jest nazwa kolejki. Drugim dowolny obiekt z danymi.

# Odebranie wiadomości z kolejki

Należy utworzyć funkcję z adnotacją `RabbitListener`. Musi przyjmować jako argument ten sam typ, który jest przekazywany podczas wysyłania wiadomości do kolejki.

```java
@RabbitListener(queues = RabbitQueue.Fields.QUEUE_NAME_1, concurrency = 10)
private void processMessage(MyModel model) {
    ...
}
```

Parametry adnotacji: \
`queues` - nazwa kolejki \
`concurrency` - (nieobowiązkowe) ilość maksymalnych pobranych wiadomości