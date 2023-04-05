# Erstellen von Umgebungsvariablen in Spring.

## Was sind Umgebungsvariablen bzw. Konfigurationen?

Umgebungsvariablen sind Variablen, die in einem Betriebssystem oder einer Anwendung definiert werden und Informationen über die Umgebung liefern, in der die Anwendung ausgeführt wird. Diese Variablen können von jeder Anwendung innerhalb der Umgebung aufgerufen werden und enthalten Informationen wie Pfadangaben, Benutzer- und Systemkonfigurationen oder temporäre Speicherorte.

Erstellen einer Variable.

![Bildschirmfoto vom 2023-04-05 20-52-32](https://user-images.githubusercontent.com/126405148/230180011-79a513ad-4f15-451e-9eb8-9a4ea002f74d.png)

Wir erstellen ein @Value im Controller, das auf ein Mapping verweist.

Im Bild haben wir einen String name, der in @GetMapping im Return aufgerufen wird.

Im @Value wird entweder der Wert direkt in "" codiert, was zum Testen sehr nützlich ist,
aber normalerweise auf einen Pfad verweist. 

In diesem Fall auf greetings.name, der sich in application-prod.properties befindet.
Für uns wäre es also z.B. möglich einmal auf MongoDB Atlas für den Client 
und einmal auf MongoDB local für den Entwickler zu verweisen.

Dazu erweitert man die application-prod.properties um eine apllication-dev.properties.
oder einen anderen beliebigen Namen apllication-XXX.properties. 


### Die entsprechenden Umgebungen können dann wie folgt aufgerufen werden

Klick on >> >> edit Configurations im Backend

![Bildschirmfoto vom 2023-04-05 21-18-54](https://user-images.githubusercontent.com/126405148/230183577-758d38af-0128-42bb-a68d-baaa516d626f.png)

und dann hier im Active Profile angeben, ob dev oder prob.
oder welcher Name auch immer für die Application-....properties vergeben wurde.


![Bildschirmfoto vom 2023-04-05 21-19-37](https://user-images.githubusercontent.com/126405148/230184363-4f2b3d3a-cd88-4669-9648-8993b64654d0.png)

Beim Start des Backends kann dann ausgewählt werden, welche Entwicklungsumgebung gestartet werden soll. 

### Einige Gründe, warum wir Umgebungsvariablen nutzen könnten, sind:
1. Flexibilität: Umgebungsvariablen bieten Flexibilität, indem sie es ermöglichen, Einstellungen und Konfigurationen zu ändern, ohne den Quellcode der Anwendung ändern zu müssen. Beispielsweise können Sie eine Umgebungsvariable für eine Datenbank-URL verwenden und diese leicht ändern, wenn Sie die Datenbank-URL ändern müssen, ohne den Quellcode der Anwendung zu ändern.

2. Sicherheit: Umgebungsvariablen können verwendet werden, um vertrauliche Informationen wie API-Schlüssel, Passwörter oder andere sensible Informationen zu speichern. Auf diese Weise müssen diese Informationen nicht direkt in der Anwendung gespeichert werden, wodurch das Risiko von Sicherheitsverletzungen oder Datenlecks verringert wird.

3. Portabilität: Wenn Sie eine Anwendung auf mehreren Umgebungen ausführen müssen, können Sie Umgebungsvariablen verwenden, um die Anwendung auf verschiedenen Systemen ohne Anpassungen zu betreiben. Beispielsweise kann eine Umgebungsvariable verwendet werden, um den Pfad einer externen Bibliothek zu definieren, die auf verschiedenen Betriebssystemen unterschiedlich ist.


_Insgesamt bieten Umgebungsvariablen eine flexible Möglichkeit, Informationen und Einstellungen in einer Anwendung zu speichern und zu verwalten, die unabhängig von der Umgebung ist, in der die Anwendung ausgeführt wird._