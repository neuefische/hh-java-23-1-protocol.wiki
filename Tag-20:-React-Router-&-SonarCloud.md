# React-Router
[Link zu Folien](https://neuefische.github.io/hh-java-23-1-slides/5-React/2-React-router/)

Bisher war die ganze Webseite auf 1 Seite. Mit [React-Router](www.reactrouter.com) und im Frontend dem Befehl `npm install react-router-dom` im Terminal laden wir das Tool herunter und können nun beliebig viele Pfade und Unterseiten erstellen.

Die Syntax sieht vereinfacht so aus:

```
<BrowserRouter>
  <Routes>
     <Route path='/Komponente'/>

     <Route path='/Komponente/Komponente'/>

     <Route path='/Komponente/Komponente'
     element={<Funktion funktion={objekt} funktion={objekt}/>}/>

     <Route path='/Komponente/:variabel' element={<Funktion/>}/>
  </Routes>     
</BrowserRouter>
```

* `<BrowserRouter>` gibt es nur 1x im Projekt, ist für die ganze Navigierung zuständig. Dadurch wird das clientseitige Routing für unsere Web-App aktiviert. Die 'App.tsx' (main) ist unser Einstiegspunkt. 
* `<Routes>` ist eine Gruppierung von Routen
* `<Route>` Unterseite unserer Seite
* `path` die URL unserer Seite
* `element` was auf der Seite dargestellt werden soll
* `:variabel` gibt dynamische Pfade an

Beispiel:

![Bildschirm­foto 2023-03-30 um 08 26 02](https://user-images.githubusercontent.com/43986420/228748224-1e292ac9-a5bf-4d62-82c3-fc9f1ecc10ac.png)

## Navigation der Seiten
In den Seiten navigieren wir hin und her mit Links und der Navigate Funktion und dem Hook useNavigate(). Wir brauchen onClick für die Links, damit wir beim Draufklicken auf die gewünschten Seiten geleitet werden.

`const navigate = useNavigate()`

![Bildschirm­foto 2023-03-30 um 08 54 09](https://user-images.githubusercontent.com/43986420/228753758-e1b99dd1-09ef-4312-88fe-d3bba0946817.png)


`<Route path='/todos/:id element={<TodoDetail />}/>`
Durch die Pfadvariable landen wir mit unserer Id auf die Seite.

Um auf die Id zugreifen zu können, brauchen wir den React-Hook useParams(), die wird genutzt, um Variablen aus der URL zu lesen. Dann nutzen wir den Axios-Netzwerkrequest, um die Id auszulesen und erstellen dabei gleich eine schicke Fehlermeldung mit Toast.

![Bildschirm­foto 2023-03-30 um 08 40 26](https://user-images.githubusercontent.com/43986420/228750899-a68d324b-ab4e-44b8-84b7-8de727f63292.png)

Unsere "Einkaufsliste":
* BrowserRouter, Routes, Route, path
* useNavigate()
* Links mit onClick
* Buttons
* weitere React-Hooks wie useParams()
* Axios
* Spreading
* evtl. Toast von react-toastify



***
# Code Analyse mit Sonar Cloud
**SonarCloud** ist ein Dienst, um die Code-Qualität permanent während der kollaborativen Entwicklung analysieren zu lassen.

## Step-by-Step Anleitung zum Konfigurieren von [SonarCloud](https://www.sonarsource.com/products/sonarcloud/) bei bestehendem GitHub Repo mit Front- und Backend:

### Step 0. benötigte Ordnerstruktur im Projekt:
> Project Folder <br>
> > Backend Folder <br>
> > Frontend Folder <br>
> > **.github Folder (manuell erstellen!)**
> > > **.workflows Folder** (manuell erstellen; ggf. durch GitHub Actions mit Maven-Setup schon vorhanden)

> > > > **sonar-backend.yml (leer erstellen!)** <br> 
> > > > **sonar-frontend.yml (leer erstellen!)**

> > **sonar-project.properties (leer erstellen!)**

### Step 1. [Neues Projekt](https://sonarcloud.io/projects/create) als Monorepo aufsetzen
.
.
.Screenshots folgen.
.
.


[Video-Anleitung aus dem Bootcamp](https://www.youtube.com/watch?v=gXXks10PI6E&list=PL8T0asp7R_W96hUokpspIPpExaSv39ny6&index=57)






