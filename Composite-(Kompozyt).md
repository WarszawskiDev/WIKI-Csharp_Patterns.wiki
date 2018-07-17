## Rodzaj
> Wzorzec strukturalny

## Definicja
> Pomaga reprezentować i tworzyć strukturę drzewiastą klas

## UML
![](https://www.dofactory.com/images/diagrams/net/composite.gif)

## Opis diagramu
> **Component** - deklaruje interfejs(strukturę) dla obiektów jakie będą przechowywane w drzewie, definiuje(abstrakcja) metody, do modyfikowania drzewa oraz do ewentualnego wykorzystywania obiektów, może definiować(abstrakcja) metody do dostępu do rodziców z poziomu dziecka
> **Leaf** - reprezentuje liść. Liść nie może mieć dzieci
> **Composite** - reprezentuje gałąź. Posiada implementację metod do dodawania, usuwania dzieci i pracy z obiektem
> **Client** - Pracuje na kompozycie. Dodaje, usuwa, itp. itd.

## Przykłady zastosowania
> * Np. do reprezentowania struktury stron w CMSie. Strona może mieć podstrony, tyle, że blokuje nam to możliwość wielokrotnego wykorzystania podstrony do różnych stron. Sprawdzi się to w przypadku stron artykułowych o strukturze drzewiastej. Struktury grafowej, chyba nie może reprezentować.

## Kiedy stosować?
> * Jak chcemy reprezentować coś jako strukturę drzewiastą

## Używany
> Często

## Źródła
> * https://www.dofactory.com/net/composite-design-pattern