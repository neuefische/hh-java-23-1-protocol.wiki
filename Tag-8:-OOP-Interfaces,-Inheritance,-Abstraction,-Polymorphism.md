# OOP advanced

## Encapsulation

**Information Hiding**

Attribute einer Klasse als `private` deklarieren z.B. Getter/Setter. Damit kümmert sich die Klasse um die Ausgabe und Zuweisung der Attribute. Für andere Klassen nicht sichtbar wie die Klasse dies macht.

## Interface

Interfaces sind Sammlungen von Funktionen (Methoden) die von anderen Klassen implementiert und verwendet werden können. Sie können _keine_ Attribute (Eigenschaften) enthalten. Sie werden häufig zur Vereinheitlichung verwendet.

### Erstellung
In IntelliJ Rechtsklick auf den gewünschten Ordner --> New --> Java Class

<img width="742" alt="Bildschirm­foto 2023-03-08 um 15 17 41" src="https://user-images.githubusercontent.com/116020765/223740657-53979436-a268-410d-9522-3e2f360a780a.png">

Dann Interface wählen

<img width="334" alt="Bildschirm­foto 2023-03-08 um 15 06 52" src="https://user-images.githubusercontent.com/116020765/223741033-c8d2a3d6-aeb1-4373-ab08-9abd8e341e8d.png">

Konvention: Namen von Interfaces werden groß geschrieben und sollten auf ...able enden z.B. `Feedable`

### Methoden-Signaturen
In Interfaces schreibt man lediglich Methoden-Signaturen

z.B. (in Interface Feedable)
```
public void feed(int amount);
```
Da in einem Interface automatisch alle Methoden `public` sind kann dies auch weggelassen werden, also
```
void feed(int amount);
```

### Implementierung des Interface
Durch das Schlüsselwort `implements` gefolgt von dem Namen des Interfaces. Klassen können beliebig viele Interfaces implementieren.

z.B.

```
public class Pet implements Feedable {
    ...
}
```

### Implementierung der Methoden
Implementiert eine Klasse ein Interface, so muss jede Methode in der Klasse überschrieben werden. Das `public` Schlüsselwort ist hier zwingend notwendig.

z.B. (in Klasse Pet)

```
@Override
public void feed(int amount) {
    hungry = false;
}
```

@Override zeigt an, dass die Methode an anderer Stelle definiert wurde.


### Ausführung

Man kann auch Variablen vom Typ eines Interface erstellen und ihnen ein Objekt zuweisen, dessen Klasse das Interface implementiert hat.

z.B.

```
Feedable petOne = new Pet();
```

Eine Erstellung eines Objektes (Instanz) von einem Interface ist _NICHT_ möglich.



## Inheritance

### Allgemeines

Zu deutsch "Vererbung". Klassen können von anderen Klassen erben. Hierbei werden sowohl Methoden (Funktionen) als auch Attribute (Eigenschaften) vererbt. Auch von der implementierte Interfaces werden vererbt.

