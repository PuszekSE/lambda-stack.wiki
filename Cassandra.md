[**Cassandra**](http://cassandra.apache.org/) to nierelacyjny silnik baz danych zaprojektowany do zarządzania dużą ilością informacji na wielu serwerach. Jego znamienną cechą jest posiadanie własnego języka zapytań **Cassandra Query Language (CQL)**, który jest pewną analogią do znanego SQLa. Mimo pozornych podobieństw łączących ją z relacyjną bazą danych wymaga zupełnie innego podejścia do modelowania struktury przechowywanych danych.

## Cassandra na tle relacyjnej bazy
Cassandra jako nierelacyjna baza danych odrzuca pewne charakterystyczne dla nich cechy (ACID, bazodanowe `schema` definiujące relacje, `join`'y łączące tabele itd.), zyskując na skalowalności, prostym API, nieskomplikowanej strukturze i wreszcie dobrej zdolności do przetwarzania ogromnych ilości danych w krótkim czasie.
### Architektura
W Cassandrze nie istnieje jako taka hierarchiczna struktura, wszystkie węzły (`node`) są sobie równoważne. Współpracują one między sobą w obrębie klastra, wymieniając informacje każdej sekundy. Potencjalny klient może wysyłać żądania (zapisu/odczytu) do każdego węzła. Gdy podłączy się on do takiego węzła, węzeł ten służy jako koordynator dla tej żądanej operacji (służy jako proxy pomiędzy aplikacją klienta a węzłami, które posiadają pożądane przez użytkownika dane).
### Model danych
![Cassandra Data Model](https://javamaster.files.wordpress.com/2010/03/cassandra_data_model.png)

W Cassandrze podstawową jednostką służącą do przechowywania danych jest **kolumna** (`column`). Jest właściwie tym samym, czym kolumna w relacyjnej bazie danych. Składa się ona z nazwy, wartości oraz (mniej istotne) znacznika czasu.

    "name": "EmployeeID",
    "value": "01234",
    "timestamp": 123456789


Bezpośrednio nad kolumną stoi **rodzina kolumn** (`column family`), która przypomina nieco tabele z relacyjnych baz danych, jednak w porównaniu do niej jest bardziej elastyczna. Jak nie trudno się domyślić, gromadzi w sobie kolumny. Ściślej jednak rzecz biorąc, jest krotką która gromadzi pary klucz-wartość (*key-value pair*) - agreguje wiersze (identyfikowane przez klucz), które agregują kolumny (które jako zbiór tworzą wartość). To co odróżnia ją od relacyjnego podejścia to możliwość posiadania różnej liczby kolumn przez jej wiersze (bo ponieważ, jak wspomnieliśmy, rodzina kolumn to zbiór wierszy, a nie definicja przechowywanych danych). Zatem przykładowa rodzina kolumn może wyglądać tak:

    klucz | wartość
     12   | emailAddress:"cassandra@apache.org", age:20
     13   | emailAddress:"terry.cho@apache.org", gender:"male"
     14   | emailAddress:"cath@apache.org", age:20, gender:"female", address:"Seoul"

W Cassandrze każda rodzina kolumn jest jednocześnie widokiem (każda tabela powinna samodzielnie reprezentować informacje potrzebne do udzielenia odpowiedzi na dane zapytanie).

**`Keyspace`** jest najbardziej zewnętrznym zbiorem, który można by porównać do `database` w relacyjnej bazie danych. Składa się więc z nazwy i właściwości.

## CQL
CQL jest specyficzną odmianą SQL'a, jednak o pewnych ograniczeniach wynikających z charakteru bazy danych:
* warunek **WHERE** może być stosowany wyłącznie do kolumn, które są **indeksowane** lub są **kluczem głównym**
* nie ma operatorów logicznych **OR** i **NOT**, posługiwać można się wyłącznie **AND**
* CQL pozwala jedynie na operator równości przy porównywaniu dat
* uaktualnianie tabel może być dokonywane wyłącznie po kluczu głównym, wyrażenie `update table set field = value` jest w CQL niepoprawne
* składnia dla AND nie dopuszcza nawiasów