#O technologii
Apache Storm to system służący do obliczeń czasu rzeczywistego. Z jego pomocą można w łatwy sposób przetwarzać duże strumienie danych. Nadrzędna zaletą technologii oprócz jej prostoty jest fakt, że może być używana z dowolnym językiem programowania.

Najważniejsze obiekty związane z tą technologią to:
- `Spout` - gromadzi krotki z zewnątrz i wysyła je do przetworzenia oraz śledzi powodzenie takich operacji;
- `Tuple` - zbiór danych przesyłanych w obrębie Storma;
- `Bolt` - przetwarza krotki i opcjonalnie emituje więcej krotek;
- `Stream` - kluczowa abstrakcja Storma; jest to sekwencja krotek, które są przetwarzane i tworzone równolegle.

#Integracja Storma z Cassandrą

###Ogólnie
Storma można zintegrować z Cassandrą implementując Stormowy obiekt `Bolt`, który tworzyć będzie krotki (`Tuple`) dla Cassandry. Należy w tym celu podać klasy, które pozwolą ustalić rodzinę kolumny, klucz wiersza i nazwę/wartości z kolumny, a obiekt ten już rozwiąże za nas problem zapisu danych do klastra.

###Realizacja
Istnieją różne realizacje połączeń między Stormem a Cassandrą. Wiodące rozwiązania to [DataStax] (http://www.datastax.com/) oraz [projekt](https://github.com/hmsonline/storm-cassandra) wspominanej już grupy Health Market Science.
My (przynajmniej do stwierdzenia, że trzeba spróbować czegoś innego) decydujemy się na wykorzystanie sposobu integracji Health Market Science. 
Trzy kluczowe obiekty w tej realizacji to:
- `CassandraBolt`, 
- `TridentCassandraLookupFunction`,
- `TridentCassandraWriteFunction`

Pierwsza z nich - `CassandraBolt` - udostępnia konstruktor, który przyjmuje nazwę rodziny kolumn oraz wartość klucza dla wiersza:

    IRichBolt cassandraBolt = new CassandraBolt("columnFamily", "rowKey");

Powyższy kod spowoduje utworzenie obiektu, który zapisuje do `columnFamily` i będzie szukał/użyje pola o nazwie `rowKey` w obiektach `Tuple`, które otrzymuje jako klucz. Dla powyższego konstruktora, mając krotkę:

    {rowKey: 12345, field1: "foo", field2: "bar}

otrzymamy:

    RowKey: 12345
    => (column=field1, value=foo, timestamp=1321938505071001)
    => (column=field2, value=bar, timestamp=1321938505072000)

Zanim jednak utworzymy krotki, powinniśmy przeprowadzić podstawową inicjalizację, która winna zawierać następujące intrukcje:

    Map<String, Object> cassandraConfig = new HashMap<String, Object>();
    cassandraConfig.put(StormCassandraConstants.CASSANDRA_HOST, "localhost:9160");
    cassandraConfig.put(StormCassandraConstants.CASSANDRA_KEYSPACE, "testKeyspace");
    Config config = new Config();
    config.put("CassandraLocal", cassandraConfig);