![Image not found](https://i.ibb.co/GJY066H/vehicle-class-diagram.png)

**Vokabeln:**

* Elternklasse / Parent Class / Superclass: Die Klasse die vererbt (s. Abb. Vehicle)
* Kindklasse / Child Class / Subclass: Die Klasse die erbt (bzw. die Superclass erweitert) (s. Abb. Car, Airplane)

Subclasses können nur von _einer_ anderen Superclass erben. Beliebig viele Subclasses können aber von einer Superclass erben.

Eine Kindklasse hat nur eine Elternklasse. Eine Elternklasse hat beliebig viele Kindklassen.

Eine Vererbung in Reihe ist auch möglich. Auch eine Elternklasse darf eine Elternklasse haben.

Vererbung sollte nur dann verwendet werden wenn es logisch Sinn macht, nicht nur um Code zu sparen!

### Vererben (Erweitern)

Die Vererbung gibt man in der Subclass an durch das Schlüsselwort `extends`

z.B.

```
public class Dog extends Pet {
    ...
}
```
Hier erbt die Klasse `Dog` von der Klasse `Pet` und übernimmt somit automatisch alle Attribute und Methoden die in der Klasse `Pet`definiert wurden. Diese müssen also nicht mehr in der Klasse `Dog` wiederholt werden.

Man kann allerdings die Klasse `Dog` um Attribute und Methoden erweitern die speziell auf Hunde zutreffen, nicht aber allgemein auf jede Art von Haustier.

### private vs. protected

Attribute die mit `private` in der Superclass deklariert wurden können nicht von der Subclass abgerufen werden. Hier benutzt man das Schlüsselwort `protected`

### Konstruktor und Zugriff auf Superclass

Auf den Konstruktor der Superclass kann man durch `super()` zugreifen. Dies sollte man auch so im Konstruktor der Subclass tun.

z.B.
```
public Dog(String name, int age, String furColor) {
    super(name, age);
    this.furColor = furColor;
}
```
Auch kann man durch `super` auf Methoden der Superclass zugreifen.

z.B. (in Klasse Dog)
```
super.makeSound();
```
Dies führt dann die Methode `makeSound()` aus, so wie sie in der Klasse `Pet` definiert ist.


## Abstraction

In der Main lässt sich die (Super-)Klasse aufrufen und ein Objekt erstellen.
Dieses Objekt beschreibt aber nur die übergeordnete Kategorie; in unserem Beispiel Pet und nicht Dog oder Cat.

![image](https://user-images.githubusercontent.com/125737210/223812907-9faae920-cd32-45c7-8dd1-9b6c1d4fb956.png)

### Abstraction in der (Super-)Klasse

Um diesen Konflikt zu verhindern, kann man Klassen ***abstrahieren***.
Dies erfolgt in der ersten Zeile des Codes vor dem Namen der Klasse mit dem Ausdruck ```abstract```.

![image](https://user-images.githubusercontent.com/125737210/223814998-15e1f2a0-cdaf-43a7-82ed-299f13625408.png)

Eine typische ***Fehlermeldung***, wenn kein Objekt aus der Klasse mehr erstellt werden kann, wäre beispielsweise:

> _"java: Klasse ist abstrakt und kann nicht instanziert werden"_


Ergänzend dazu kann innerhalb der abstrakten Klasse eine abstrakte Methode erstellt werden.
Auch hier wird der Ausdruck ```abstract``` verwendet.
Es wird ***nur die Methodensignatur*** angelegt!

![image](https://user-images.githubusercontent.com/125737210/223822956-e7f3fe20-fbc4-4b1e-aff4-5292c370fc73.png)

### Aufruf in der (Sub-)Klasse

Auf die abstrakte Methode aus der abstrahierten Klasse (in unserem Beispiel Pet) kann innerhalb der Subklassen (Cat und Dog) zugegriffen werden und ein Rückgabewert erstellt werden.

![image](https://user-images.githubusercontent.com/125737210/223823826-1b87138f-8312-43f4-8e1e-fc3d6b2684d9.png)


## Polymorphism

### Übergeordnete Eigenschaft in der (Super-)Klasse erstellen

In der übergeordneten Klasse kann eine Eigenschaft erstellt werden, die auf alle Subklassen zutrifft. Die enthaltenen Werte können sich unterscheiden. In unserem Beispiel wird in der Klasse ```Pet``` eine Variable erstellt mit:

```
public String animalSound(){
    return "animal Sound";
}
```

In den Subklassen ```Cat``` bzw. ```Dog``` kann diese Eigenschaft ebenfalls aufgerufen und mit einem Return Wert zurückgegeben werden mit:

```
public String animalSound(){
    return "miau";
}
``` 

Im Gesamtkontext stellt es sich wie folgt dar. ```animalSound``` ist nun über die Main aufrufbar.

<img width="1415" alt="Bildschirm­foto 2023-03-08 um 14 59 51" src="https://user-images.githubusercontent.com/125737210/223824691-2ecb815e-95f8-4259-8584-4b44a2aea867.png">


### Polymorpher Aufruf der übergeordneten Eigenschaft

In der Main Klasse kann nun ein neues Objekt (hier Dog) erstellt und dessen Eigenschaft (hier animalSound) angezeigt werden.

![image](https://user-images.githubusercontent.com/125737210/223828545-ffddb59d-f94d-4c79-8abf-2cd8934c0d72.png)

Nachdem die Eigenschaft ```animalSound``` in Klasse und Subklasse vorhanden ist, kann die Erstellung auch so erfolgen:

![image](https://user-images.githubusercontent.com/125737210/223833210-3c73e1d9-d486-4101-ba81-66a81cfc9977.png)

Der tatsächliche Wert der Eigenschaft ```animalSound``` kommt aus der Klasse, deren Objekt mit dem Befehl ```new``` angelegt wurde (hier ```wuff``` in der Klasse ```Dog```.

Man spricht von ***Polymorphie***, da in dem Ausdruck zwei verschiedene Klassen stecken.

Ein weiteres Beispiel für Polymorphie ist folgendes, bei dem eine Variable vom Typ ```List``` erstellt wird, die eine ```ArrayList``` beinhaltet:

![image](https://user-images.githubusercontent.com/125737210/223835204-4cbc3ee3-ee4a-489f-8ad2-87d492e2663a.png)


## static & final

Das Keyword ```static``` vor einer Variablen (oder Methode/Klasse) besagt, dass diese Variable für ***alle Objekte gleich*** gesetzt wird.
Legt man eine static Variable in der übergeordneten Klasse (hier Pet) an, ***überschreibt*** diese Variable die Werte in den Unterklassen.

![image](https://user-images.githubusercontent.com/125737210/223954690-6246e699-874c-4f3d-9890-58f6a1451213.png)

Eine Änderung der static Variablen ist in der Main trotzdem möglich.

<img width="242" alt="Bildschirm­foto 2023-03-09 um 08 47 24" src="https://user-images.githubusercontent.com/125737210/223956578-52f94f05-ec52-4976-b42e-7baddd7d2612.png">

### Speicherverhalten
***Ohne*** den Zusatz ```static``` wird die Eigenschaft für ***jedes Objekt*** abgespeichert.
***

***Mit*** dem Zusatz ```static``` wird nur einmal für die ganze Klasse (und Subklasse) abgespeichert.

### Überschreiben verhindern
Wenn das Überschreiben einer static Variable verhindert werden soll, kann dies mit dem Zusatz ```final``` gesetzt werden.
Die Schreibweise des Variablennamen sollte abgeändert werden in ***GROSSBUCHSTABEN***.

<img width="242" alt="Bildschirm­foto 2023-03-08 um 16 17 13" src="https://user-images.githubusercontent.com/125737210/223957536-b3983cfd-8297-497c-a30e-4fff2c291421.png">


## Florians Weisheit des Tages
> **_Haustiere muss man füttern, sonst sterben sie!_** 