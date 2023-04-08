
# Continous Deployment: 
Wir wollen, dass unsere App automatisch deployed wird (bei uns auf fly.io), nachdem wir unsere Software weiterentwickelt und 
###  auf den Mainbranch gemerged haben.
Voraussetzung: Dockerfile ist im Hauptverzeichnis und App muss gelauncht sein.

Dann:
1.  Erstelle im Ordner .github/workflows die Datei deploy.yml

<img width="313" alt="Bildschirmfoto 2023-04-04 um 22 35 01" src="https://user-images.githubusercontent.com/126075845/229914363-0827d76a-dba3-4cca-9a77-82415789da16.png">

2.  Füge folgenden Code in die deploy.yml ein und passe ihn entsprechend an: 

```
name: Deploy to fly.io           #wähle einen Namen

on:
  push:
    branches:
      - main

jobs:
  build-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - name: Build Frontend
        run: |
          cd frontend
          npm install
          npm run build
      - uses: actions/upload-artifact@v2
        with:                                         
          name: frontend-build
          path: frontend/build/
  build-backend:
    runs-on: ubuntu-latest
    needs: build-frontend
    steps:
      - uses: actions/checkout@v2
      - name: Set up JDK
        uses: actions/setup-java@v2
        with:
          java-version: '19'                          #wähle entsprechende Javaversion
          distribution: 'adopt'
      - uses: actions/download-artifact@v2
        with:                                         
          name: frontend-build
          path: backend/src/main/resources/static
      - name: Build with maven
        run: mvn -B package --file backend/pom.xml
      - uses: actions/upload-artifact@v2
        with:
          name: app.jar
          path: backend/target/app.jar
  deploy-fly:
    runs-on: ubuntu-latest
    needs: build-backend
    environment:                                      
      name: production-fly.io
      url: https://driver-app.fly.dev                #hier die url angeben, unter der die app deployed wird, damit sie in github verlinkt wird
    env:                                             
      FLY_API_TOKEN: ${{ secrets.FLY_API_KEY }}      # FLY_API_KEY Müssen wir im Github Repository angeben bei new repository secret(s.u.)
    steps:
      - uses: actions/checkout@v2
      - uses: actions/download-artifact@v2
        with:
          name: app.jar
          path: backend/target
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy                                 # Deployed die Anwendung. Das ganze funktioniert aber wie gesagt nur, 
                                                           # wenn die App vorher gelauncht wurde.

```

3.  Token auf fly.io erstellen, um github zu authorisieren: auf fly.io auf Account und dann Access Tokens

<img width="751" alt="Bildschirmfoto 2023-04-04 um 23 57 06" src="https://user-images.githubusercontent.com/126075845/229932112-b60d3534-7611-48e7-b9c9-425bab5ba736.png">
------------------------------------------------------------------

dann Token createn und kopieren

<img width="379" alt="Bildschirmfoto 2023-04-05 um 00 03 13" src="https://user-images.githubusercontent.com/126075845/229932912-a01bbbae-6ed8-47b3-8a87-61630ca0b745.png">
------------------------------------------------------------------

dann in github auf das Projekt gehen und auf Settings:

<img width="942" alt="Bildschirmfoto 2023-04-05 um 00 07 57" src="https://user-images.githubusercontent.com/126075845/229933635-6626024c-c9a2-4812-bc7c-82396294c26f.png">
-------------------------------------------------------------------
und da auf Secrets and Variables --> Actions

<img width="376" alt="Bildschirmfoto 2023-04-05 um 00 11 47" src="https://user-images.githubusercontent.com/126075845/229934259-b881c91f-e65f-407d-adca-47e5d5b7758d.png">
------------------------------------------------------------------- 

dann auf new repository secret

und dann WICHTIG!! beim Name FLY_API_KEY angeben und bei Secret den kopierten Token einfügen.


