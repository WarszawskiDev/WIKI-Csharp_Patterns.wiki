## Rodzaj
Wzorzec strukturalny

## Definicja
> Fasada wystawia interfejs do zestawu interfejsów w systemie. Pozwala na wywołanie wielu metod podsystemu jedną metodą nadsystemu


## UML
![](https://www.dofactory.com/images/diagrams/net/facade.gif)


## Opis diagramu
> * **Facade** - wie, które klasy podsystemu są odpowiedzialne za rządanie, deleguje rządanie klienta do odpowiednich obiektów podsystemu. Trzyma pryvatne referencje do wszystkich podsystemów, posiada metody wywołujące podsystemy w takiej formie/kombinacji, jakiej potrzebujemy
> * **Subsystem classes** - Implementują funkcjonalności podsystemu, obsługują pracę przekazaną od fasady, nie widzą o istnienu fasady, nie mogą posiadać referencji do niej


## Przykłady zastosowania
> * Mamy zadanie, którego praca składa się z wielu czynności, typu generowanie raportu. Najpier zbieramy dane z bazy, potem tworzymy plik, potem robimy z niego zipa, potem zabezpieczmy hasłem, potem wysyłamy mailem, potem wrzucamy na stfp. Jeżeli wszystkie te rzeczy wywoływane są w kliku miejscach, to obudowujemy je fasadą i tylko tworzymy rózne metody, np GenerateAndSend, lub GenerateAndProtectByPassAndSend


## Kiedy stosować?
> * Kiedy chcemy ukryć szczegóły dotyczące jakiegoś podsystemu, a jego złozone funkcjonalności udostępnić w uproszczonej formie jednej, lub kilku różnych metod


## Używany
> Bardzo często


## Źródła
https://www.dofactory.com/net/facade-design-pattern