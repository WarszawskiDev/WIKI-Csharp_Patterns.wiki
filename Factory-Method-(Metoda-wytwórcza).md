## Rodzaj
> Wzorce wytwórcze

## Definicja
> * Jest to wzorzec pozwalający na tworzenie obiektów. Pozwala klasie wytwórcy zadecydować, instancja którego obiektu ma być utworzona
> * Przenosi tworzenie instancji do podklas

## UML
![](http://www.dofactory.com/images/diagrams/net/factory.gif)

## Opis diagramu
> * **Product** - klasa abstrakcyjna, tworzy interfejs produktu, który metoda wytwórcza tworzy
> * **Concrete Product** - klasa reprezentująca gotowy obiekt, który będzie wytwarzany. Dziedziczy po klasie abstrakcyjnej **Product**
> * **Creator** - Klasa abstrakcyjna posiadająca metodę, abstrakcyjną (FactoryMethod) do tworzenia i zwracania obiektu zaraz po utworzeniu. Może również zawierać metodę (FactoryMethod), która posiada definicję tworzenie i zwracania domyślnego obiektu.
> * **ConcreteCreator** - dziedziczy po klasie abstrakcyjnej **Creator**, nadpisuje (FactoryMethod) do zwracania konkretengo obiektu.

## Przykłady zastosowania
> * Metoda do tworzenia książek. Dodaje w zależności od Creatora różne strony do każdej książki. Każda książka może mieć różne typy stron w różnej ilości

## Kiedy stosować?
> * Jak chcemy tworzyć różne obiekty bez wiedzy jakiego typu mają byc te obiekty
> * Jeżeli chcemy tworzyć po prostu instancje różnych klas. tj. na przykładzie samochodów tworzymy honda, toyota volvo gdzie wszystkie te auta dziedziczą po klasie car. Jeżeli chcielibyśmy tworzyć różne obiekty np. Hondy, to jest to już bardziej rozbudowana metoda tworzenia instancji i stosujemy budowniczego.

## Używany
Bardzo często

## Róznica pomiędzy builderem?
> * Builder zawsze wywołuje te same metody do tworzenie obiektu. Klasa **Buildera** definiuje jakie metody ma zawierać każdy z konkretnych budowniczych, tyle, że mogą się one róznić. Metoda wytwórcza zawiera po prostu jedną metodę, a co ta metoda zawiera nikogo nie obchodzi. Ma zwracać jeden typ obiektu i tyle.
> * W budowniczym mamy oddzielna metodę finalną do zwracania obiektu po wywołaniu metody budującej. W metodzie wytwórczej obiekt zwracany jest bezpośrednio z metody wytwórczej.
> * Factory method jest często określany jako prostsza wersja budowniczego.
> * Jak chcemy po prostu stworzyć obiekt, to stosujemy factory method, a jak chcemy stworzyć obiekt krok po kroku, to stosujemy budowniczego.

## Źródła
> http://www.dofactory.com/net/factory-method-design-pattern