<img width="869" alt="Bildschirmfoto 2023-04-05 um 00 15 31" src="https://user-images.githubusercontent.com/126075845/229934765-a259cdbd-b9c7-4c25-b966-9267e9fe8e86.png">
------------------------------------------------------------------- 

beim anschließenden commit in intelliJ auch die automatisch erstellte Datei fly.toml committen, fertig.

ESLint ist beim deployen strenger als sonst, dadurch können Warnungen, z.B. bei useEffects angezeigt werden, die wir ignorieren wollen. Das geht mit folgendem Kommentar in intelliJ: 
```
//eslint-disable-next-line
```


<img width="517" alt="Bildschirmfoto 2023-04-05 um 00 29 29" src="https://user-images.githubusercontent.com/126075845/229936672-492f394e-0d30-496e-851f-679ac1eca54a.png">

------------------------------------------------------------------- 

# MongoDB
[Folien MongoDB](https://neuefische.github.io/hh-java-23-1-slides/6-Deployment/3-MongoDB/#6)

In der Docker App oben in der Suchleiste mongo eingeben und docker official image auswählen, zunächst pull und dann run 

<img width="1382" alt="Bildschirmfoto 2023-04-05 um 00 50 02" src="https://user-images.githubusercontent.com/126075845/229939658-b5dc3354-4740-4431-a5f4-bd70b4508edc.png">

------------------------------------------------------------------- 
dann öffnet sich ein Fenster, da die Optional Settings auswählen und wie auf dem Bild ausfüllen (27017 ist der Standardport). 


![Bildschirmfoto 2023-04-04 um 11 36 40](https://user-images.githubusercontent.com/126075845/229940278-f894e4d6-3362-4f1f-85d6-15a382dd1b0f.png)

------------------------------------------------------------------- 
Nächster Schritt: MongoDB Compass runterladen und installieren(Version für Apple-M1-Chip) und öffnen. Klick auf Connect.

<img width="1068" alt="Bildschirmfoto 2023-04-05 um 01 05 28" src="https://user-images.githubusercontent.com/126075845/229941702-0e5a9742-c84c-41c3-bf0b-e66bba3dadef.png">
------------------------------------------------------------------- 

Klick auf Create Database bzw. das Plus neben Databases und dann vergib Namen für Database und Collection:

<img width="604" alt="Bildschirmfoto 2023-04-05 um 01 24 51" src="https://user-images.githubusercontent.com/126075845/229943986-e503f7a3-10b8-4b14-be20-42866d7599b3.png">

------------------------------------------------------------------- 
 
Klick auf ADD DATA, dann insert Document, um der Collection etwas hinzuzufügen

<img width="762" alt="Bildschirmfoto 2023-04-05 um 01 29 32" src="https://user-images.githubusercontent.com/126075845/229944494-830648de-dfe3-4b68-869a-461d963403ec.png">



------------------------------------------------------------------- 

# Spring Data
* Wir erstellen ein Springboot Projekt erstellen mit einer Controller-, Service- und Repository-Klasse.
 
<img width="795" alt="Bildschirm­foto 2023-04-05 um 13 42 28" src="https://user-images.githubusercontent.com/126148715/230071285-53ebea06-c259-4ead-8145-f272463faa0e.png">

* Wir benötigen die Dependencies SpringWeb und zusätzlich noch die Spring Data MongoDB:

<img width="795" alt="Bildschirm­foto 2023-04-05 um 13 46 51" src="https://user-images.githubusercontent.com/126148715/230071335-3ce658f8-b5b4-45d5-9f9e-e87a295d9c55.png">

* Wenn wir an einem Projekt arbeiten das wir zu einem früheren Zeitpunkt gestartet haben benötigen wir folgende MongoDB-Dependency in unserer pom.xml:
`<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>`
* In der Datenklasse müssen wir die ID für Springboot als @Id deklarieren damit die "String Id;" auch als diese erkannt wird:

<img width="299" alt="Bildschirm­foto 2023-04-06 um 09 27 08" src="https://user-images.githubusercontent.com/126148715/230305508-1b21db47-3f12-4181-ad42-fd7ee2ce9cf6.png">

* Zusätzlich müssen wir die Klasse noch mit der @Data Annotation versehen damit dort der Constructor und die Getter/Setter-Methoden erstellt werden.

*Die Controller-Klasse erstellen wir regulär so wie wir es bis jetzt gemacht haben.

<img width="400" alt="Bildschirm­foto 2023-04-06 um 09 56 20" src="https://user-images.githubusercontent.com/126148715/230329018-002a03f4-c615-4e68-927c-cefea95252f4.png">


* Als nächstes erstellen wir die Service-Klasse und erstellen ein private final von dem TodoRepo-Interface.

<img width="334" alt="Bildschirm­foto 2023-04-06 um 09 59 22" src="https://user-images.githubusercontent.com/126148715/230312487-89a580b8-8c9c-4e09-86b2-fb4e50f8b3f3.png">


* Nun das Repository als Interface erstellen:

<img width="427" alt="Bildschirm­foto 2023-04-06 um 10 06 06" src="https://user-images.githubusercontent.com/126148715/230314209-fd9cedbc-20da-458f-8cb4-598dd540fe77.png">

* haben wir das Repo erstellt können wir die Methode in der Service-Klasse abändern, wir benötigen nicht mehr die getAll-Methode und reichen diese ans Repo weiter, da das Repo nun ein Interface ist, gibt es hier vorbestimmte Methoden die wir abfragen können.
Um uns nun unsere Produkte anzeigen zu lassen nutzen wir nun die todoRepo.findAll Methode.

* Als nächstes erstellt wir ein Post-Mapping in unserer Controller-Klasse mit einem @RequestBody, rufen diese wieder in der Serviceklasse auf und benutzen dann dort die repo.save Methode um ein Todo an unsere Datenbank weiterzugeben.

<img width="359" alt="Bildschirm­foto 2023-04-08 um 11 44 40" src="https://user-images.githubusercontent.com/126148715/230714748-48551a73-38dc-4886-bfb0-b6eb7c80c686.png">

* zum testen können wir im Postman nun per Post Todos hinzufügen und uns diese mit dem Get abrufen.

<img width="740" alt="Bildschirm­foto 2023-04-08 um 11 48 17" src="https://user-images.githubusercontent.com/126148715/230714903-6733cc12-63a6-46aa-b624-6f782e4a208f.png">

* schauen wir jetzt in unserem Kompass nach sehen wir dass dort eine Test-Datenbank steht in der wir unser soeben erstelltes Todo finden.
(der Name der DB bezieht sich dann auf die Daten-Klasse die erstellt wurde)

<img width="740" alt="Bildschirm­foto 2023-04-08 um 11 48 35" src="https://user-images.githubusercontent.com/126148715/230714934-8acfa5f6-1f96-41be-a458-58293f4bf6a5.png">

 * um der Datenbank einen bestimmten Titel mitzugeben, müssen wir in die application.properties und dort
`spring.data.mongodb.database="ausgewählterNameDerDb"`

<img width="759" alt="Bildschirm­foto 2023-04-08 um 11 53 16" src="https://user-images.githubusercontent.com/126148715/230715074-a1b5bdb6-2e62-4846-a75b-03e83796d2a8.png">

* Auch wenn unsere DB vorgefertigte Methoden mit der sie arbeitet können wir zusätzlich Methoden erstellen die im Hintergrund ausgeführt werden.  
Wir können beispielsweise eine Methode erstellen die uns einer Liste aller Produkte desselben Namens mitgibt.
Und eine in der wir alle mit einem bestimmten Name ausschließen möchten.

<img width="601" alt="Bildschirm­foto 2023-04-08 um 12 02 38" src="https://user-images.githubusercontent.com/126148715/230715448-aced48d1-fcfa-42ae-90eb-6e68dc41a98f.png">