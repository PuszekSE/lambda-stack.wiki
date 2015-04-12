**Architektura lambda** zajmuje się przetwarzaniem ogromnych ilości danych w taki sposób, aby wypośrodkować opóźnienie, przepustowość i tolerancje błędów. Opisuje system złożony z 3 warstw: **przetwarzania wsadowego, przetwarzania czasu rzeczywistego oraz warstwy obsługującej**, która odpowiada na zapytania.

![tradycyjna architektura lambda](http://1.bp.blogspot.com/-tTZ1X9VtyxQ/VP3ZomjsV6I/AAAAAAAAAgk/fzJyvBD2N8g/s1600/traditional_lambda.png)

Architektura ta ma jednak pewne wady. Dwa potoki przetwarzania powodują **rozrost topologii** co wiąże się ze zwiększeniem kosztów oraz trudnością realizacji architektury. Dodatkowo przetwarzanie wsadowe i strumieniowe wymagają odrębnego kodu. Powstały frameworki takie jak **Summingbird** czy **Lambdoop** umożliwiające wykorzystanie tego samego kodu zarówno w przetwarzaniu wsadowym jak i w przetwarzaniu czasu rzeczywistego, jest to dodatkowy narzut, który co prawda ułatwia utrzymanie kodu, ale powoduje dalszy rozrost topologii. Dodatkowo jest to w zasadzie technologia NoSQL co dodatkowo komplikuje pisanie kodu przetwarzającego dane.

Wobec tego proponujemy