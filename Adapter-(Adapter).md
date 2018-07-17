## Rodzaj
> Wzorzec strukturalny

## Inne formy
> **Adapter dwukierunkowy** - działa w dwie strony. Dzięki takiemu rozwiązaniu każda z klas może pełnić zarówno funkcję klienta jak i adaptowanego. Implementujemy go przy pomocy wielokrotnego dziedziczenia.

## Definicja
> * Adapter jest wzorcem, który pozwala współpracować klasom, które są niekompatybilne
> * Przekształca interfejs jednej klasy na interfejs drugiej
> * Opakowuje istniejący interfejs w nowy
> * Adapter pattern is to make one or more classes' interfaces look the same as that of a particular clas

## UML
**obiektowy**
![](http://www.dofactory.com/images/diagrams/net/adapter.gif)
**klasowy**
![](https://upload.wikimedia.org/wikipedia/commons/a/ae/AdapterV1_classes_pl.svg)

## Opis diagramu obiektowego
> **Target** - Klasa abstrakcyjna definiująca interfejs jaki chcemy otrzymać (taki, którego używa klient)
> **Adapter** - Przekształca interfejs klasy, którą chcemy przekształcić na nowy interfejs. Posiada pole prywatne przechowujące to co chcemy adaptować i definicję metody, która to zrobi. Dziedziczy po **Target**, czyli klasą, która reprezentuje wynik finalny.
> **Adaptee** - Definiuje to co wymaga adaptacji.
> **Client** - reprezentuje to, co będzie współpracowało z obiektem typu **target**

## Opis diagramu klasowego
--

## Konsekwencje stosowania klasowego
> * brak możliwości adaptowania klasy wraz z jej podklasami
> * możliwość przeładowania metod obiektu adaptowanego <- **?**
> * narzut wydajnościowy — tym większym, im większa jest niekompatybilność interfejsów

## Konsekwencje stosowania obiektowego
> * możliwość adaptacji klasy wraz z jej podklasami (związane jest to z wykorzystaniem składania obiektów)
> * możliwość dodawania nowej funkcjonalności
> * brak możliwości przeładowania metod obiektu adaptowanego
> * narzut wydajnościowy — tym większym, im większa jest niekompatybilność interfejsów

## Przykłady zastosowania
> * Mamy coś, co zwraca wartości tak nie jako 1, 0 i domyślna jako np. 2, a client potrzebuje true false. Wiemy, że dla 1 powinno być true, a dla 0 i 2 false. Możemy użyć adaptera, do dostosowywania tych wartości

## Kiedy stosować?
> * Ogólnie stosujemy go jak mamy interfejs jakiejś tam biblioteki i chcemy go owrapować na taki, który będzie dla nas wygodniejszy
> * Mówi się, że pozwala on współpracować klasom, które nie są kompatybilne

## Używany
> Średnio często

## Źródła
https://www.dofactory.com/net/adapter-design-pattern
https://pl.wikipedia.org/wiki/Adapter_(wzorzec_projektowy)