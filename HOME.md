# Klasyfikacja podstawowa
***

## Podział wzorców projektowych

> * **Creational** (kreacyjne/konstrukcyjne) - opisujące proces tworzenia nowych obiektów; ich zadaniem jest tworzenie, inicjalizacja oraz konfiguracja obiektów, klas oraz innych typów danych
> * **Structural** (strukturalne) - opisujące statyczne związki pomiędzy klasami
> * **Behavioral** (czynnościowe/behavioralne/operacyjne) - opisujące dynamiczne związki pomiędzy obiektami

## Kolejny podział
> * **klasowe** - opisujące statyczne związki pomiędzy klasami
> * **obiektowe** - opisujące dynamiczne związki pomiędzy obiektami

### Wzorce kreacyjne
> * **[Budowniczy/Builder](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Builder-(Budowniczy))** (obiektowy)
> * **[Fabryka Abstrakcyjna/Abstract factory](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Abstract-Factory-(Fabryka-abstrakcyjna)---TO-DO)** (obiektowy)
> * **[Factory Method/Metoda wytwórcza](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Factory-Method-(Metoda-wytw%C3%B3rcza))** (obiektowy)
> * **[Prototype/Prototyp](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Prototype-(Prototyp))** (obiektowy)
> * **[Singleton](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Singleton-(Singleton))** (obiektowy)

### Wzorce strukturalne
> * **[Adapter](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Adapter-(Adapter))** (klasowy oraz obiektowy)
> * **[Decorator/Dekorator](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Decorator-(dekorator))** (obiektowy)
> * **[Fasada](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Facade-(Fasada))** (obiektowy)
> * **[Composite/Kompozyt](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Composite-(Kompozyt))** (obiektowy)
> * **[Bridge/Most](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Bridge--(Most))** (obiektowy)
> * **[Proxy/Pełnomocnik](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Proxy-(Pe%C5%82nomocnik))** (obiektowy)
> * **[Flyweight/Pyłek](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Py%C5%82ek-(flyweight))** (obiektowy)

### Wzorce czynnościowe/operacyjne
> * **[Chain of Responsibility/Łańcuch zobowiązań](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Chain-of-Responsibility-(%C5%81a%C5%84cuch-zobowi%C4%85za%C5%84))** (obiektowy)
> * **[Command/Polecenie](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Command---(Polecenie)---TO-DO)** (obiektowy)
> * **[Interpreter](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Interpreter-(Interpreter)-TO-DO)** (klasowy)
> * **[Iterator](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Iterator-(Iterator))** (obiektowy)
> * **[Mediator](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Mediator-(Mediator))** (obiektowy)
> * **[Memento/Pamiątka](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Memento-(Pami%C4%85tka))** (obiektowy)
> * **[Factory method/Metoda szablonowa](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Factory-Method-(Metoda-wytw%C3%B3rcza))** (klasowy)
> * **[Observer/Obserwator](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Observer-(Obserwator))** (obiektowy)
> * **[State/Stan](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/State-(Stan))** (obiektowy)
> * **[Strategy/Strategia](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Strategy-(Strategia))** (obiektowy)
> * **[Visitor/Wizytator](https://github.com/WarszawskiDev/Csharp_Patterns/wiki/Visitor-(Odwiedzaj%C4%85cy-wizytor)-TO-DO)** (obiektowy)

# Klasyfikacja rozszerzona
***

## Wzorce współbieżności
> definiują sposoby współdziałania wielu obiektów, wątków lub procesów; zaliczany do nich

> * **[Active object/Aktywny obiekt](https://pl.wikipedia.org/wiki/Active_object)**
> * **[Asynchroniczne sterowanie przez zdarzenia](brak)**
> * **[Udaremnianie (rozgraniczanie)](brak)**
> * **[Blokada z podwójnym zatwierdzaniem](https://pl.wikipedia.org/wiki/Blokada_z_podw%C3%B3jnym_zatwierdzeniem_(wzorzec_projektowy))**
> * **[Ochraniane wstrzymywanie]()**
> * **[Obiekt monitorujący]()**
> * **[Blokada zapisu i odczytu]()**
> * **[Zarządca procesów]()**
> * **[Pula wątków]()**
> * **[Pamięć dla wątków]()**
> * **[Reaktor]()**

## Wzorce odwzorowania O-R
> opisują (między innymi) wymianę danych pomiędzy warstwą danych a warstwą logiki biznesowej

> * **[Leniwa inicjalizacja](https://pl.wikipedia.org/wiki/Leniwe_inicjowanie_(wzorzec_projektowy))** - ogólnie lazy loading/inicialization i wszystko co lazy

# Pozostałe wzorce
***

## Powszechnie stosowane
> * **[Repository]()**
> * **[IoC]()**
> * **[IoC(DI)]()**
> * **[UnitOfWork]()**
> * ...

## Katalog (of Enterprise Application Architecture)
> * **[Spis](https://martinfowler.com/eaaCatalog/)** 

# Antywzorce
***
> Opisują czego nie robić w kodzie

> [Lista antywzorców z wyjaśnieniami](https://pl.wikipedia.org/wiki/Antywzorzec_projektowy)