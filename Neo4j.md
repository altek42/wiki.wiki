# Instalacja docker

Przykładowa konfiguracja `docker-compose`

```yaml
my-neo4j:
    container_name: my-neo4j
    image: 'neo4j:latest'
    ports:
        - 7474:7474
        - 7687:7687
    networks:
        - chess_network
    environment:
        NEO4J_AUTH: neo4j/qwerty123
    volumes:
        - ./_docker/neo4j/data:/data
        - ./_docker/neo4j/logs:/logs
        - ./_docker/neo4j/import:/var/lib/neo4j/import
        - ./_docker/neo4j/plugins:/plugins
```

# Migracje

Skrypt do migracji:

```bash
#!/bin/bash

VERSION=2.0.2
INSTALL_FOLDER=`pwd`/flyway-$VERSION
HOME_FOLDER=`pwd`/bin
ROOT_FOLDER="neo4j-migrations-$VERSION-linux-x86_64"
URL=https://github.com/michael-simons/neo4j-migrations/releases/download/$VERSION/$ROOT_FOLDER.zip

wget -q -O file.zip $URL
unzip -q file.zip
mv $ROOT_FOLDER/bin/neo4j-migrations .

rm -rf $ROOT_FOLDER
rm file.zip

./neo4j-migrations -V
mkdir -p migrations
MF=`pwd`/migrations

MP=.migrations.properties
echo "autocrlf=false
transaction-mode=PER_MIGRATION
address=bolt\://localhost\:7687
validate-on-migrate=true
username=neo4j
password=qwerty123
location=file:$MF" > $MP

```

Dokumentacja:
https://michael-simons.github.io/neo4j-migrations/current/

# Konfiguracja

## Dependency
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-neo4j</artifactId>
    <version>2.7.4</version>
</dependency>
```
## Properties
```properties
spring.neo4j.uri=bolt://localhost:7687
spring.neo4j.authentication.username=neo4j
spring.neo4j.authentication.password=qwerty123
```

# Użycie

Przykładowa implementacja repozytorium:

```java
@Repository
class MoveRepositoryImpl implements MyRepository {

    @Autowired
    private Neo4jClient client;

    @Autowired
    private ObjectMapper mapper;

    @Override
    public List<Element> findAllByHashAndUserId(String hash, UUID userId) {
        Collection<Element> all = client
                .query("MATCH (n) "+
                        "WHERE n.hash='" + hash + "' " +
                        "AND n.userId='" + userId + "' " +
                        "return n"
                )
                .fetchAs(Element.class)
                .mappedBy(this::mapResult)
                .all();
        return new ArrayList<>(all);
    }

    private Element mapResult(TypeSystem t, Record record) {
        Node n = record.get("n").asNode();
        return mapper.convertValue(n.asMap(), Element.class);
    }
}
```

W przypadku kiedy chcemy zrobić jedynie `insert` bez zwracania wartości, należy wykonać następujący kod:

```java
client.query(query).fetch().one();
```

> Do połączenia do bazy można również wykorzystać mechanizm jpa spring jednak jest słaby wydajnościowo i lepiej używać natywnych zapytań cypher.