# JavaScript

## Was ist JavaScript
JavaScript ist eine Skriptsprache. <br> JavaScript hat nichts mit Java zu tun Java und JavaScript sind so ähnlich wie car und carpet. (Außer man fragt Alladin (bei Fragen hier an Steffen wenden)) <br>
Java: Klassen, Methoden; JS: Werte (u.a. Funktionen)<br>
Java: Compiler (und Typsicherheit); JS: dynamisch<br>
<br>
Was mit JS im Vergleich zu HTML und CSS möglich ist, sieht man hier.<br>
 [HTML vs CSS vs JS](https://html-css-js.com/).  Etwas nach unten scrollen, bis folgendes angezeigt wird:<br>
![Bildschirm­foto 2023-03-22 um 08 12 15](https://user-images.githubusercontent.com/126405148/226828137-b51d4375-7291-4796-8f3d-34f6d66ede68.png)

<br>
<br>
JavaScript ermöglicht es Entwicklern, dynamische und interaktive Webinhalte zu erstellen, indem es auf die Inhalte der Webseite zugreift<br> und diese verändert, ohne dass die Seite neu geladen werden muss.<br>
Es wird hauptsächlich in der Front-End-Entwicklung verwendet, um HTML- und CSS-Elemente zu verändern.<br>


***


JavaScript ist schwach typisiert, da es z. B. keine Typangaben in Variablen benötigt.<br>
Hier ein Code-Beispiel.<br>

`const valueA = "Hello World"`<br>
`const valueB = 42 `<br>
`const valueC = true`<br>
<br>
Weder Integer, Number, String noch Boolean müssen angegeben werden.
Daher sind "lustige" Dinge wie, <br>

```
function add(a, b) {
    return a + b
}
console.log(add("3", 8))
```
Das Ergebnis ist in diesem Fall nicht 11, null oder etwas in der Art, sondern 38, da "3" ein string ist und 8 eine number ist.


<img width="567" alt="Bildschirm­foto 2023-03-21 um 20 02 35" src="https://user-images.githubusercontent.com/126405148/226714298-295994ff-e5aa-4d4c-9766-17186e71f421.png">
<br>

### Die Einbindung des Script erfolgt im head des HTML Dokuments <br>
```
<script src="js/script.js"></script>
```

(wie bei CSS kann JS theoretisch auch direkt eingebunden werden) <br>
<br>
## Basic Comands in JS<br>
<br>
* <s>var</s>, let, const >>> var sollte nicht mehr verwendet werden und durch let und const ersetzt werden.<br>
let ist veränderbar (kann überschrieben werden) const ist eine Konstante und kann daher nicht verändert werden.<br>
* functions >>> um Funktionen zu schreiben.<br>
* console >>> um z.B. ein print.out auf der Konsole zu machen.<br>
<br>
Da JavaScript nicht typsicher ist und auch einige andere Probleme mit sich bringt,<br>
gibt es seit Oktober 2012 TypeScript, kurz TS.<br>
TypeScript kann alles, was JavaScript auch kann, und noch mehr.
wie ein "Upgrade" für JavaScript.<br>
<br>