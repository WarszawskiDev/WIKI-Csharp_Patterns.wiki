## Rodzaj
> Wzorce wytwórcze

## Definicja
> * Pozwala na klonowanie obiektów według założonej strategii
> * Możesz mieć różne strategie tworzenia klonów tego samego obiektu

## UML
![](http://www.dofactory.com/images/diagrams/net/prototype.gif)

## Opis diagramu
> * **Prototype** - klasa abstrakcyjna, posiada metodę abstrakcyjną do tworzenia kopii samej siebie
> * **ConcretePrototype** - dziedziczy po **Prototypie**, posiada deklarację metody do klonowania
> * **Client** - Wywołuje tworzenie klonów

## Przykłady zastosowania
> * Masz już gotowy obiekt, ale potrzebujesz drugiego takiego samego jak ten, lub ewentualnie troszeczkę innego, ale zblizonego

## Kiedy stosować?
> * Jak chesz tworzyć kopie jakiegoś obiektu

## Używany
> Średnio często

## Źródła
> http://www.dofactory.com/net/prototype-design-pattern