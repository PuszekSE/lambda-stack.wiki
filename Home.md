#Uproszczona architektura lambda

**Architektura lambda** zajmuje się przetwarzaniem ogromnych ilości danych w taki sposób, aby wypośrodkować opóźnienie, przepustowość i tolerancje błędów. Opisuje system złożony z 3 warstw: **przetwarzania wsadowego, przetwarzania czasu rzeczywistego oraz warstwy obsługującej**, która odpowiada na zapytania.

![tradycyjna architektura lambda](http://1.bp.blogspot.com/-tTZ1X9VtyxQ/VP3ZomjsV6I/AAAAAAAAAgk/fzJyvBD2N8g/s1600/traditional_lambda.png)

Architektura ta ma jednak pewne wady. Dwa potoki przetwarzania powodują **rozrost topologii** co wiąże się ze zwiększeniem kosztów oraz trudnością realizacji architektury. Dodatkowo przetwarzanie wsadowe i strumieniowe wymagają odrębnego kodu. Powstały frameworki takie jak **Summingbird** czy **Lambdoop** umożliwiające wykorzystanie tego samego kodu zarówno w przetwarzaniu wsadowym jak i w przetwarzaniu czasu rzeczywistego, jest to dodatkowy narzut, który co prawda ułatwia utrzymanie kodu, ale powoduje dalszy rozrost topologii. Dodatkowo jest to w zasadzie technologia NoSQL co komplikuje pisanie kodu przetwarzającego dane.

Wobec tego proponujemy rozwiązanie rozwijane przez **[Health Market Science](http://brianoneill.blogspot.com/2015/03/delta-architectures-unifying-lambda.html)**. Tradycyjne podejście "RAD Stack" zakłada dobranie najlepszego narzędzia do każdej z warstw i stawianie osobnych frameworków dla każdej z warstw. W typowej topologii **Hadoop** pełni rolę siatki ochronnej - poprzez obliczenia wsadowe wyłapuje błędy w aktualnych danych i koryguje je. Zamiast tego HMS proponuje odwrócenie modelu lambda i delegację zadań warstwy wsadowej do warstwy przetwarzania czasu rzeczywistego, w tym wypadku do **[Storma](https://github.com/PuszekSE/lambda-stack/wiki/Storm)**.

Wykorzystując **[Cassandrę](https://github.com/PuszekSE/lambda-stack/wiki/Cassandra,-CQL)** jako bank danych, mamy możliwoć skorzystania z **[CQL](https://github.com/PuszekSE/lambda-stack/wiki/Cassandra,-CQL)** jako wygodnego w implementacji sposobu zapisu danych wynikowych Storma. CQL jest w dużej mierze uproszczonym SQL. Jego ograniczenia wynikają z nierelacyjnego charakteru bazy danych. Jest to rozwiązanie korzystne ze względu na istniejące frameworki integrujące CQL ze Stormem.

![uproszczona architektura lambda](http://2.bp.blogspot.com/-eWN052iz9LE/VP3Z-xVrQdI/AAAAAAAAAgs/l3d6Q8wNLcs/s1600/delta_architecture.png)

Topologia skupiona jest na stopniowym, przyrostowym uaktualnianiu stanu danych. Pluginy do Dropwizarda tworzą strumień danych podawany do systemu kolejkowego Kafka. Topologię działające na klastrze Storm są odpowiednio skonfigurowane, aby odczytywać dane strumieniowane z Kafki. Podczas wykonywania obliczeń na przychodzących danych Storm może przechowywać aktualny stan obliczeń w pamięci, lub korzystać do tego celu z Cassandry. Wyniki obliczeń zapisywane są w Cassandrze.

![](http://3.bp.blogspot.com/-5UtDXig5XZY/VP3aZ9tyg1I/AAAAAAAAAg0/HgXdPp-antI/s1600/sequence_diagram.png)
