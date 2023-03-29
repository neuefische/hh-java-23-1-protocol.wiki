# Form Komponenten in React
React bietet integrierte Browserkomponenten zum Erfassen und Kontrollieren von Benutzereingaben. Mit
Form-Komponenten können mehrere <input>, <select> oder <textarea> Benutzereingaben  zu einem Formular
Zusammengefasst werden. Anstatt jede Benutzereingabe einzeln zu behandeln, können alle Eingaben über einem Objekt behandelt werden.

Praktische Anwendung wäre Beispielsweise ein Anmeldeformular, bei dem der Benutzer Textfelder ausfüllen, Häkchen in Checkboxen (boolean) setzen oder Optionen auswählen kann. Abschließend wird auf einen „Registrierung Abschließen“-Button geklickt und die Informationen werden weitergeleitet. Möglicherweise mit einen Post-Request über http und im Backend wird ein neues Mitglied registriert. 

Bis jetzt haben wir in der ToDo-Aufgabe nur ein Input verwendet
<img width="1108" alt="Bildschirm­foto 2023-03-29 um 01 43 56" src="https://user-images.githubusercontent.com/34012242/228401232-3a6e6168-2799-4e6c-b418-670d5f1537a0.png">

Was ist wenn wir mit mehreren Benutzereingaben arbeiten wollen?

Beispielsweise müssen wir in der BookLibrary-Aufgabe ISBN, Titel, Autor und Cover auf dem  Frontend eingeben. 
<img width="757" alt="Bildschirm­foto 2023-03-29 um 02 17 59" src="https://user-images.githubusercontent.com/34012242/228401427-d8a05fbe-b866-4d1c-9449-925069521055.png">

<img width="763" alt="Bildschirm­foto 2023-03-29 um 02 15 19" src="https://user-images.githubusercontent.com/34012242/228401466-4e5dbf69-11d3-45f1-9236-5355a181522c.png">

Links zum Weiterlesen
https://de.reactjs.org/docs/forms.html
https://legacy.reactjs.org/docs/forms.html
https://www.w3schools.com/react/react_forms.asp

## [input](https://react.dev/reference/react-dom/components/input) 

Bisher haben wir mit den Input-Typen Button und Text gearbeitet. Es gibt noch viele weitere Typen:
 
<img width="459" alt="Bildschirm­foto 2023-03-28 um 23 25 26" src="https://user-images.githubusercontent.com/34012242/228401580-eccdf3ee-c830-4b0c-92fc-15230d8efc71.png">
https://www.w3schools.com/html/html_form_input_types.asp

<img width="1559" alt="Bildschirm­foto 2023-03-29 um 02 32 21" src="https://user-images.githubusercontent.com/34012242/228401634-ab28a2de-fff1-4671-b4c8-44faf49e6324.png">
https://codesandbox.io/s/nn1qhl?file=/App.js&utm_medium=sandpack

## [select](https://react.dev/reference/react-dom/components/select) 
<img width="1559" alt="Bildschirm­foto 2023-03-29 um 02 32 21" src="https://user-images.githubusercontent.com/34012242/228401684-23fd6689-f262-4796-a5f0-ada29bc21a48.png">
https://codesandbox.io/s/0v01n8?file=/App.js&utm_medium=sandpack

## [textarea](https://react.dev/reference/react-dom/components/textarea)
<img width="1459" alt="Bildschirm­foto 2023-03-29 um 02 38 05" src="https://user-images.githubusercontent.com/34012242/228401760-01e51457-0350-40e3-99ce-f4b8dc15fe65.png">
https://codesandbox.io/s/51echh?file=/App.js&utm_medium=sandpack


# MUI
Bietet eine umfassende Palette von UI-Tools, mit denen neue Funktionen schneller bereitgestellt werden können. Komponenten der Kategorie Inputs, Data Display, Feedback, Layout oder Navigation stehen zur Auswahl.

Wollen wir die CSS für unser Frontend nicht selber machen sondern verlagern, können wir MUI Komponenten importieren.

Im Frontend-Ordner geben wir im Terminal folgenden Befehl ein:

npm install @mui/material @emotion/react @emotion/styled
<img width="714" alt="Bildschirm­foto 2023-03-29 um 03 07 10" src="https://user-images.githubusercontent.com/34012242/228401852-430c7bc3-893e-4883-8291-9cbeb10887f8.png">

Danach können wir mit dem stylen beginnen. 
<img width="752" alt="Bildschirm­foto 2023-03-29 um 03 08 06" src="https://user-images.githubusercontent.com/34012242/228401884-04471327-6532-4b04-a975-b3257900bca6.png">
https://mui.com/material-ui/react-button/

<img width="773" alt="Bildschirm­foto 2023-03-29 um 03 09 14" src="https://user-images.githubusercontent.com/34012242/228401926-522346de-4f57-4080-abc4-0808cfa22ca4.png">
https://mui.com/material-ui/react-text-field/







### [MUI](https://mui.com/material-ui/getting-started/overview/)
# Die Report Funktion bei MUI solltet lieber nicht benutzt werden 
* [Snackbar](https://mui.com/material-ui/react-snackbar/)

<h1>React-Toastify</h1>

Wenn Backend aus, wie kann die Fehlermeldung angezeigt werden? 
* [MUI im Feedback Snackbar](https://mui.com/material-ui/react-snackbar)
* [React-Toastify: ](https://www.npmjs.com/package/react-toastify)https://www.npmjs.com/package/react-toastify
* npm i react-toastify 
import React from 'react';

  import { ToastContainer, toast } from 'react-toastify';

  import 'react-toastify/dist/ReactToastify.css';
  
  function App(){
    const notify = () => toast("Wow so easy!");

    return (
      <div>
        <button onClick={notify}>Notify!</button>
        <ToastContainer />
      </div>
    );
  }

* In Axios:
.catch((error) => {
   toast.error("Unknown Error, try again later! " + error.response.statusText, {autoClose: 10000})
})

* [GitHub Docs:](https://fkhadra.github.io/react-toastify/introduction/)
Position, Type, Theme, Options