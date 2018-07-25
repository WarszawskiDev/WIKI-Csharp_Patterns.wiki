### Zalety DI
> * jest to najpopularniejsza chyba implementacja parafygmatu odwrócenia sterowania IoC
> * likwiduje problem zaszytych na stałę zależności
> * wprowadza fajnie warstwę abstracji. Łatwo zmienić implementację interfejsu
> * ułatwia testy
> * no igeneralnie polega na wprowadzeniu serwisu, który automatycznie uzupełnia zależności

### Występuje kilka podstawowych metod realizacji DI
> * **Constructor Injection** - tworzymy obiekt, który ma być wstrzyknięty i w trakcie tworzenia innego obiektu wstrzykujemy go
> * **Setter Injection** - najpierw tworzymy instancję, a potem setterem ustawiamy zależność na obiekcie
> * **Interface Injection** - tak jak w C#

---

### Service Locator
> Daje nam bezpośredni dostęp do całego kontenera
* Zarządzanie czasem życia obiektów? Znika
* Jawne deklarowanie zależności? Znika
* Zasada Single Responsibility Principle, pięknie współgrająca z DI? Znika
* Testowalność? Znika

* Generalnie niszczy całe założenie DI jakim jest - wstrzykuj zależności JAWNIE

wygląda tak:
> * --public Foo() {
> * ----this.bar = ServiceLocator.Resolve<Bar>();
> * --}