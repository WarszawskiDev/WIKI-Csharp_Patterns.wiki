## Rodzaj
> czynnościowe (behavioralne)

## Definicja
> * Definiuje relację jeden d owielu pomiędzy obiektami. Dzięki czemu kiedy jeden obiekt zmieni swój stan, wszystkie jego dependencies zostaną o tym poinformowane i automatycznie zupdateowane
> * Mamy jeden obiekt obserwowany, który obserwuje zero lub więcj obserwatorów, tyle, że jak jest ich zero, to jest to bez sensu trochę.

## UML
![](https://www.dofactory.com/images/diagrams/net/observer.gif)


## Opis diagramu
> * **Subject** - klasa abstrakcyjna, posiada listę swoich obserwatorów, definiuje interfejs do dodawania i usuwania obserwatorów oraz definiuje interfejs metody/metod, służac-ej/ych do powiadamiania innych obiektów o akcji
> * **ConcreteSubject** - Dziedziczy po **Subject**, trzyma state obiektu, który jest obserwowany, posiada metodę do pobierania/zmieniania stanu
> * **Observer** - klasa abstrakcyjna,definiuje interfejs który zostanie wywołany, kiedy zostanie podjęta decyzja o informowaniu obserwatorów o zmianie stanu.
> * **ConcreteObserver** - dziedziczy po **Observer** Utrzymuje referenjcę do konkretnego obserwowanego obiektu, ma jakiś tam swój stan, metodę, która jest wywoływana jak stan obiektu, który obserwuje się zmieni

## Przykłady zastosowania
> * fajnym przykładem jest system gdzie mamy giełdę i inwestorów. Każdy inwestor jest powiadamiany, gdy zmieni się wartość akcji
> * Świetnym przykładem jest również student i tablcia wiadomości. Studenci wpinają się jako obserwatorzy w tablicy wiadomości i kiedy zostanie ona zaktualizowana dostają informację
> * Kiedy chcesz coś obserwować na facebooko, to dodajesz się do listy obserwatorów. W momencie, kiedy coś się zmieni na tym, co polubiłeś dostajesz informację


## Kiedy stosować?
> * Jak chcemy dodać do jakiegoś obiektu listę obserwatorów

## Używany
> * Bardzo często

## Źródła
> * https://www.dofactory.com/net/observer-design-pattern
> * https://pl.wikipedia.org/wiki/Obserwator_(wzorzec_projektowy)