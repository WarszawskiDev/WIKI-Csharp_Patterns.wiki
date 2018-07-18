## Rodzaj
> Czynnościowy (Behawioralny)


## Definicja
> * Pamiątka eksportuje wewnętrzny stan obiektu, dzięki czemu potem obiekt może być przywracany do tego stanu
> * Nie narusza hermetyzacji (?)
> * Może przwchowywać tyle wewnętrznego stanu obiekltu ile jest Ci potrzebne. Jak zobie zaimplementujesz tworzenie kopii, tak będziesz miał
> * Wzorzec posiada równiez własne metody do przywracania stanu obiektu oryginalnego
> * jak robimy sobie backup obiektu przez wzorzec memento, to wiemy, że nikt nam tego backupu na pewno nie zmodyfikuje, co daje przewagę nad ręcznym tworzeniem kopii


## UML
![](https://www.dofactory.com/images/diagrams/net/memento.gif)


## Opis diagramu
> *  **Memento** - Zawiera metody SetState/GetState umożliwiające zapisanie/pobranie stanu. Ogólnie zawiera prywatne pole ze stanem, takiego typu jak struktura danych, która będzie przechowywana w pamiątce. Dodatkowo posiada metody, to zapisu i odczytu przechowywanej w tym polu struktury
> * **Caretaker** - Przechowuje bezpiecznie obiekt pamiątki/pamiątek. Dosłownie posiada pole prywatne typu **Memento** wraz z metodami, służącymi do zapisania/pobrania/usunięcia pamiątek
> * **Oryginator** - posiada swój własy tak jakby bierzący obiekt state-u. Posiada metody do tworzenie i przywracania pamiątki.


## Przykłady zastosowania
> * Procesor tekstu do zaimplementowania operacji "cofnij" oraz "ponów". Za każdym razem, kiedy użytkownik wykonuje jakąś akcję, tworzony jest obiekt pamiątki.


## Kiedy stosować?
> * Jak potrzebujemy stworzyć bezpieczny, niemodyfikowalny "backup" jakiegoś obiektu


## Używany
> rzadko


## Źródła
> * https://www.dofactory.com/net/memento-design-pattern
> * https://pl.wikipedia.org/wiki/Pami%C4%85tka_(wzorzec_projektowy)
