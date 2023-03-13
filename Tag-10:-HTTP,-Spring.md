## HTTP

HTTP steht für Hypertext Transfer Protocol. Mithilfe dieses Protokolls lassen sich Daten in einem Netzwerk übertragen.
HTTP funktioniert nach dem sogenannten Client-Server-Prinzip. Die Daten werden zwischen einem Webserver und einem Webbrowser (auch Client genannt) übertragen. 

HTTP hat unter anderem folgende Methoden: 
•	GET (Abfrage)
•	POST (Hinzufügen)
•	PUT (Hinzufügen/Ersetzen)
•	PATCH (Ändern)
•	DELETE (Löschen)

#### URL

Der Begriff URL ist ein Akronym der Bezeichnung "Uniform Resource Locator". Damit wird eine Adresse bezeichnet, die einen Pfad zu einer bestimmten Datei auf einem Server angibt. Auf diese Quelle kann über ein Netzwerkprotokoll wie http, https oder ftp zugegriffen werden.

Beispiel:


![image](https://user-images.githubusercontent.com/126198310/224697484-ddd12c25-77e9-474e-89e7-2e5393e9acd4.png)


Man kann über HTTP Daten senden und empfangen. Ein GET Request hat keinen Body. Der Response aber schon. 
Der Header übermittelt wichtige Parameter und Argumente für die Übertragung von Dateien, z.B. gewünschte Sprache oder andere Informationen.

#### JSON (JavaScript Object Notation)

JSON ist ein Datenformat in einer einfachen lesbaren Textform für den Datenaustausch zwischen Anwendungen.

![image](https://user-images.githubusercontent.com/126198310/224698406-f452e4bb-5b17-45ea-9f4b-2c835f29b11d.png)

## Postman

Mit Postman kann man unter anderem APIs testen. APIs sind Programmierschnittstellen, mit denen man mit externen Systemen interagieren kann.
Anhand der Rick und Morty API kann man Abfragen testen. 
Für die Abfrage brauchen wir den entsprechenden Link.

Wir können links neben der URL unsere HTTP Methode auswählen und darunter die Parameter eingeben:

![image](https://user-images.githubusercontent.com/126198310/224699620-13d85df2-73dd-482f-a189-67b1217482e9.png)


## Spring

Ist ein Quelloffenes Framework für die Java Plattform seit 2002. Damit soll die Entwicklung einfacher gemacht werden. Bietet viele Bibliotheken von Modulen an und mehr.

Auf der Seite https://start.spring.io können wir neue Projekte aufsetzen. In Intellij wählen wir unter **Generators** dann **Spring Initializr** und wählen dann als Type **Maven** aus:
![image](https://user-images.githubusercontent.com/126198310/224701249-4c01aca6-a448-4e76-9029-d5626b8fa17e.png)

Als nächstes setzen wir unter Dependencies -> Web -> Spring Web einen Haken und erstellen das neue Web-Projekt.

<img width="590" alt="NewProjectSpringWeb" src="https://user-images.githubusercontent.com/34012242/224836836-65c2f381-6597-4eec-a506-08f46673c07d.png">

Spring sorgt dafür, dass das Rad nicht jedes Mal neu erfunden werden muss und hilft uns dabei das Leben zu erleichtern. Zu sehen ist, dass eine ausführbare Web-Applikation mit der Klasse DemoApplication erstellt wurde. **Annotationen** haben wir bereits bei JUnit Tests kennengelernt. Durch die Markierung **@** wie bspw. @SpringBootApplication, @GetMapping oder @PathVariable erkennt das Programm "Anmerkungen" an Klassen, Methoden oder Variablen. Spring macht "magisches" intelligenten Verhalten mit Annotationen möglich. 
 
<img width="974" alt="NewProjectDemoApplication" src="https://user-images.githubusercontent.com/34012242/224841714-626f713c-8e8b-4b1d-bb34-ef04f58de8f6.png">

Um den Rahmen dieses Protokolls nicht zu sprengen, wird nicht auf die Begriffe [REST und REST-API](https://www.redhat.com/de/topics/api/what-is-a-rest-api#was-ist-eine-rest-api) eingegangen. 

Wir erstellen eine neue Klasse **TestController** mit den Annotationen **@RestController** sowie **@RequestMapping**. Anhand dieser Klasse können wir REST Endpunkte bereitstellen. Der String ("/test") rechts neben der Annotation @RequestMapping gibt den Pfad an (http://localhost:8080/test).
Die Annotation @GetMapping stellt Get REST Endpunkte bereit und ruft eine Service-Methode auf, wie bspw. die getGreetings()-Methode unten. Auf die Get Anfrage erhalten wir in der Regel ein JSON Objekt zurück. 

```
package com.example.demo;


import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/test")
public class TestController {

    @GetMapping("/de")
    public String getGreetings() {
        return "Hello World!";
    }




}


```


Wir können dann über den Localhost:8080 und dem entsprechenden Mapping das Programm sehen:

![image](https://user-images.githubusercontent.com/126198310/224707221-15d5fd85-8466-4131-92ed-392a50a06a8c.png)
Wenn wir einen Schritt weitergehen und die Aufgabe Ordersystem zu einer Web-Applikation erweitern, hätten wir folgende REST-Controller-Klasse, die für das Mapping zuständig ist:

<img width="1002" alt="ShopController" src="https://user-images.githubusercontent.com/34012242/224849740-61cf2a24-d65d-4ad0-af37-cd07c1d30632.png">

Schicken wir ein Get-Request bei **Postman** mit folgender URL **http://localhost:8080/api/products** erhalten solch eine Antwort in JSON-Format.
<img width="1362" alt="Bildschirmfoto 2023-03-14 um 00 00 58" src="https://user-images.githubusercontent.com/34012242/224851935-faf0f866-d448-41b8-9a5d-8f5f27e08e4b.png">

Mit der Annotation @PathVariable können spezifische Get-Anfragen gestellt werden. Die Annotation wird vor einem Parameter eingesetzt.

```
@GetMapping("/products/{id}")           
    public Product getProducts(@PathVariable String id) {
        return shopService.getProduct(id);
    }
```
Schicken wir diese Get-Request ** http://localhost:8080/api/products/3 ** erhalten wir folgendes JSON Objekt zurück 

<img width="995" alt="Bildschirmfoto 2023-03-14 um 00 13 24" src="https://user-images.githubusercontent.com/34012242/224852678-459018d3-916e-4dee-99fd-be0e62525367.png">

** Request Param ** Comming soon...
