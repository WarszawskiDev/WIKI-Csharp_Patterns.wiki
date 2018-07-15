## Rodzaj
> Wzorce wytwórcze

## Definicja
> * Tworzy i trzyma jedną instancję klasy
> * Stosuje Lazy Initialization
> * trzyma jedynie jedną ścieżkę dostępu do instancji

## UML
![](http://www.dofactory.com/images/diagrams/net/singleton.gif)

## Opis diagramu
> --

## Przykłady zastosowania
> * Powiedzmy, że mamy do napisania jakąś metodę, która zarządza czymś tam. Wtedy robimy sobie jedną klasę, która nam wszystko trzyma. Np. napisanie LoadBallancera, który zawsze musi mieć jedną instancję trzymającą wszystkie informacje o obiektach.
> * Mamy jakąś klasę z konfiguracją, którą chcemy pobrać tylko raz, przy pierwszym odwołaniu, a static nie wydaje się nam dostatecznie wystarczający.

## Kiedy stosować?
> * Mamy klasę, której chcemy mieć jedynie jedną instancję
> * Chcemy mieć pewność, że ktoś na pewno nie utworzy kolejnej instancji klasy

## Używany
Często

## Źródła
> http://www.dofactory.com/net/singleton-design-pattern