# Projekt struktury systemu
Autor - Bartosz Goławski
## Use case
Załóżmy, że pojedyńczy użytkownik ma $N$ domów, w których podpiętych ma $N_2$ czujników pod hub. Chciałby móc zdalnie, z poziomu przeglądarki podglądać stan czujników z wszystkich domów, jednocześnie będąc odpornym na włamania z zewnątrz. Użytkownik chce dodatkowo zarządzać konfiguracją czujników.

## Założenia projektowe
* on-premise - oprogramowanie jest instalowane bezpośrednio u użytkownika,
* single tenant - dla każdego kolejnego użytkownika tworzona jest nowa sieć, wymagana jest też w takiej sytuacji instalacja nowych certyfikatów CA na każdym z serwerów
* rozwiązanie do zastosowań domowych
* proporcjonalne formy uwierzytelniania do wymagań środowiska wdrożenia:
    * podejście zaufania do środowisko wewnętrznego
    * podejście skrajnego braku zaufania do środowiska zewnętrznego – niektóre elementy dostępne w sieci Internet
    * w celu skutecznego, wiarygodnego i audytowalnego uwierzytelniania wybrano powszechnie akceptowane rynkowo rozwiązania oparte o mTLS oraz o lokalne centrum certyfikacji (CA)
    * gwarantuje to uwierzytelniania każdego serwera i każdego klienta przyłączonego do systemu pochodzącego z środowiska zewnętrznego (Internetu)
    * wykorzystanie mTLS gwarantuje także pełną poufność i integralność treści transmisji, co jest szczególnie istotne w przypadku transmisji w sieci Internet
    * wykorzystano klasyczne mechanizmy, więc podatności zostały zidentyfikowane i opisane, a wszelkie ewentualne niepoprawności naprawione
    * dzięki temu użytkownik nie musi logować się do usługi (przy założeniu, że używa przeglądarki z kluczem podpisanym przez CA)
    * dla instancji systemu dla jednego użytkownika wymagana jest tylko jednorazowa certyfikacja wszystkich serwerów
    * każdorazowe stworzenie huba wymaga od CA jedynie stworzenia nowego certyfikatu dla tego huba
    * w przypadku wykradzenia danego huba wystarczy, że stworzymy nowe CA, które następnie wygeneruje ponowne certyfikaty dla wszystkich serwerów oraz hubów

## Funkcjonalności
* przechowywanie czujników w bazie influxdb - baza dostaje odczyty z czujników podpiętych pod hub
* każdy hub ma oddzielną konfigurację przechowywaną w bazie sqlite-configs
* wyświetlanie danych z bazy w aplikacji webowej
* zarządzanie czujnikami z poziomu aplikacji webowej
* sterowanie czujnikami - dodawanie czujników, włączanie ich i wyłączanie, modyfikacja częstości generowania przez nie danych
* tworzenie nowych hubów i podpinanie ich pod sieć
* w przypadku zerwania połączenia pomiędzy hubem a influxdb dane z czujników będą buforowane do czasu przywrócenia połączenia w bazie 

## Architektura systemu (Data flow) - podział logiczny


```plantuml
package "project scope" {
    [hub]
    
    package "sensor management" {
        [backend-sensor-configs]
        [kafka]
        [sqlite-sensor-configs]
    }
    package "data management" {
        [backend-data]
        [influxdb]
        [sqlite-data-buffer]
    }
    
    [hub] <-> [sqlite-data-buffer]
    [hub] -> [influxdb] : measurement values
    [kafka] --> [hub] : configuration refresh
    [influxdb] --> [backend-data] : measurement values
    [backend-data] --> [front] : measurement values
    [front] --> [backend-sensor-configs] : sensor configuration 
    [backend-sensor-configs] --> [kafka] : configuration refresh
    [backend-sensor-configs] <--> [sqlite-sensor-configs] : sensor configuration
}
[czujniki] --> [hub]

```

W tak zaprezentowanej architekturze użytkownik zarządza konfiguracją czujników z poziomu frontendu. Hub wysyła do bazy danych influxdb pomiary z czujników, które są następnie przesyłane do części backendu odpowiedzialnej za zarządzanie danymi czujników (dane są wysyłane po zapytaniu przez backend-data, który z kolei wysyła te dane dalej frontendowi). Sqlite-data-buffor służy jako bufor utrzymujący pomiary z huba na wypadek zerwania połączenia hub - baza danych. Z drugiej strony, hub jest jednocześnie podłączony pod Kafkę jako konsument konfiguracji (Kafka służy tutaj jako broker konfiguracji). Backend-sensor-configs obsługuje także zapisywanie konfiguracji czujników podpiętych do hubów do bazy sqlite-sensor-configs.

