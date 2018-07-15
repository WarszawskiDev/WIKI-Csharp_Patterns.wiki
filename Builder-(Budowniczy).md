## Rodzaj
> Wzorce wytwórcze

## Definicja
Builder służy do oddzielania konstrukcji złożonego obiektu od jego reprezantacji.
Dzięki temu taki sam proces konstukcji może tworzyć różne reprezentacje.
Generalnie największymi zaletami wzorca jest ukrycie budowy złożonego, kilku elementowego obiektu oraz gwarancja, że przed końcem jego budowania żadna inna metoda go nie użyje.

## UML
![](http://www.dofactory.com/images/diagrams/net/builder.gif)

## Opis diagramu
> * **Builder** - Klasa abstrakcyjna, zawiera abstrakcyjne metody specyfikujące metody służące do budowy obiektu oraz metodę, która zwraca finalny obiekt.
> * **Concrete Builder** - Zawiera deklarację metod do budowy obiektu z **Bildera**, pole prywatne do przechowywania budowanego obiektu **Produktu** oraz metodę zwracającą gotowy obiekt. Dziedziczy po klasie abstarkcyjne **Builder**
> * **Director** - Przyjmuje obiekt typu **Builder** aby następnie wywoałać jego metody do budowania obiektu. Generalnie służy jedynie do tego, aby wywoływać metody budujące obiekt.
> * **Product** - Reprezentuje typ produktu, który buduje wzorzec.

## Przykłady zastosowania
> * Posiadamy aplikację generującą instancje pojazdów. Budowanie każdego pojazdu odbywa się analogicznie (karoseria->silnik->koła->tapicerka), ale budowy poszczególnych elementów się różnią. Dlatego robimy abstrakcyjnego budowniczego i kilku konretnych budowniczych do budowania różnych typów pojazdów typu: ciężarówka/motocykl/samochód.

## Kiedy stosować?
> * Chcesz ukryć tworzenie implementacji obiektu
> * Chcesz tworzyć implementację zawsze w wyznaczonej kolejności (wywoływanie metod zawsze odbywa się w takiej samej kolejności)
> * Chcesz być pewien, że obiekt, którego tworzenie jest skomplikowane, skłąda się z wielu czynności, zawsze zostanie stworzony poprawnie
> * Chcesz zadbać o to by inni zawsze korzystali z obiektu w pełni stworzonego
> * Gdy chcemy tworzyć różniące się od siebie instancje. Np różne typy auta marki honda, gdzie honda to klasa dziedzicząca po car.
> * Generalnie budowniczy jest do takie tworzenia obiektu kawałek po kawałku.

## Używany
> średnio często

## Podobne wzorce
> Budowniczy jest bardzo podobny do fabryki abstrakcyjnej.
Jednak kluczową różnicą budowniczego jest to, że używamy go, gdy musimy stworzyć obiekt, którego budowa składa się z wielu etapów.

## Źródła
> http://www.dofactory.com/net/builder-design-pattern