## Rodzaj
> czynnościowe (behawioralne)


## Definicja
> * Pozwala zmieniać obiektowi jego zachowanie, gdy zmienia się jego stan wewnętrzny. W zależności od stanu obiekt może zmienić swoją klasę


## UML
![](https://www.dofactory.com/images/diagrams/net/state.gif)


## Opis diagramu
> * **Context** - definiuje interfejs jaki jest potrzebny użytkownikowi. Trzyma konkretną obecnie wykorzystywany obiekt stanu, posiada metodę do jego pobierania i podmieniania, obudowuje nową metodą jakieś tam metody, które posiadają obiekty stanu
> * **State** - jest to abstrakcyjny interfejst stanów. Definiuje interfejs który muszą zaimplementować metody stanów
> * **Concrete State** - dziedziczy po State, implementuje metody których wymaga interjest **State**


## Przykłady zastosowania
> * Mamy konto bankowe, które przyjmuje różne zachowania w zależności od ilości środków na konice. Przykładowo im więcej środków, tym większe oporcentowanie. Im więcej środków, tym większa pożyczkę można zaciągnąć. Im więcej środków, tym większy debet można zrobić jedną wypłatą. Pisanie kilka przypadków np. 10ciu w obrębie jednej skutkowało by spaghetti codem z dużą liczbą ifów, którego dalszy refaktoring byłby straszny. Dzieki wykorzystniu wzorca state unikamy speghetti code-u


## Kiedy stosować?
> * Jak mamy jakiś obiekt i chcielibyśmy, żeby jego zachowanie zmieniało się w zależności od jego stanu, czyli zestawu i wartości jego pól
> * Chcemy, żeby poszczególne zachowania obiektu były zdefiniowane niezależnie


## Używany
> Średnio często


## Źródła
> * https://www.dofactory.com/net/state-design-pattern