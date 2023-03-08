# OOP advanced

## Encapsulation

**Information Hiding**

Attribute einer Klasse als `private` deklarieren z.B. Getter/Setter. Damit kümmert sich die Klasse um die Ausgabe und Zuweisung der Attribute. Für andere Klassen nicht sichtbar wie die Klasse dies macht.

## Interface

Interfaces sind Sammlungen von Funktionen (Methoden) die von anderen Klassen implementiert und verwendet werden können.

### Erstellung
In IntelliJ Rechtsklick auf den gewünschten Ordner --> New --> Java Class

<img width="742" alt="Bildschirm­foto 2023-03-08 um 15 17 41" src="https://user-images.githubusercontent.com/116020765/223740657-53979436-a268-410d-9522-3e2f360a780a.png">

Dann Interface wählen

<img width="334" alt="Bildschirm­foto 2023-03-08 um 15 06 52" src="https://user-images.githubusercontent.com/116020765/223741033-c8d2a3d6-aeb1-4373-ab08-9abd8e341e8d.png">

### Methoden-Signaturen
In Interfaces schreibt man lediglich Methoden-Signaturen

z.B. 
```
public void feed(int amount);
```
Da in einem Interface automatisch alle Methoden `public` sind kann dies auch weggelassen werden, also
```
void feed(int amount);
```

### Implementierung
Durch das Schlüsselwort `implements` gefolgt von dem Namen des Interfaces.

z.B.

```
public class Pet implements Feedable {
    ...
}
```