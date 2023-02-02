# Przechwytywanie powiadomień z bazy Postgres

## Konfiguracja

W celu umożliwienia odbierania powiadomień z bazy Postgres należy użyć następującego sterownika:

```xml
<dependency>
    <groupId>com.impossibl.pgjdbc-ng</groupId>
    <artifactId>pgjdbc-ng</artifactId>
    <version>0.8.9</version>
</dependency>
```

Do prawidłowego działania należy utworzyć `@Bean` źródła danych:

```java
@Bean
public DataSource postgresDataSource() {
    PGDataSource pgDataSource = new PGDataSource();
    pgDataSource.setUrl(/* databaseUrl */);
    pgDataSource.setUser(/* databaseUsername */);
    pgDataSource.setPassword(/* databasePassword */);
    return pgDataSource;
}
```

## Trigger w postgres

### 1. Utworzenie funkcji do wywoływania powiadomienia:

```sql
CREATE OR REPLACE FUNCTION notify_table_changed() RETURNS TRIGGER AS $$
    BEGIN
        perform pg_notify('table_changed', quote_ident(TG_TABLE_NAME));
        RETURN NEW;
    END;
$$ LANGUAGE plpgsql;
```

> Funkcja `pg_notify` pozwala na wywołanie powiadomienia. Pierwszym argumentem jest nazwa powiadomienia, drugim wartość dla powiadomienia (w tym przypadku jest to nazwa tabeli).

### 2. Utworzenie trigger'a na tabeli

```sql
CREATE OR REPLACE TRIGGER table_change
    AFTER INSERT OR UPDATE OR DELETE ON public."user"
    FOR EACH ROW EXECUTE PROCEDURE notify_table_changed();
```

> Jakakolwiek zmiana na podanej tabeli "user" będzie wykonywać funkcje, wywołującej powiadomienie.

## Przechwytywanie powiadomień

Aby przechwycić powiadomienie, musi być utrzymywane ciągłe połączenie do bazy. Można to osiągnąć poprzez wywołanie komendy `LISTEN` w postgres.

Przykładowo implementacja nawiązania połączenia i przechwytywania powiadomień:

```java
@Slf4j
@Configuration
public class PgNotificationListener implements PGNotificationListener {

    private PGConnection pgConnection;

    @Autowired
    private DataSource dataSource;

    @PostConstruct
    private void initialize() throws Throwable {
        log.info("Setup postgres notification");

        this.pgConnection = (PGConnection) dataSource.getConnection();
        pgConnection.addNotificationListener(this);

        Statement statement = pgConnection.createStatement();
        statement.execute("LISTEN table_changed");
        statement.close();
    }

    @Override
    public void notification(int processId, String channelName, String payload) {
        log.info("Postgres notification");
    }
}
```

> W pierwszym kroku należy przypisać dla połączenia listener implementujący interfejs `PGNotificationListener`. Może być to dowolna klasa.

> Aby zapobiec automatycznemu zakończeniu połączenia, zmienna instancji `PGConnection` została wyniesiona jako property klasy.

> Aby zacząć nasłuchiwać powiadomień należy wykonać sql `LISTEN table_changed`, gdzie dla komendy `LISTEN` podajemy jako argument nazwę powiadomienia które ma być nasłuchiwane.