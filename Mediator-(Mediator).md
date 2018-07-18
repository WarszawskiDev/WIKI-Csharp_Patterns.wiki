## Rodzaj
> Czynnościowy (Behawioralny)


## Definicja
> * Umożliwia zmniejszenie liczby powiązań między różnymi klasami, poprzez utworzenie mediatora będącego jedyną klasą, która dokładnie zna metody wszystkich innych klas, którymi zarządza
> * Nie muszą one nic o sobie wiedzieć, jedynie przekazują polecenia mediatorowi, a ten rozsyła je do odpowiednich obiektów
> * Generalnie jak mamy duż obiektów wzajemnie połączonych z dziwnej komunikacji, gdzie widzimy, że jak wymienimy jeden, t reszta się posypie -> powinniśmy zastosowac mediatora
> * Współpraca w obrębie mediatora odbywa się w dwie strony, to znaczy, że obiekty, którymi zarządza mediator wiedzą kto nimi zarządza i również mogą za ośrednictwem niego wpływać na inne obiekty, którymi medaitor zarządza


## UML
![](https://www.dofactory.com/images/diagrams/net/mediator.gif)


## Opis diagramu
> * **Mediator** - definiuje interfejs komunikacyjny pomiędzy wpiętymi w mediatora obiektami
> * **ConcreteMediator** - implementuje interfejs **Mediator**. Trzyma referencje do obiektów zarządzanych prze Mediator
> * **Collague classes** - Posiadają referencję do swojego mediatora, komunikuja się z mediatorem, gdy muszą nawiązać komunikację z innym obiektem. Ogólnie dzięki temu, że mają jego referencję, to mogą wywoływać jego metody publiczne, które to mogą robić coś z innymi obiektami wpiętymi w mediator


## Przykłady zastosowania
> * Chat room ze zdeyfiniowaną komunikacją kto ma widzieć czyje komunikaty
> * Chcemy stworzyć jeden centralny hub do zarządzanie poleceniami wszystkich wpiętych w niego klientów


## Kiedy stosować?
> * Jak mamy duży zestaw wzajemnie powiązanych obiektów
> * Chcemy mieć możliwość niezależnej zmiany interakcji pomiędzy zestawem obiektów


## Używany
> * Raczej rzadko


## Źródła
> * https://www.dofactory.com/net/mediator-design-pattern
> * https://en.wikipedia.org/wiki/Mediator_pattern