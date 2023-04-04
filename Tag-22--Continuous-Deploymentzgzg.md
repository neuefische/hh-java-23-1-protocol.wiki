
# Continous Deployment: 
Wir wollen, dass unsere App automatisch deployed wird (bei uns auf fly.io), nachdem wir unsere Software weiterentwickelt und 
### auf den Mainbranch gemerged haben.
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
      FLY_API_TOKEN: ${{ secrets.FLY_API_KEY }}      #Müssen wir im Github Repository angeben unter secreeeeeee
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