## Architektura (sposób połączenia komponentów)

```plantuml
    package "lan" {
        [hub]
    }
    package "chmura" {
        [kafka]
        [influxdb]
        [front]
        [backend]
    }
    [hub] --> [influxdb]
    [hub] --> [backend]
    [hub] --> [kafka]
    [front] --> [backend]
    [backend] --> [kafka]
    [backend] --> [influxdb]
```

Hub traktujemy jako urządzenie lokalne, do którego podłączone są czujniki. Cała reszta aplikacji zlokalizowana jest w chmurze - dlatego należy generować certyfikat dla każdego nowego huba, ale wystarczy tylko podpisać jednorazowo certyfikatami składniki systemu zlokalizowane w chmurze.

Fizyczna agregacja komponentów:
* hub zawiera bufor sqlite-data-buffer
* backend składa się z dwóch części logicznych - backend-sensor-configs oraz backend-data - na poprzednim diagramie przedstawione było logiczne połaczenie backendu, oprócz tego backend zawiera bazę sqlite-sensor-configs

Komponenty sqlite są zgrupowane w ten sposób, ponieważ baza sqlite jest bazą, która fizycznie jest zrealizowana jako zapis do plików - sqlite nie wymaga oddzielnego serwera w odróżnieniu od MySQL lub na przykład PostgreSQL. Wybrano taką bazę, ponieważ z założenia nie będzie ona przechowywać bardzo dużych wolumenów danych.

## Funkcjonalności komponentów

### Hub
* łączenie z backendem w przypadku nowego hubu
* konsumowanie z Kafki nowych konfiguracji wysyłanych z aplikacji webowej
* symulowanie czujników oraz wysyłanie danych do influxdb
* w przypadku braku połączenia z influxdb buforowanie danych w sqlite-data-buffer

### Backend

* autentykacja - tls
* routing zapytań
* walidacja danych używana przy:
	* odczytach z influxa
	* odczytach / zapisach do sqlite
	* wysyłania uaktualnień konfiguracji do Kafki

### Frontend
* wyświetlanie danych z różnych hubów dla użytkownika
* udostępnianie zarządzania czujnikami

### Kafka
* przyjmowanie kolejnych konfiguracji do hubów
* wystawianie ich do konsumpcji przez huba

### influxdb
* przechowywanie danych z czujników
* wysyłanie ich do backendu
* scalanie jednakowych danych po upływie określonego czasu - zmniejszanie objętości starych odczytów


## Powody zmian w projekcie

### Rezygnacja z Elasticsearcha
Elasticsearch jest bardzo dobrym rozwiązaniem w przypadku używania go jako silnika wyszukiwania w wiadomościach, ale w tym przypadku potrzebujemy bazy danych, która będzie zorientowana czasowo. Influxdb jest taką bazą - przy każdym zapytaniu o dane jesteśmy w stanie podać rozpiętość czasową danych, która nas interesuje. Poza tym, influxdb dostarcza możliwości konfiguracyjne, które pozwalają stare dane (na przykład sprzed miesiąca, roku) scalać, co pozwala bardzo zaoszczędzić na miejscu w bazie danych. Jest to preferowane rozwiązanie, ponieważ w przypadku czujników dla urządzeń "smart-home" spodziewamy się, że dane nie będą się bardzo różnić w krótkim przedziale czasowym (na przykład 5 - 10 minut).

### Bezpośrednia komunikacja z bazą danych z hubów bez pośrednictwa Kafki
Służy to zmniejszeniu latencji pomiędzy wysyłaniem danych z huba, a otrzymaniem ich w bazie danych - w poprzedniej wersji projektu pomiędzy hubem a bazą danych (wtedy Elasticsearch) była jeszcze Kafka oraz plugin komunikujący Kafkę z Elasticiem. Każdy kolejny proces pośredniczący takiemu wysyłaniu opóźnia przyjście pomiarów z czujników do bazy danych.
Pozostawienie buforowania konfiguracji czujników przy użyciu Kafki ma za to jak najbardziej sens - ponieważ Kafka jest udostępniona w chmurze, to huby będące zlokalizowane w sieciach prywatnych dalej mają możliwość uzyskiwania konfiguracji - gdybyśmy chcieli wysyłać z serwera backend konfigurację bezpośrednio do huba, moglibyśmy nie móc odszukać huba w sieci LAN. Poza tym, w tym przypadku możemy pozwolić sobie na opóźnienia wynikające z zastosowania Kafki - zakładamy dużo rzadsze sterowanie czujnikami, niż wysyłanie z nich danych. 