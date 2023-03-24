# React Buttons mit useState()

Alles, was im Frontend dynamisch sein soll, muss mit einem `useState()` programmiert werden. Dabei werden IMMER eine Variabel und ein Setter in eckigen Klammern mit angegeben!

> const [Variabel, Setter] = useState(Initialwert)


## 1. Button definieren

`<button onClick={() => {console.log.("click")}}>Knopf<button/>`

Das "click" ist sichtbar im Browser, "Untersuchen"-Ansicht

## 2. Timer einbauen mit useState()

Die let Variabel funktioniert an dieser Stelle nicht!
Man braucht die `useState()` Funktion. Dieser muss ein Initialwert mitgegeben werden, bei uns: 0.

`const[times, setTimes] = useState(0)`

## 3. Funktionen schreiben, um bei jedem Click hochzuzählen bzw. runterzuzählen
`
    function onButtonClickIncrease() {
        setTimes(times +1)
        console.log("Click", times)
    }
`

`function onButtonClickDecrease() {
        setTimes(times - 1)
        console.log("Unclick", times)
    }
`

## 4. Return Werte

    return (
        <div className="App">
            <p>Hallo</p> // Begrüßung wird angezeigt
            <p>{times}</p> // Count wird angezeigt
            <button onClick={onButtonClickIncrease}>Increase</button>
            <button onClick={onButtonClickDecrease}>Decrease</button>
        </div>
    )

React versucht immer nur die Komponente, die sich verändert hat bzw. neu erzeugt wurde zu rendern.

## 5. Ansicht im Browser (ohne Styling)

![image](https://user-images.githubusercontent.com/125737210/227303253-47e65f3f-babb-482b-8469-3891753c2711.png)



# React Input mit useState()

`<input/>` erstellt ein Eingabefeld ohne Funktion und ohne Zugriff auf den getippten Inhalt.

## 1. Input Feld mit useState() verbinden

`const[text, setText] = useState("")` speichert die getippten Inhalte ab.

`<input value={text}/>` verbindet useState() und das Eingabefeld. der Value `text` ist ein String.

`onChange={onTextChange}` ruft bei einer Eingabe (`onChange` , weil sich der Wert im Eingabefeld nun ändert) die Funktion `onTextChange` auf.

Der gesamte Return sieht aus wie folgt:

    return (
        <div className="App">
            <p>{times}</p>
            <input value={text} onChange={onTextChange}/>
        </div>
    )
 
 Um Zugriff auf den Setter `setText` zu erhalten, braucht man eine Funktion mit einem Event.


## 2. Event einfügen mit einem HTML Input Check

Der Parameter, der mit an die Funktion geliefert wird, ist ein `event`. Um den richtigen Eventtyp herauszufinden, kann man zunächst den Typ string (oder irgendeinen anderen "falschen" Typ eingeben). Die Fehlermeldung gibt Hinweis auf den korrekten Typ, in diesem Fall `<HTMLInputElement>`.
 
`function onTextChange(event: ChangeEvent<HTMLInputElement>){ }`

## 3. Werte speichern über den Setter

Website --> untersuchen --> das Dropdown Menü `target` meint das Input Feld auf der Website. Der Parameter `value=""` muss hier beachtet werden. Wenn dieser keinen Inhalt hat, muss der Wert noch über einen Setter in die Funktion gespeichert werden.

`setText(event.target.value)` 

Die gesamte Funktion sieht aus wie folgt:

    function onTextChange(event: ChangeEvent<HTMLInputElement>){
        setText(event.target.value)
    }

# React Callback Funktionen

Um Informationen von der App in Komponenten zu übergeben, verwendet man `props`.
Um Informationen von den Komponenten in die App zu übergeben, verwendet man **Callback Funktionen**.
Es handelt sich dabei um ganz normale Funktionen, die von der App in die Komponente übergeben werden und dort im type mit definiert werden.

1. Input Bar auslager in Komponente ActionBar
2. onTextChange Funktion an ActionBar übergeben
3. onTextChange Rückgabewert im Typ ActionBarProps definieren
4. Informationen werden von der ActionBar an die App/ in die onTextChange Funktion zurückgegeben.

<img width="664" alt="Bildschirm­foto 2023-03-23 um 11 49 27" src="https://user-images.githubusercontent.com/125737210/227459718-5725ff3b-55ea-4652-9345-3a4b8c4590d3.png">


## Filterfunktion mit einfügen

Es gibt 2 Möglichkeiten:
<img width="1182" alt="Bildschirm­foto 2023-03-23 um 14 20 36" src="https://user-images.githubusercontent.com/125737210/227460052-460f9844-179d-4525-87a0-61c0107a7b22.png">

ODER

<img width="498" alt="Bildschirm­foto 2023-03-23 um 14 22 36" src="https://user-images.githubusercontent.com/125737210/227460120-f6d0ee5a-abe3-440f-af70-08dfbfa14281.png">

### Berücksichtigung Groß-/Kleinschreibung

Um jegliche Eingabe im Input-Feld interpretieren zu können, wird die `filteredCharacters` Konstante angelegt, welche alle Namen und den eingegebenen Text im Input-Feld als Kleinschreibung interpretiert.




