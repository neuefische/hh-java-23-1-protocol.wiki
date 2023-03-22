Die wichtigsten Unterschiede zwischen Java und JavaScript:

1. Java ist eine OOP-Programmiersprache, während JavaScript eine OOP-Skriptingsprache ist.

2.Java erstellt Anwendungen, die auf einem virtuellen Rechner oder Browser ausgeführt werden, während JavaScript-Code nur auf einem Browser ausgeführt wird.

3. Java-Code muss kompiliert werden, während JavaScript-Code im Text integriert ist.
______________________________________________________________________________________________________________________________________________
type in JavaScript:

um ein type zu verwenden, sollen wir einfach fest type definieren, an andere stelle genauer definieren werden.

type Student ={id:String, name:String}

wir haben ein type erstellt, für die type Student hat genaue Eigenschaft und wir können überall verwenden.Z.B bei Liste,Parameter und mit dem Rückgabe wert das auch anwenden kann.

const Student1: {name:String, id:String}={name:"Florian",id:"1"}

const Student1:Student={name:"Florian",id:"1"}

> function update(Students:{name:String, id:String}[],id:String, name:String):{name:String, id:String}[]

> function update(Students:Student[],id:String, name:String):Student[]

wenn wir das wirklich nicht wissen, was es von type ist.Es gibt type (unknown)

const Value1:unknown="?"
--------------------------------------------------------------------------------------------------------------------------------
Die Vergleichstabelle für JavaScript-Vergleichsoperatoren.

Die Seite ist nützlich, um die Unterschiede zwischen verschiedenen Vergleichsoperatoren in JavaScript zu verstehen. JavaScript-Vergleichsoperatoren werden verwendet, um den Wert und den Datentyp von Variablen zu vergleichen. Die Tabelle zeigt, wie die verschiedenen Vergleichsoperatoren in JavaScript funktionieren und welche Ausgabe erwartet werden kann. (Js Comparison table)

https://dorey.github.io/JavaScript-Equality-Table/

if(true){

console.log(true); }

else{

console.log(false); }

OUTPUT: true