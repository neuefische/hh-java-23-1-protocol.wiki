**# React Buttons**
1. **Button definieren**

> `<button onClick={() => {console.log.("click")}}>Knopf<button/>`

Das "click" ist sichtbar im Browser, Entwickleransicht


`function onButtonClick(){console.log("Click")}
return (
<button onClick={onButtonClick}>Knopf<button/>
)
`


2. Timer mit einbauen


`let times = 0`
`function onButtonClick(){
times = times +1
console.log("Click", times)
}`
`return (
<Hallo/>
<p>{times}</p>
<button onClick={onButtonClick}>Knopf<button/>
)`

ABER: let Variabel funktioniert an dieser Stelle nicht!
Man braucht `useState()` Funktion. Dieser muss ein Initialwert mitgegeben werden, bei uns: 0.

React versucht nur die Komponente, die sich verändert hat bzw. neu erzeugt wurde zu rendern.

`const[times, setTimes] = useState(0)`

```function onButtonClick(){`
> `setTimes(times + 1)`
> `console.log("Click", times)`
`}```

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


