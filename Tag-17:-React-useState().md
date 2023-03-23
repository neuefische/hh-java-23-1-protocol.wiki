# React Buttons mit useState()

## Button definieren

`<button onClick={() => {console.log.("click")}}>Knopf<button/>`

Das "click" ist sichtbar im Browser, "Untersuchen"-Ansicht

## Timer einbauen mit useState()

Die let Variabel funktioniert an dieser Stelle nicht!
Man braucht die `useState()` Funktion. Dieser muss ein Initialwert mitgegeben werden, bei uns: 0.

`const[times, setTimes] = useState(0)`

## Funktionen schreiben, um bei jedem Click hochzuzählen bzw. runterzuzählen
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

## Return Werte

    return (
        <div className="App">
            <p>Hallo</p> // Begrüßung wird angezeigt
            <p>{times}</p> // Count wird angezeigt
            <ActionBar text={text} onTextChange={onTextChange}/>
            <button onClick={onButtonClickIncrease}>Increase</button>
            <button onClick={onButtonClickDecrease}>Decrease</button>
        </div>
    )

React versucht immer nur die Komponente, die sich verändert hat bzw. neu erzeugt wurde zu rendern.



`return (`
> `<div>`
> > `<Hallo/>`
> > `<p>{times}</p>`
> > `<button onClick={onButtonClick}>Knopf<button/>`
> `</div>`
`)`

Alles was dynamisch sein soll, muss mit einem useState() programmiert werden. Dabei wird IMMER eine Variabel und ein Setter in eckigen Klammern mit angegeben!

> const [Variabel, Setter] = useState(Initialwert)

# React Input mit useState()



```<input/>```
```const[test, setText] = useState("")```
```<input value={text}/>```

2. Event einfügen mit einem HTML Input Check

```function onTextChange(event: ChangeEvent<HTMLInputElement>){

}
```<input value={text} onChange={onTextChange}/>```

Das Dropdown Menü der Entwickleransicht target ist das Input Feld auf der Website. 
Der Parameter value="" muss hier beachtet werden. Wenn dieser keinen Inhalt hat

3. Werte speichern über den Setter

setText(event.target.value)

# React Callback Funktionen


