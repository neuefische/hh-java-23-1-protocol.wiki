# React-Router
[Link zu Folien](https://neuefische.github.io/hh-java-23-1-slides/5-React/2-React-router/)

Bisher war die ganze Webseite auf 1 Seite. Mit [React-Router](www.reactrouter.com) und dem Befehl `npm install react-router-dom` im Terminal laden wir das Tool herunter und können nun beliebig viele Pfade und Unterseiten erstellen.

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

`<BrowserRouter>` gibt es nur 1x im Projekt, ist für die ganze Navigierung zuständig. Dadurch wird das clientseitige Routing für unsere Web-App aktiviert. Die 'App.tsx' (main) ist unser Einstiegspunkt. 

`<Routes>` ist eine Gruppierung von Routen
`<Route>` Unterseite unserer Seite
`path` die URL unserer Seite
`element` was auf der Seite dargestellt werden soll
`:variabel` gibt dynamische Pfade an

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








