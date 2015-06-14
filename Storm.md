#O technologii
Apache Storm to system służący do obliczeń czasu rzeczywistego. Z jego pomocą można w łatwy sposób przetwarzać duże strumienie danych. Nadrzędna zaletą technologii oprócz jej prostoty jest fakt, że może być używana z dowolnym językiem programowania.

Najważniejsze pojęcia związane z tą technologią to:
- `Spout` - gromadzi krotki z zewnątrz i wysyła je do przetworzenia oraz śledzi powodzenie takich operacji;
- `Tuple` - zbiór danych przesyłanych w obrębie Storma;
- `Bolt` - przetwarza krotki i opcjonalnie emituje więcej krotek;
- `Stream` - kluczowa abstrakcja Storma; jest to sekwencja krotek, które są przetwarzane i tworzone równolegle.
- `Trident` - wysokopoziomowa abstrakcja warstwy Boltów, ułatwia tworzenie topologii

#Tworzenie topologii

###Wykorzystanie Trident
`Trident` pozwala na intuicyjną konfigurację topologii w postaci strumienia przetwarzania. Tworzymy obiekt `storm.trident.Stream`, a następnie na nim możemy rejestrować w odpowiedniej kolejności funkcje takie jak:
przetwarzanie zadaną metodą, np. debugowanie:
```java
Stream tridentStream.each(new Fields(new StockFieldsDescriptor().getAllFields()), new Debug());
...
tridentStream.each(new Fields(getFields(where)), new WhereFilter(where));
```
projekcja pól wejściowej krotki `TridentTuple` na inne zadane:
```java
tridentStream = tridentStream.project(new Fields(new StockFieldsDescriptor().getAllFields()));
```
grupowanie danych wejściowych po odpowiednim polu:
```java
tridentStream.groupBy(new Fields(groupBy));
```
oraz agregacja pogrupowanych danych i ich zapis (szerzej przedstawione w dalszej części dokumentu).

Dzięki temu nie implementujemy całych Boltów z pełną logiką przepływu danych, a jedynie odpowiednie klasy definiujące operacje przeprowadzane na strumieniu.

#Integracja Storma z Kafką
Do integracji Storma z systemem kolejkowym `Apache Kafka` wykorzystujemy klasę `OpaqueTridentKafkaSpout`. Konieczne jest podanie adresu hosta `Zookeepera` oraz nazwy tematu, z którego będziemy odczytywać dane.

`KafkaStormTopology.java`
```java
ZkHosts zkHosts = new ZkHosts(zkHost);
TridentKafkaConfig spoutConfig = new TridentKafkaConfig(zkHosts, topicName);
...
```
Następnie definiujemy, że dane w systemie kolejkowym przesyłane są w formie tekstowej i w taki też sposób mają być odbierane:
```
...
spoutConfig.scheme = new SchemeAsMultiScheme(new StringScheme());
OpaqueTridentKafkaSpout kafkaSpout = new OpaqueTridentKafkaSpout(spoutConfig);
...
```
Ostatecznie tworzymy strumień `storm.trident.Stream` czytający ze zdefiniowanego przez nas `KafkaSpouta` i rejestrujemy na nim funkcję deserializującą dane i przekształcającą je z formy tekstowej w krotkę `TridentTuple`:
```
...
log.info("Subskrypcja na strumień danych z kafki");
Stream tridentStream = topology.newStream(kafkaSpoutName, kafkaSpout);
tridentStream = tridentStream.each(new Fields("str"), new DeserializationFunction(), new Fields(new StockFieldsDescriptor().getAllFields()));
```

#Integracja Storma z Cassandrą

###Ogólnie
Storma można zintegrować z Cassandrą implementując klasę `CqlRowMapper`, która tworzyć będzie zapytania `CQL` do Cassandry wstawiające lub wybierające z bazy potrzebne rekordy. Wewnątrz metod `map()` i `receive()` korzystamy z obiektów pomocniczych `QueryBuilder` do konstruowania zapytań. Agregacją wyników i wywołaniem w odpowiednim momencie metod tej klasy zajmą się funkcje serializujące pakietu `Trident` - `persistentAggregate` i `partitionPersist` (odpowiednio dla strumienia pogrupowanego i nie):

`SqlMapper.java`
```java
splitStream.partitionPersist(new CassandraCqlStateFactory(ConsistencyLevel.ONE), fields, 
	new CassandraCqlStateUpdater(new CassandraUpdater(keySpaceName, tableName, id)));
...
groupedStream.persistentAggregate(CassandraCqlMapState.opaque(
	new CassandraUpdater(keySpaceName, tableName, id)), fields, aggregator, aggregateField);
```

###Realizacja
Istnieją różne realizacje połączeń między Stormem a Cassandrą. Wiodące rozwiązania to [DataStax] (http://www.datastax.com/) oraz [projekt](https://github.com/hmsonline/storm-cassandra) wspominanej już grupy Health Market Science.
My (przynajmniej do stwierdzenia, że trzeba spróbować czegoś innego) decydujemy się na wykorzystanie sposobu integracji Health Market Science. 

```java
Insert statement = QueryBuilder.insertInto(keyspace, table);
statement.value("rowKey", tuple.getValueByField("row_key"));
statement.value("col1", tuple.getValueByField("col_1"));
statement.value("col2", tuple.getValueByField("col_2"));
```

Powyższy kod spowoduje utworzenie zapytanie, które zapisuje do tabeli `table` w przestrzeni `keyspace` rekord o podanych polach. Dla krotki `TridentTuple`: 
```
{row_key: 12345, col_1: "foo", col_2: "bar}
```
otrzymamy:
```
RowKey: 12345
=> (column=col_1, value=foo, timestamp=1321938505071001)
=> (column=col_2, value=bar, timestamp=1321938505072000)
```
Zanim jednak utworzymy krotki, powinniśmy przeprowadzić podstawową inicjalizację połączeni z Cassandrą, która winna zawierać następującą intrukcje:
```java
configuration.put(MapConfiguredCqlClientFactory.TRIDENT_CASSANDRA_CQL_HOSTS, cqlHost);
```