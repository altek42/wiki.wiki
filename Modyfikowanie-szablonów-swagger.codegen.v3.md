# Info

## Przydatne linki
| Opis | Link|
| --- | --- |
| Manual mustache | https://mustache.github.io/mustache.5.html | 
| Lista dostępnych pól w swagger | https://github.com/swagger-api/swagger-codegen/wiki/Mustache-Template-Variables |

# Szablony

## ✻ Odnalezienie wykorzystywanego domyślnie szablonu

Szablony znajdują się w bibliotece: [swagger-codegen-generators](https://mvnrepository.com/artifact/io.swagger.codegen.v3/swagger-codegen-generators). Powinna zawierać wszystkie dostępne szablony.

Wybrany szablon należy przekopiować do katalogu projektu który jest wskazany w `pom.xml`

## ✻ Podstawowe zasady

Szczegółowe zasady znajdują się w [manualu](https://mustache.github.io/mustache.5.html).

Pliki _mustache_ zbudowane są w podobny sposób jak _xml_. Zawierają znaczniki otwarcia oraz zamknięcia.

Znacznik otwarcia wartości. Pozwala na sprawdzenie czy istnieje dana zmienna i jeżeli tak to wartości wewnątrz znacznika zostaną uwzględnione przy generowaniu. Jeżeli zmienna jest obiektem lub listą, kontekst zostanie przeniesiony.
```mustache
{{#vars}}
...
{{/vars}}
```

Znacznik negacji wartości. Wartości wewnątrz znacznika zostaną uwzględnione jeśli zmienna nie istnieje lub jest pusta.

```mustache
{{^vars}}
...
{{/vars}}
```

Znaczniki można łączyć.
```mustache
{{#vars}}
...
{{^vars}}
...
{{/vars}}
```

W celu pobrania wartości zmiennej wystarczy podać nazwę pola

```mustache
{{name}}
```

W celu wyświetlenia kontekstu można użyć wartości "`.`"

```mustache
{{.}}
```

## ✻ Tworzenie własnych znaczników _swagger_

Wszystkie niestandardowe znaczniki w openApi poprzedzane są wartością `x-`

```yaml
myObjectPage:
  type: object
  x-response-paged: 'myObjectEntry'
  properties:
    ...
```

W szablonie można się do niego odnieść za pośrednictwem pola `vendorExtensions`

```mustache
{{#vendorExtensions.x-response-paged}}
    implements my.custom.interaface.ResponseModel<{{.}}>
{{/vendorExtensions.x-response-paged}}
```

## ✻ Przykładowe dostępne pola w znaczniku \#vars

Pełna lista pól jest dostępna przy wygenerowaniu api przy pomocy cli.
```
java -DdebugModels -jar modules/swagger-codegen-cli/target/swagger-codegen-cli.jar generate \
  -i http://petstore.swagger.io/v2/swagger.json \
  -l java > output.txt \
```

Część wyniku powyższej instrukcji:
```mustache
{
      "vendorExtensions" : {
        "x-is-nullable" : false,
        "x-is-date-time" : true,
        "x-is-not-container" : true,
        "x-has-more" : true,
        "x-has-more-non-read-only" : true
      },
      "baseName" : "createDate",
      "complexType" : "OffsetDateTime",
      "getter" : "getCreateDate",
      "setter" : "setCreateDate",
      "description" : "Data i czas utworzenia",
      "datatype" : "OffsetDateTime",
      "datatypeWithEnum" : "OffsetDateTime",
      "dataFormat" : "date-time",
      "name" : "createDate",
      "defaultValue" : "null",
      "defaultValueWithParam" : " = data.createDate;",
      "baseType" : "OffsetDateTime",
      "unescapedDescription" : "Data i czas utworzenia",
      "jsonSchema" : "{\r\n  \"type\" : \"string\",\r\n  \"description\" : \"Data i czas utworzenia\",\r\n  \"format\" : \"date-time\"\r\n}",
      "exclusiveMinimum" : false,
      "exclusiveMaximum" : false,
      "required" : true,
      "secondaryParam" : false,
      "nullable" : false,
      "nameInCamelCase" : "CreateDate",
      "iexclusiveMaximum" : false,
      "moreNonReadOnly" : true,
      "isResponseBinary" : false,
      "isCollectionFormatMulti" : false,
      "isNotContainer" : true,
      "isNumeric" : false,
      "isDefault" : false,
      "isPrimitiveType" : false,
      "isEnum" : false,
      "isArrayModel" : false,
      "isByteArray" : false,
      "isMultipart" : false,
      "isFile" : false,
      "isString" : false,
      "isBoolean" : false,
      "isAlias" : false,
      "hasInnerObject" : false,
      "isBinary" : false,
      "isDouble" : false,
      "isContainer" : false,
      "hasHeaders" : false,
      "isDateTime" : true,
      "isFloat" : false,
      "isMapContainer" : false,
      "hasMore" : true,
      "isReadOnly" : false,
      "isDate" : false,
      "isListContainer" : false,
      "isLong" : false,
      "isResponseFile" : false,
      "isObject" : false,
      "isUuid" : false,
      "isNullable" : false,
      "isInteger" : false,
      "isNumber" : false
    }
```
