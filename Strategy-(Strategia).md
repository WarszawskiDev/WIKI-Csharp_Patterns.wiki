## Rodzaj
> czynnościowe (behawioralne)


## Definicja
> * Definiujesz sobie jakieś algorytmu o wspólnym interfejsie, które możesz podmieniać w czasie rzeczywistym działania aplikacji niezależnie od korzystających z nich użytkowników
> * Pozwala na łatwiejsze wymienianie, dodawania algorytmów, na łatwiejsze testowanie algorytmów, bazuje na komppzycji a nie dziedziczeniu
> * Eliminuje spaghetti code (sewkencję if/else)
> * Z wad, to zwiększa się liczba obiektów i jest troszkę nakład komunikacji

## UML
![](https://www.dofactory.com/images/diagrams/net/strategy.gif)


## Opis diagramu
> * **Strategy** - Klasa abstrakcyjna, definiuje interfejs, który muszą implementować poszczególne strategie
> * **Concrete Strategy** - Implementuje **Strategy** i metody, któryc wymaga jej interfejs
> * **Context** - posiada referencję do wybranej strategii, strategię definiuje się poprzez wstrzyiwania jej do konstruktora, Posiada metody obudowującą metody strategi. Wywołując te metody wywoływane sa posszczególne metody strategii


## Przykłady zastosowania
> * mamy program generujący statystyki dotyczące jakiegoś języka. W zależności od języka mechanizm ten musi działać troszeczkę inaczej. Chcielibyśmy, aby nasz program był uniwersalny i obsługiwał wiele języków programowania, a także by w przyszłości istniała możliwość dodawania nowych
> * Oficjalna wirtualna maszyna Javy HotSpot wykorzystuje wzorzec Strategia w wewnętrznej implementacji mechanizmu odśmiecania pamięci, oferując do wyboru kilka algorytmów różniących się właściwościami. Programista wybiera strategię odśmiecania najlepiej dopasowaną do profilu jego aplikacji
> * posiadający swoje oddziały w kilku krajach różniących się obowiązującymi w nich przepisami podatkowymi. Klient implementuje podstawową, wspólną dla wszystkich funkcjonalność, zaś operację naliczenia podatku deleguje do strategii zaimplementowanej dla konkretnego kraju


## Kiedy stosować?
> * Jak chcemy mieć kilka łatwo edytowalnych, modyfikowalnych i wymienialnych algorytmów do obsługi rządań


## Używany
> Często


## Źródła
> * https://www.dofactory.com/net/strategy-design-pattern
> * https://pl.wikipedia.org/wiki/Strategia_(wzorzec_projektowy)