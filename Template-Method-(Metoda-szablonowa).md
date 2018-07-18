## Rodzaj
> czynnościowy (behavioralny)


## Definicja
> * Metoda ta odpowiada za zdefiniowanie szkieletu algorytmu. Wygląda to w taki sposób, że w metodzie tej robisz jakieś rzeczy, ale wykorzystujesz również jakieś metody, które nie są zdefiniowane i definiowane są dopiero potem przez konkretne implementacje metody szablonowej
> * Ogólnie powinniśmy ten wzorzec stosotwać tylko do wymieniania metod. Nie powinniśmy go stosować do wymieniania obiektów, ani całych implementacji, bo od tego są inne wzorce


## UML
![](https://www.dofactory.com/net/template-method-design-pattern)


## Opis diagramu
> * **AbstractClass** - definiuje jakie operacje musi mieć klasa konkretna, definiuje metodę **TemplateMethod** z sekwencją wywoływania operacji
> * **ConcreteClass** - Implementuje ciała metod, których wymaga **TemplateMethod**


## Przykłady zastosowania
> * Dobrym przykładem jest np. metod Przewieź. Zawsze trzeba załadować, przewieźć, rozładować i to wiem, ale w zależności od pojazdu każda z tych czynności będzie się wykonywała normalnie, ale zarzy ogólny jest taki sam. Czyli tworzymy metodę szablonową a potem każdą z trzech metod nadpisujemy w zależności od tego, czy jest to tir, rower, taczka, czy też samolot.
Dodatkowo możemy mieć różne metody załadunku, ale scope jest zawsze taki sam: załaduj, przewieź, rozładuj


## Kiedy stosować?
> * j/w


## Używany
> średnio często


## Źródła
> * https://www.dofactory.com/net/template-method-design-pattern
> * https://pl.wikipedia.org/wiki/Metoda_szablonowa_(wzorzec_projektowy)