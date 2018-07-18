## Rodzaj
> Wzorzec strukturany

## Definicja
Tworz mechanizm współdzielenia obiektu o niewielkim rozmiarze przez system. Chodzi o to, żeby ograniczyć duplikację obiektów w systemi i zwiększyć wydajność.

## UML
![](https://www.dofactory.com/images/diagrams/net/flyweight.gif)

## Opis diagramu
> --

## Przykłady zastosowania
> * Mamy mapę. Na mapie mamy drzewa. Jeżeli chcielibyśmy utworzyć w pamięci dwa tysiące drzew i w każdym mieć nowe instancje gałęci, liści itp. itd. to zabraknie nam pamięci. Pyłek służy do tego, żeby tworzyć jedynie jedną instancję rzeczy powtarzalnych. W przypadku drzew wszystkie wyglądają tak samo, czyli potrzebowali będziemy potrzebowali tak naprawdę jedną instancję drzewa, a jedyne czego potrzebujemy więcej, to współrzędne w ilości 2 tysiące. Teraz już system udźwignie 2 tysiące drzew bez problemu

## Kiedy stosować?
> * Jak mamy dużo obiektów powtarzalnych, które zajmują dużo pamięci i chcielibyśmy to zoptymalizować


## Używany
> Rzadko


## Źródła
> * https://www.dofactory.com/net/flyweight-design-pattern
> * https://pl.wikipedia.org/wiki/Py%C5%82ek_(wzorzec_projektowy)

## Różnice
> * W pewnym sensie jest odwrotnością fasady, bo pyłęk pokazuje jak stworzyć mnóstwo małych obiektów składających się na jeden, lub kilka(-naście, -dziesiąt) większych, a fasada pokazuje jak utworzyć jeden reprezentujący cały złożony system.
> * Kompozyt jest często używany wraz z Pyłkiem, by zaimplementować współdzielone liście w strukturze drzewa