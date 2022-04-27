# Info

## Przydatne linki
| Opis | Link|
| --- | --- |
| Manual mustache | https://mustache.github.io/mustache.5.html | 
| Lista dostępnych pól w swagger | https://github.com/swagger-api/swagger-codegen/wiki/Mustache-Template-Variables |

# Szablony

## ✻ Odnalezienie wykorzystywanego domyślnie szablonu

Szablony znajdują się w bibliotece: [swagger-generator](https://mvnrepository.com/artifact/io.swagger.codegen.v3/swagger-generator). Powinna zawierać wszystkie dostępne szablony.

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
