## Rodzaj
> Czynnościowy (Behavioralny)


## Definicja
> * Pozwala na dostęp do kolekcji bez ujawniania jej implementacji
> * Zapewnia sekwencyjny dostęp do obiektów zgrupowanych w większym obiekcie
> * Może zapewnić różne sposoby iterowania listy obiektów


## UML
> ![](https://www.dofactory.com/images/diagrams/net/iterator.gif)


## Opis diagramu
> * **Iterator** - Definiuje interfejs do dostępu do obiektu
> * **ConcreteIterator** - Implementuje konkretny iterator na podstawie interfejsu **Iterator**
> * **Aggregate** - Definiuje interfejs do tworzenia iteratora
> * **ConcreteAggregate** - Implementuje interfejs **Aggregate**


## Przykłady zastosowania
> * Masz do obsłużenia liste obiektów i chcesz to zrobić szybko, wielowątkow, obiekt po obiekcie
> * Chcesz, żeby ludzie zawsze poruszali się po Twojej liście z wyznaczony przez Ciebie sposób (np co drugi element tylko)


## Kiedy stosować?
> * Chcesz udostępnić dostep do zawartości obiektu zagregowanego bez ujawniania jego wewnętrznej implementacji
> * Jeśli chcesz umozliwić jednoczesne działanie wielu procesów, przechodzenia po obiektach zagregowanych (kilka procesów przesuwa się po liście i wykonuje na nich zadania. Dzięki czemu możemy zapewnić obsługę działań na obiektach jednej listy przez kilka procesów - GENIALNE!)
> * Jeśli chcesz zapewnić jednolity interfejs poruszania się po różnych zagregowanych strukturach


## Używany
> Bardzo często


## Źródła
> * https://www.dofactory.com/net/iterator-design-pattern
> * https://pl.wikipedia.org/wiki/Iterator_(wzorzec_projektowy)