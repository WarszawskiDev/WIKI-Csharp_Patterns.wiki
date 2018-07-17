## Rodzaj
> Wzorzec strukturalny

## Definicja
> Pozwala oddzielić abstrakcję klasy od jej implementacji

## UML
![](https://www.dofactory.com/images/diagrams/net/bridge.gif)

## Opis diagramu
> **Abstraction** - klasa trzymająca referencję do implementatora typu protected i posiadająca metodą wywołująca potrzebne metody implementatora
> **RefinedAbstraction** - Rozszerza **Abstraction**. Ten obiekt prezentujemy klientowi
> **Implementator** - abstrakcyjna klasa, definiuje interfejs konkretnej implementacji
> **Concrete Implementator** - implementuje **implementator**, przedstawia jego konkretną reprezentację

## Przykłady zastosowania
> * Jak chcemy podmieniać implementację jakiegoś obiektu bez konieczności adaptacji
> * Jeżeli chcemy ukryć implementację przed klientem i zostawić sobie okno na jej podmienianie, zmienianie

## Kiedy stosować?
> * Gdy chcemy ukryć implementację przed klientem, co pozwala na zmianę implementacji bez zmiany interfejsu
> * Odseparować ipmlementację od interfejsu
> * Chcesz wiązać implementację w trakcie działania programu

## Używany
> Średnio często

## Źródła
> * https://stackoverflow.com/questions/319728/when-do-you-use-the-bridge-pattern-how-is-it-different-from-adapter-pattern
> * https://pl.wikipedia.org/wiki/Most_(wzorzec_projektowy)
> * https://www.dofactory.com/net/bridge-design-pattern

## Różnice
> * **Adapter** vs **Bridge** w budowniczym możesz zmienić lub wymienić implementację bez zmiany kodu klienta. W adapterze nie
> * **Adaptera** używasz jeżeli masz jakąś funkcjonalność i chcesz ją dostosować. Mostu używasz, jak masz jakąś funkcjonalność i chcesz ją dostosować, ale możliwe, że będziesz ją potem rozbudowywał lub modyfikował
> * Często spotykanym przykładem porównania mostu i adpatera jest: Jeżeli definiujesz specyfikację dla sterowników jakiegoś np. urządzenia, to stosujesz most. Jeżeli masz już sterowniki i chcesz je dostosować, stosujesz adapter
> * Adapter od mostu rózni się na dobrą sprawę tym, że w moście dodana jest dodatkowo klasa abstrakcyjna Implementator, czyli kolejna warstwa abstrakcji. To ona właśnie sprawia, że klienta nie obchodzi totalnie implementacja i możemy ją dowolnie zmieniać i ile będzie definiowała interfejs implementatora