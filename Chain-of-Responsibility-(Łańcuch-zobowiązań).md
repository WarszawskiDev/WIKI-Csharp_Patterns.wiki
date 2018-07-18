## Rodzaj
> Wzorce czynnościowe (behawioralne, operacyjne)


## Definicja
> * Daje szansę na obsługę rządania wysłanego przez sendera więcej niż jednemu obiektowi
> * Wrzuca rządanie w łańcuch, aż któryś obiekt z łańcucha obiektów go obsłuży
> * Jeżeli obiekt z łańcucha nie zdecyduje się obsłużyć rządania, musi przekazać je dalej
> * W zależności od typu rządania obsługiwane jest ono inaczej, możemy iść po łąncuchu, aż spotkamy odpowiedni handler
> * Czasami żaden handler może nie pasowac do rządania i nie zostanie ono wcale obsłużone

## UML
![](https://www.dofactory.com/images/diagrams/net/chain.gif)


## Opis diagramu
> * **Handler** - definiuje interfejs do obsługi rządania, może mieć metodę do ustawiania kolejnego w łancuchu handlera do obsługi rządania, posiada metodę abstrakcyjną do obsługi requestu
> * **ConcreteHandler** - Implementuje interfejs narzucony przez Handler. Obsługuje request, a jak nie może, to przekazuje następnemu handlerowi
> * **Client** - korzysta z łańcucha

## Przykłady zastosowania
> * Rozpatrzmy drzewo dokumentu (DOM). Każdy element może mieć elementy - dzieci, oraz ma swój element - rodzica w którym się zawiera (poza elementem głównym - rootem). Użytkownik klika na któryś z elementów w drzewie. Jest to zarówno kliknięcie na ten element, jak i na elementy w których się znajduje ten element (rodziców - ponieważ znajdują się pod klikniętym elementem i kliknięcie może również dotyczyć ich). Elementy mogą mieć handler dla zdarzenia click - lub nie. Jeżeli obiekt posiada handler, obsługuje kliknięcie, i propagacja się kończy. Jeżeli handler uzna, że nie jest w stanie obsłużyć zdarzenia i zostanie wywołana odpowiednia metoda powodująca propagację wyżej, lub jeżeli obiekt nie posiada handlera, zdarzenie jest propagowane do rodzica klikniętego elementu. Cykl się powtarza dla rodzica - znowu, jeżeli potrafi on obsłużyć zdarzenie to propagacja się kończy, jeżeli nie, zdarzenie jest propagowane wyżej i wyżej, tak długo aż któryś z obiektów je obsłuży, lub propagacja osiągnie root element.

## Zalety:
> * elementy łańcucha mogą być dynamicznie dodawane i usuwane w trakcie działania programu
> * zmniejszenie liczby zależności między nadawcą a odbiorcami
> * implementacja pojedynczej procedury nie musi znać struktury łańcucha oraz innych procedur


## Wady
> * Wzorzec nie gwarantuje, że każde żądanie zostanie obsłużone
> * Śledzenie i debugowanie pracy działania łańcucha może być trudne


## Kiedy stosować?
> * Wzorzec znajduje zastosowanie wszędzie tam, gdzie mamy do czynienia z różnymi mechanizmami podobnych żądań, które można zaklasyfikować do różnych kategorii. Dodatkową motywacją do jego użycia są często zmieniające się wymagania


## Używany
> Rzadko/Średnio


## Źródła
> * https://www.dofactory.com/net/chain-of-responsibility-design-pattern
> * https://pl.wikipedia.org/wiki/%C5%81a%C5%84cuch_zobowi%C4%85za%C5%84_(wzorzec_projektowy)