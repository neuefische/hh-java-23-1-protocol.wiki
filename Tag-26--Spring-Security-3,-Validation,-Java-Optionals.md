# Systemintegrationtests 

Durch das Hinzufügen der Annotation @WithMockUser ist das Testen mit einem eingeloggten User wieder möglich. 

![Bildschirmfoto 2023-04-13 um 09 42 30](https://user-images.githubusercontent.com/126389179/231689210-7c3b41e9-ba49-43c9-af68-571e3b158781.png)


Wird ein anonymer User getestet, sieht der Test entsprechend so aus:

![Bildschirmfoto 2023-04-13 um 09 44 41](https://user-images.githubusercontent.com/126389179/231689774-3f0edbe0-eabe-4211-b3d1-6ca4c51534a2.png)

Außerdem ist es wichtig den csrf Token mitzuschicken, sofern die Methode eine Veränderung hervorruft:

![Bildschirmfoto 2023-04-13 um 09 47 17](https://user-images.githubusercontent.com/126389179/231690725-bd4b78eb-b64b-4c0e-b500-924c719144d7.png)


Dies ist die Dependency, um @WithMockUser erfolgreich hinzuzufügen:


`<dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
        </dependency>`

# Logout einrichten

Hierbei fehlt nun nur noch der Button im Frontend:

![Bildschirmfoto 2023-04-13 um 09 54 00](https://user-images.githubusercontent.com/126389179/231692158-53410ee4-3953-4e10-a7b4-74a4ad9bb161.png)


# Validation 

<img width="426" alt="Bildschirm­foto 2023-04-13 um 23 32 39" src="https://user-images.githubusercontent.com/34012242/231887743-21c72fb8-9213-4dcf-912c-f2b80ec5e80e.png">

Damit keine leeren Felder, Tippfehler, falsche Eingaben oder sogar vorsätzlicher Blödsinn in Datenbanken gespeichert werden, können Benutzereingaben vom front- und/oder backend aus validiert werden. Auch können Benutzer zur Eingabe von erforderlichen Informationen gezwungen werden. 

Es wird empfohlen Benutzereingaben so wohl auf dem frontend zu validieren, als auch auf dem backend. Wenn Eingaben nur auf dem frontend validiert werden, könnte man trotzdem unrichtige Daten beispielsweise über Postman als backend schicken. 

## Frontend-Validierung
Heute wurden zwei Möglichkeiten zur frontend-Validierung vorgestellt:
1.  if Anweisung überprüft vor dem speichern und gibt eine Fehlermeldung, falls Eingabefeld leer ist oder nur ein Leerzeichen enthält.

<img width="622" alt="image" src="https://user-images.githubusercontent.com/34012242/231887871-bd7a27a8-bac4-4fa6-837f-6b0e8a6d393e.png">

2. required-Zusatz im Eingabefeld

<img width="876" alt="image" src="https://user-images.githubusercontent.com/34012242/231887952-77509f4e-c0e0-4bdd-aae3-62dcb66fa583.png">


Selbstverständlich gibt es noch unzählige weitere Arten von frontend-Validierung. Hier einige von vielen Links: 
https://mui.com/material-ui/react-text-field/
https://mui.com/joy-ui/react-input/#validation
https://react-hook-form.com






## Backend-Validierung
Spring bietet eine Bibliothek für backend-Validierung. Dafür muss folgende Dependency in die pom.xml Datei eingefügt werden
 
`<dependency>  `
	`<groupId>org.springframework.boot</groupId> `
    `<artifactId>spring-boot-starter-validation</artifactId> `
`</dependency>`

Spring bietet Annotationen für Eigenschaften im Datenmodell

<img width="262" alt="image" src="https://user-images.githubusercontent.com/34012242/231888093-774543ea-374a-4f53-a02f-02b165c81a87.png">


Neben vordefinierten Prüfungen wie @NotBlank und @Size gibt es noch viele weitere:

<img width="1018" alt="image" src="https://user-images.githubusercontent.com/34012242/231888133-5b2b480e-b411-4361-b9bc-dab7156e88a5.png">

<img width="965" alt="image" src="https://user-images.githubusercontent.com/34012242/231888168-6e63d883-cfdf-4d26-905b-d916b456f45d.png">


Link: https://jakarta.ee/specifications/bean-validation/3.0/apidocs/jakarta/validation/constraints/package-summary.html


Zusätzlich müssen REST-Endpunkte in der Controller Klasse mit der Annotation @Valid beschriftet werden, damit überprüft wird. Falls die Benutzereingabe nicht den Anforderungen entspricht, wird ein Fehlercode 400 „Bad Request“ gesendet, ansonsten Status 200 „OK“.

<img width="662" alt="Bildschirm­foto 2023-04-13 um 23 38 04" src="https://user-images.githubusercontent.com/34012242/231888636-e070e498-d88b-4e43-8761-e986fe5cf6cd.png">



Es können noch weitere eigene Prüfungen definiert werden.
Links zum Weiterlesen:
https://www.baeldung.com/spring-boot-bean-validation

https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/validation.html

https://beanvalidation.org/1.0/spec/

# Java Optionals
-in Bearbeitung-