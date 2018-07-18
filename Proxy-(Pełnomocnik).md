## Rodzaj
> Wzorzec strukturalny


## Definicja
> * Jego celem jest utworzenie obiektu zastępującego inny obiekt. Stosowany jest w celu kontrolowanego tworzenia na żądanie kosztownych obiektów oraz kontroli dostępu do nich.


## UML
![](https://www.dofactory.com/images/diagrams/net/proxy.gif)


## Opis diagramu
> * Nie ma sensu opisywać, bo jest on zbyt ogólny


## Rodzaje/Przykłady zastosowania
> * (wirtualny) Mamy obiekt, którego tworzenie jest kosztowne, proxy, tworzy go na rządanie
> * (ochraniający) Kontroluje dostęp do obiektu, sprawdza, czy obiekt wywołujący ma prawa do obiektu wywoływanego
> * (zdalny)(Ambasador) Reprezentuje inny obiekt, będący w innej przestrzeni adresowej
> * (sprytne odwołanie) Pozwala na wykonanie dodatkowych akcji podczas dostępu do obiektu takich jak: zliczanie referecnji do obiektu czy ładowanie obiektu do pamięci

## Kiedy stosować?
> * J/W

## Używany
> Często


## Źródła
> * https://pl.wikipedia.org/wiki/Pe%C5%82nomocnik_(wzorzec_projektowy)
> * https://www.dofactory.com/net/proxy-design-pattern