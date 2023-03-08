# OOP advanced

## Encapsulation

**Information Hiding**

Attribute einer Klasse als `private` deklarieren z.B. Getter/Setter. Damit kümmert sich die Klasse um die Ausgabe und Zuweisung der Attribute. Für andere Klassen nicht sichtbar wie die Klasse dies macht.

## Interface

Interfaces sind Sammlungen von Funktionen (Methoden) die von anderen Klassen implementiert werden können, durch das Schlüsselwort `implements` gefolgt von dem Namen des Interfaces.

z.B.

```
public class Pet implements Feedable {
    ...
}
```