# Info

## Przydatne linki
| Opis | Link|
| --- | --- |
| Dokumentacja generatora | https://github.com/swagger-api/swagger-codegen/tree/3.0.0 | 


# Konfiguracja maven-plugin

```xml
<build>
    <plugins>
        <plugin>
            <groupId>io.swagger.codegen.v3</groupId>
            <artifactId>swagger-codegen-maven-plugin</artifactId>
            <version>3.0.33</version>
            <executions>
                <execution>
                    <goals>
                        <goal>generate</goal>
                    </goals>
                    <configuration>
                        <inputSpec>
                            ${project.basedir}/../../openapi/api.yaml
                        </inputSpec>
                        <language>spring</language>
                        <apiPackage>{{PATH_PACKAGE}}.api</apiPackage>
                        <modelPackage>{{PATH_PACKAGE}}.model</modelPackage>
                        <generateSupportingFiles>false</generateSupportingFiles>
                        <generateApiTests>false</generateApiTests>
                        <generateModelTests>false</generateModelTests>
                        <generateApiDocumentation>false</generateApiDocumentation>
                        <generateModelDocumentation>false</generateModelDocumentation>
                        <configOptions>
                            <useTags>true</useTags>
                            <java8>true</java8>
                            <dateLibrary>java8-localdatetime</dateLibrary>
                            <delegatePattern>true</delegatePattern>
                        </configOptions>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## Dodatkowe opcje:

### ♠ Typy generatorów

Poszczególne opcje należy zmienić w znaczniku `configuration`

| Language | Library | Opis |
| --- | --- | --- |
| spring |  | Generator serwerowy - tworzący endpointy
| java | resttemplate | Generator klient - tworzący api klienckie

### ♠ Mapowanie typów _Swagger_ na klasy _Java_
```xml
<configuration>
  ...
  <typeMappings>
      <typeMapping>Double=java.math.BigDecimal</typeMapping>
  </typeMappings>
  ...
</configuration>
```

### ♠ Wskazanie folderu z plikami `template`

Pozwala na modyfikacje szablonów wykorzystywanych przez generator.

```xml
<configuration>
  ...
  <templateDirectory>
      ${project.basedir}/../../openapi/template/spring
  </templateDirectory>
  ...
</configuration>
```

Modyfikowanie szablonów: [Link](Modyfikowanie-szablonów-swagger.codegen.v3)

### ♠ Konfiguracja URL dla API klienta

Dobrze jest skonfigurowanie projektu aby nie skanował domyślnie wygenerowanych komponentów Api lub zmodyfikowanie szablonów generowania. Jest to konieczne do uniknięcia błędu powodowanego tworzeniem wielu _Bean_ o tym samym typie.

```java
@Configuration
public class MyApiConfig {

    @Value("${api.client.url}")
    private String apiUrl;

    @Bean
    ApiClient myApiClient(@Autowired RestTemplate restTemplate){
        ApiClient apiClient = new ApiClient(restTemplate);
        apiClient.setBasePath(apiUrl);
        return apiClient;
    }

    @Bean
    MyApi myApi(ApiClient myApiClient){
        return new MyApi(myApiClient);
    }
}
```

## Błędy
Przy generowaniu może się pojawić błąd dotyczący `com.github.jknack.handlebars`

Rozwiązaniem jest dodanie w _plugin_ (obok wersji i nazwy artefaktu) _dependecy_ wskazujący na inną wersje biblioteki.

```xml
<plugin>
  ...
<dependencies>
    <dependency>
        <groupId>com.github.jknack</groupId>
        <artifactId>handlebars</artifactId>
        <version>4.3.0</version>
    </dependency>
</dependencies>
  ...
</plugin>
```


