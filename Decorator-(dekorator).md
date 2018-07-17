## Rodzaj
> Wzorce strukturalne


## Definicja
> * Dołącza dynamicznie dodatkowe funkcjonalności do obiektu. Stanowi alternatwę, dla sub-klas (dziedziczenia)
> * Dekorator posiada pole w którym możemy podmieniaćkomponent, którego funkcjonalność chcemy rozszerzyć. Dzięki temu możemy sobie porpzez metodę do dekoratora wkładać komponent, a następnie go używać na tym właśnie komponencie.


## UML
![](https://www.dofactory.com/images/diagrams/net/decorator.gif)


## Opis diagramu
> * **Component** - Definiuje interfejs funckjonalności, które mogą być dynamicznie dodawane do obiektów
> * **ConcreteComponent** - Definiuje konkrenty obiekt, który może być dekorowany
> * **Decorator** - trzyma referencję do dekorowanego obiektu(protected), posiada metodę, do podmieniania dekorowanego obiektu, posiada metodę do wywoływania bazowej funkcji dekorowanego obiektu z możliwością dalszego przeslaniania
> * **ConcreteDecorator** dziedziczy po dekoratorze, konkretnie implementuje docelową dekorację obiektu


## Przykłady zastosowania
> * Mamy kilka różnych obiektów, które coś tam robią, ale np. chcielbyśmy na każdy z tych obiektów raz na jakiś czas przypinać jakieś bardziej szczegółowe logi typu logowanie przed wywołaniem metody obiektu, że metoda została własnie wywołana
> * Mamy jakiś stream i chcemy go obudować np. szyfrowaniem, kompresją w zależności od tego co nim leci i czy jest to wymagane.


## Kiedy stosować?
> * Jak mamy jakiś obiekt z jakąś funkcjonalnością, którą chcemy rozszerzać. Ewentualnie jak mamy kilka obiektów dla których potrzebujemy dodatkowe funkcjonalności, ale nie chcemy tworzyć subklas
> * Kiedy mamy jakąś klasę, ale funckjonalność chcemy rozszerzyć, tylko dla jednej instancji (obiektu) danej klasy.
> * Subklasy rozszerzają funkcjonalność dla każdej instancji. Dekorator potrafi tylko dla jednej, wybranej, lub żadnej
> * Subklasy rozszerzają funkcjonalność klasy w momencie kompilacji. Dekorator może modyfikować rozszerzanie funkcjonalności w trakcie działania programu


## Używany
> Średnio często


## Źródła
> * https://www.dofactory.com/net/decorator-design-pattern
> * https://stackoverflow.com/questions/1549743/when-to-use-the-decorator-pattern