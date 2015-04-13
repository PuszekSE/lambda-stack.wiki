#Cassandra i CQL

**Cassandra** to nierelacyjny silnik baz danych zaprojektowany do zarządzania dużą ilością danych na wielu serwerach. Posiada własny język zapytań **Cassandra Query Language (CQL)** zbliżony do SQL jednak o pewnych ograniczeniach wynikających z charakteru bazy danych:
* warunek **WHERE** może być stosowany wyłącznie do kolumn, które są **indeksowane** lub są **kluczem głównym**
* nie ma operatorów logicznych **OR** i **NOT**, posługiwać można się wyłącznie **AND**
* CQL pozwala jedynie na operator równości przy porównywaniu dat
* uaktualnianie tabel może być dokonywane wyłącznie po kluczu głównym, wyrażenie `update table set field = value` jest w CQL niepoprawne
* składnia dla AND nie dopuszcza nawiasów

[Apache Cassandra webpage](http://cassandra.apache.org/)