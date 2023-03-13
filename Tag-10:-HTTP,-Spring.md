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




Anhand **@RequestMapping**  können wir dann einen Path eingeben. Wir können dann unter **Localhost:8080** unseren Code sehen. Wir müssen hier lediglich die URL ergänzen mit dem Teil, welches wir in **@GetMapping** definiert haben:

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





