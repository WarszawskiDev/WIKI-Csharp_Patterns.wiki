## Rodzaj
> czynnościowe (behawioralne)


## Definicja
> * Definiujesz sobie jakieś algorytmu o wspólnym interfejsie, które możesz podmieniać w czasie rzeczywistym działania aplikacji niezależnie od korzystających z nich użytkowników
> * Pozwala na łatwiejsze wymienianie, dodawania algorytmów, na łatwiejsze testowanie algorytmów, bazuje na komppzycji a nie dziedziczeniu
> * Eliminuje spaghetti code (sewkencję if/else)
> * Z wad, to zwiększa się liczba obiektów i jest troszkę nakład komunikacji

## UML


## Opis diagramu


## Przykłady zastosowania
> * mamy program generujący statystyki dotyczące jakiegoś języka. W zależności od języka mechanizm ten musi działać troszeczkę inaczej. Chcielibyśmy, aby nasz program był uniwersalny i obsługiwał wiele języków programowania, a także by w przyszłości istniała możliwość dodawania nowych
> * Oficjalna wirtualna maszyna Javy HotSpot wykorzystuje wzorzec Strategia w wewnętrznej implementacji mechanizmu odśmiecania pamięci, oferując do wyboru kilka algorytmów różniących się właściwościami. Programista wybiera strategię odśmiecania najlepiej dopasowaną do profilu jego aplikacji.

## Kiedy stosować?
> * Jak chcemy mieć kilka łatwo edytowalnych, modyfikowalnych i wymienialnych algorytmów do obsługi rządań


## Używany
> Często


## Źródła
> * https://www.dofactory.com/net/strategy-design-pattern
> * https://pl.wikipedia.org/wiki/Strategia_(wzorzec_projektowy)