KN - kapitan:

Kapitan drużyny, w tym:

- maile do prowadzącego i inne
- organizacja zespołowych meeting’ów
- notatki ze spotkań
- koordynacja prac

Wstępne ustalenia dotyczące architektury i analiza potencjalnych rozwiązań

Definiowanie i projektowanie celów projektowych

Architektura bazy danych (testowanie możliwych podejść do obsługi danych i ich reprezentacji)

Konfiguracja Cassandry, w tym:
-obsługa zdalnego połączenia (przy zachowaniu możliwości połączenia lokalnego)
Aplikacja kliencka

Integracja z modułem Storma:

-ustalanie komunikacji, a w konsekwencji utworzenie styku między modułami na bazie RMI

-definiowanie oczekiwanych formatów i obsługa błędów

-testowanie różnorakich podejść

Integracja, testowanie, i naprawianie błędów całości architektury w każdej iteracji projektu

Rozwijanie wiki projektu

Próba zaadresowania problemu C10k

Tworzenie dokumentacji

ML:

Wstępne ustalenia dotyczące architektury i analiza potencjalnych rozwiązań

Opracowanie możliwości wykorzystania technologii firmy Health Market Science i ich koncepcji uproszczonego Lambda Stack na potrzeby projektu

Konfiguracja Zookeepera, Kafki i Storma umożliwiająca ich współpracę

Określenie sposobu komunikacji/integracji wszystkich elementów architektury

Rozwijanie wiki projektu

Prototypowanie integracji Storma z Kafką i Cassandrą oraz późniejsza implementacja tej funkcjonalności

Implementacja dynamicznego tworzenia topologii, w tym:

-możliwość rozgałęziania strumienia przetwarzania - konieczna przy więcej niż jednym zapytaniu na topologię

-implementacja odpowiednich operacji na strumieniu danych odwzorowujących SQL

Implementacja parsowania prostej wersji języka SQL, w tym:

-rozwiązanie problemu funkcji oszacowującej wartość wyrażenia logicznego podanego jako string - część WHERE -zapytania

-modyfikacja list parametrów kolejnych operacji na strumieniu przetwarzania na podstawie zapytania

Implementacja funkcji agregujących dostosowanych do wykorzystanej technologii oraz sposobu dostarczenia danych przez element dropwizard architektury

Implementacja serwera RMI do zdalnego składania topologii jak również wariantu uruchomienia topologii z linii komend

Integracja, testowanie i naprawianie błędów całości architektury w każdej iteracji projektu

MC:

wstępne ustalenia dotyczące architektury i analiza potencjalnych rozwiązań,

sprawdzenie możliwości wykorzystania Cassandry jako bazy danych w projekcie, pod kątem zapytań w postaci SQL,

badania dotyczące potencjalnych źródeł danych strumieniowych, w szczególności darmowych strumieni dla danych pogodowych, bądź rynkowych kursów akcji,

opracowanie wykorzystania technologii Dropwizard, zadresowanie problemu C10K,

przygotowanie serwisów Dropwizard'a wraz z odpowiadającym im klientem danych giełdowych,

wytworzenie spójnej struktury interfejsów opisujących dane wejściowe, uspójnionych na całość wejściowego strumienia danych,

stworzenie producentów i klientów Kafki dla strumienia danych,

przygotowanie dokumentacji odpowiadającej za wytworzenie własnych strumieni wejściowych.
