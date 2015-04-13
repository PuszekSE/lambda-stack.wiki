#Integracja Storma z Cassandrą

###Ogólnie
Storm można łatwo zintegrować z Cassandrą implementując Storm'owy obiekt `Bolt`, który tworzyć będzie krotki (`Tuple`) dla Cassandry. Należy jedynie podać klasy, które pozwolą ustalić rodzinę kolumny, klucz wiersza i nazwę/wartości z kolumny, a obiekt ten już rozwiąże za nas problem zapisu danych do klastra.

###Realizacja
Wyżej wymieniona funkcjonalność została zrealizowana w ramach projektu grupy Health Market Science. 
Trzy kluczowe obiekty w tej realizacji to:
- `CassandraBolt`, 
- `TridentCassandraLookupFunction`,
- `TridentCassandraWriteFunction`

Pierwsza z nich - `CassandraBolt` - udostępnia konstruktor, który przyjmuje nazwę rodziny kolumn oraz wartość klucza dla wiersza:

    IRichBolt cassandraBolt = new CassandraBolt("columnFamily", "rowKey");

Zanim jednak utworzymy krotki, powinniśmy przeprowadzić podstawową inicjalizację która powinna zawierać następujące intrukcje:

    Map<String, Object> cassandraConfig = new HashMap<String, Object>();
    cassandraConfig.put(StormCassandraConstants.CASSANDRA_HOST, "localhost:9160");
    cassandraConfig.put(StormCassandraConstants.CASSANDRA_KEYSPACE, "testKeyspace");
    Config config = new Config();
    config.put("CassandraLocal", cassandraConfig);

