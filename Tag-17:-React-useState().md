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

`const[text, setText] = useState("")` speichert die getippten Inhalte ab.

`<input value={text}/>` verbindet useState() und das Eingabefeld

`onChange={onTextChange}` ruft bei Eingabe (onChange) die Funktion onTextChange auf
 

2. Event einfügen mit einem HTML Input Check

```function onTextChange(event: ChangeEvent<HTMLInputElement>){

}
```<input value={text} onChange={onTextChange}/>```

Das Dropdown Menü der Entwickleransicht target ist das Input Feld auf der Website. 
Der Parameter value="" muss hier beachtet werden. Wenn dieser keinen Inhalt hat

3. Werte speichern über den Setter

setText(event.target.value)

# React Callback Funktionen


