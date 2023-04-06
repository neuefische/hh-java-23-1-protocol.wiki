# MongoDB Atlas
MongoDB Atlas stellt Kunden einen vollständig verwalteten Dienst in der global skalierbaren und zuverlässigen Infrastruktur von Google bereit. Mit Atlas können Sie Ihre Datenbanken auf einfache Weise mit wenigen Mausklicks oder per API-Aufruf verwalten.

MongoDB Atlas Anleitungsvideo [MongoDB Atlas](https://www.youtube.com/watch?v=sn71jqABQo8&list=PL8T0asp7R_W96hUokpspIPpExaSv39ny6&index=63)
## Dann müssen wir unsere Repository Klass umschreiben
MongoRepository ist eine von Spring Data MongoDB bereitgestellte Schnittstelle, die eine Reihe von Methoden definiert, um häufige CRUD-Operationen (Erstellen, Lesen, Aktualisieren und Löschen) in einer MongoDB-Datenbank durchzuführen.

Wir können direkt auf die Methoden der MongoRepository-Schnittstelle zugreifen, da es sich um eine Schnittstelle handelt und nicht um eine konkrete Klasse. In der Spring Framework verwenden wir normalerweise Schnittstellen, um eine Gruppe von Operationen zu deklarieren und dann von Spring automatisch die Implementierungen dieser Operationen zu generieren. In MongoRepository generiert Spring Data MongoDB automatisch die konkreten MongoDB-Operationen basierend auf den Namen und Parametern der Schnittstellenmethoden und mapped sie auf die MongoDB-Datenbank.
1. Repository
<p><img width="800" alt="repository" src="https://user-images.githubusercontent.com/72189810/230156355-b4794469-1799-4414-a6ef-ced01437ea65.png"></p>
2. Service
<p><img width="800" alt="service" src="https://user-images.githubusercontent.com/72189810/230156371-663cf70d-bffd-407f-9eb4-90fa258d27ff.png"></p>
3. Controller
<p><img width="800" alt="controller" src="https://user-images.githubusercontent.com/72189810/230156384-516ca824-4e1b-4ceb-aa8d-8360678f842d.png"></p>

## Schließlich testen wir unseren Code mit MongoDB Database
<p><img width="1440" alt="Screenshot 2023-04-05 at 20 01 42" src="https://user-images.githubusercontent.com/72189810/230165236-c704ea71-9602-477e-84a5-3b8fca8b0742.png"></p>

<p><img width="900" alt="Screenshot 2023-04-05 at 19 43 16" src="https://user-images.githubusercontent.com/72189810/230162249-9098ac57-1bb6-4055-855c-b0583e64f15c.png"></p>
<br/>
<br/>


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