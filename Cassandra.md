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

### CQL
CQL jest specyficzną odmianą SQL'a, jednak o pewnych ograniczeniach wynikających z charakteru bazy danych. Jedno z najważniejszych tyczy się kluczy głównych. 

Jak wiadomo, klucz główny to ogólne podejście służące do jednoznacznego wyznaczenia danych z tabeli. Z kluczem w CQLu wiążą się dwa pojęcia - klucz podziału (`partition key`) oraz klucz gromady (`clustering key`). Pierwszy odpowiedzialny jest za rozproszenie danych z tabeli pomiędzy węzły, drugi zaś określa sortowanie w obrębie podziału. 
Klucz w Cassandrze, podobnie jak w relacyjnej bazie, może być prosty:

    CREATE TABLE logs (
      id int PRIMARY KEY,
      date timestamp,
      data text      
    );

W takim przypadku, `id` jest równocześnie kluczem podziału. Klucz w CQL, tak jak w SQLu, może być też złożony:

    CREATE TABLE logs (
      id int,
      date timestamp,
      data text,
      PRIMARY KEY (id, timestamp)
    );

W takim przypadku, pierwszy argument `id` to klucz podziału (może składać się z więcej niż jednej kolumny), pozostałe (`timestamp`) to klucze gromady. Wspomniane wcześniej sortowanie w oparciu o klucze gromady będzie się odbywać w kolejności przez nas podanej. Zatem jeśli tworzylibyśmy `PRIMARY KEY (id, timestamp, count)`, to tabela zostanie posortowana najpierw po znaczniku czasowym, dopiero później po liczniku.


Inne ograniczenia CQLa to:
* warunek WHERE może być stosowany wyłącznie do kolumn, które są indeksowane lub są kluczem głównym (z racji *key-value store*)
* operacji INSERT oraz UPDATE nie poprzedza odczytanie wartości, zatem operacje te mogą adekwatnie zastąpić istniejący rekord/utworzyć nowy
* nie ma operatorów logicznych OR i NOT, posługiwać można się wyłącznie AND
* CQL pozwala jedynie na operator równości przy porównywaniu dat
* można definiować TTL (Time To Live) dla wierszy

### Denormalizacja
Cassandra jest modelem bazy danych, w którym zmieniają się tendencje w projektowaniu organizacji kontentu. O ile relacyjne bazy danych poprzez procesy normalizacji dążyły do redukcji powtarzających się informacji poprzez linkowanie, w miejscach ponownego użycia, do tych informacji, o tyle tu ma miejsce tendencja odwrotna. Wszystko wynika z prostego założenia - w tego typu zastosowaniach nie jest istotna użyta przestrzeń dyskowa (która nawet pod względem kosztu może być zaniedbana), ale czas potrzebny na obsłużenie żądania użytkownika. Korzystniej jest poświęcić duże ilości miejsca na dysku, zyskując przy tym szybszy czas odpowiedzi, ponieważ wszystkie potrzebne do jej udzielenia informacje znajdują się blisko siebie. Nazywa się to denormalizacją i objawia się ona w braku takich mechanizmów jak `join`'y (które wymuszałyby odpytywanie kilku różnych tabeli) `order by`, `group by` czy klucze obce. Klasycznym przykładem takiej techniki byłoby rozbicie tabeli `customers` i `purchases` na np. `purchases_by_year`, `purchases_by_year_month`, `purchases_by_customer` i odpytywanie pojedynczej z nich.