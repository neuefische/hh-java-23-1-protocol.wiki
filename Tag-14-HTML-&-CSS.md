# #HTML (HyperText Markup Language)
HTML ist eine Auszeichnungssprache (keine Programmiersprache)
* Alle HTML-Dokumente müssen mit einer Dokumenttyp-Deklaration beginnen: `<!DOCTYPE html>`
* Das HTML-Dokument selbst beginnt mit `<html>` und endet mit `</html>`
* Der sichtbare Teil des HTML-Dokuments liegt zwischen `<body>` und `</body>`
* Mit dem Titel definieren wir den Namen unserer Website: `<Title>`Website`</Title>` <br>
(dieser wird im Reiter des Tabs angezeigt)
* Der Title wird im Head und über den Body geschrieben<br>
* Die Headings werden in den Body geschrieben und können mit `<h1>Überschrift 1</h1>` bis`<h6>Überschrift 6</h6>` unterteilt werden<br>
* Die Headings dienen nicht nur als Überschriften, sondern sind auch für den Googlebot relevant, der die Website in den Google-Suchergebnissen anzeigt.<br>
  
Aufbau <br>
`!DOCTYPE html>`<br>
`<html>`<br>
`<head>`<br>
`<Title>Website</Title>`<br>
`</head>`<br>
`<body>`<br>
`<h1>My First Heading</h1>`<br>
`<p>My first paragraph.</p>`<br>
`<h2>My second Heading</h2>`<br>
`<p>My second paragraph </p>`<br>
`</body>`<br>
`</html>`<br>

*Alle Tags findet ihr unter [AllTheTags](https://allthetags.com/)<br>
*(mit `<a href="https://allthetags.com">AllTheTags</a>` könnt ihr Hyperlinks einfügen)<br>
## So erstellen wir uns Projekt bei IntelliJ
* Wir gehen auf File -> new Project, und wählen dort ein "empty Project" <br>
![Bildschirm­foto 2023-03-21 um 08 26 11](https://user-images.githubusercontent.com/126148715/226541742-dcd51465-1c76-42aa-9068-f20ebe954fe4.png)
* danach erstellen wir uns eine index.html-file <br>
![Bildschirm­foto 2023-03-21 um 08 29 55](https://user-images.githubusercontent.com/126148715/226542248-9db18d73-fd4f-417c-83f6-0d085639688d.png)<br>

## Im Browser anzeigen <br>
* über die Icons können wir in IntelliJ direkt unsere Seite aufrufen <br>
![Bildschirm­foto 2023-03-21 um 08 44 07](https://user-images.githubusercontent.com/126148715/226544827-e4dff383-14b7-4f1f-9fca-72d4bcd17d0f.png)<br>
* mit einem Rechtsklick untersuchen und rufen wir den Quellcode der Website auf <br>
* Im Code oben links finden wir das Dev-Tool für die Endnutzergeräte <br>
![Bildschirm­foto 2023-03-21 um 08 51 41](https://user-images.githubusercontent.com/126148715/226545774-ef0b6014-7cfd-4502-a466-61fd6f4a9ed3.png)
* hier können wir die Geräte auswählen und das Seitenverhältnis per Mausklick anpassen<br>
![Bildschirm­foto 2023-03-21 um 08 53 54](https://user-images.githubusercontent.com/126148715/226546269-4c633db3-4467-4191-b71b-9960cdeb5670.png)


### mit HTML sollten wir nur die Information mitgeben die die Seite enthalten soll!<br>
* am besten keine align =center/rights/left dazuschreiben oder Farben auswählen
* all das machen wir mir CSS



#  CSS (Cascading Style Sheets)
## CSS Basics
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS">CSS Documentation</a>
* CSS erlaubt HTML zu designen und zu verändern
* CSS beschreibt das Design
* Auch CSS ist keine Programmiersprache
* Elemente können z.B. durch ihren Typ, Klassennamen, oder durch eine ID refrenziert werden.
* lemente können durch CSS beliebig verändert werden
### Einbinden über link Tag im head des html Dokuments.
`<link rel="stylesheet" href="css/style.css" />`
## Rulesets
* wählen 1 oder mehrere Elemente aus und wenden darauf verschiedene Rules an.
* Selektoren können verknüpft werden um präzise Auswahl zu treffen.
<pre><code class="language-css"><span class="hljs-selector-tag">p</span>, <span class="hljs-selector-tag">div</span> { <span class="hljs-comment">/* Alle p und alle div Elemente */</span>
  <span class="hljs-attribute">border</span>: <span class="hljs-number">1px</span> solid red;
}

<span class="hljs-selector-tag">div</span> <span class="hljs-selector-class">.box</span> { <span class="hljs-comment">/* Klasse box innerhalb eines divs */</span>
  <span class="hljs-attribute">width</span>: <span class="hljs-number">100px</span>;
  <span class="hljs-attribute">height</span>: <span class="hljs-number">100px</span>;
}

<span class="hljs-selector-tag">p</span><span class="hljs-selector-pseudo">:nth-child</span>(<span class="hljs-number">2</span>) { <span class="hljs-comment">/* Jedes 2. p Element */</span>
  <span class="hljs-attribute">background-color</span>: <span class="hljs-number">#a0a0a0</span>;
}
</code></pre>
## All CSS Simple Selectors
<div class="w3-responsive">
<table class="ws-table-all notranslate">
  <tbody><tr>
    <th style="width:20%">Selector</th>
    <th style="width:20%">Example</th>
    <th>Example description</th>
  </tr>
  <tr>
    <td>#<i>id</i></td>
    <td class="notranslate">#firstname</td>
    <td>Selects the element with id="firstname"</td>
  </tr>
  <tr>
    <td>.<i>class</i></td>
    <td class="notranslate">.intro</td>
    <td>Selects all elements with class="intro"</td>
  </tr>
  <tr>
    <td><em>element.class</em></td>
    <td class="notranslate">p.intro</td>
    <td>Selects only &lt;p&gt; elements with class="intro"</td>
  </tr>
  <tr>
    <td>*</td>
    <td class="notranslate">*</td>
    <td>Selects all elements</td>
  </tr>
  <tr>
    <td><i>element</i></td>
    <td class="notranslate">p</td>
    <td>Selects all &lt;p&gt; elements</td>
  </tr>
  <tr>
    <td><i>element,element,..</i></td>
    <td class="notranslate">div, p</td>
    <td>Selects all &lt;div&gt; elements and all &lt;p&gt; elements</td>
  </tr>
</tbody></table>
</div>

### Specificity Hierarchy
Jeder CSS-Selektor hat seinen Platz in der Spezifitätshierarchie.

1. Inline styles - Example: `<h1 style="color: pink;">`
2. IDs - Example: #navbar
3. Classes, pseudo-classes, attribute selectors - Example: .test, :hover, [href]
4. Elements and pseudo-elements - Example: h1, ::before
### Die folgende Tabelle zeigt einige Beispiele zur Berechnung von Spezifitätswerten:
<table class="ws-table-all notranslate">
  <tbody><tr>
    <th>Selector</th>
    <th>Specificity Value</th>
    <th>Calculation</th>
  </tr>
  <tr>
    <td>p</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>p.test</td>
    <td>11</td>
    <td>1 + 10</td>
  </tr>
  <tr>
    <td>p#demo</td>
    <td>101</td>
    <td>1 + 100</td>
  </tr>
  <tr>
    <td>&lt;p style="color: pink;"&gt;</td>
    <td>1000</td>
    <td>1000</td>
  </tr>
  <tr>
    <td>#demo</td>
    <td>100</td>
    <td>100</td>
  </tr>
  <tr>
    <td>.test</td>
    <td>10</td>
    <td>10</td>
  </tr>
  <tr>
    <td>p.test1.test2</td>
    <td>21</td>
    <td>1 + 10 + 10</td>
  </tr>
  <tr>
    <td>#navbar p#demo</td>
    <td>201</td>
    <td>100 + 1 + 100</td>
  </tr>
  <tr>
    <td>*</td>
    <td>0</td>
    <td>0 (the universal selector is ignored)</td>
  </tr>
  </tbody></table>

## Flexbox
* Standardisiertes Layout das alle Browser unterstützen.
* Simple Regeln um Boxen zu positionieren, unabhängig von Bildschirmgröße.
* Flexboxen sind inkompatibel zu anderen Positionierungsangaben.
* Passt sich dynamisch an Bildschirmgrößen an.
<h4>justify-content</h4>
<figure class="wp-block-image is-resized"><img decoding="async" src="https://css-tricks.com/wp-content/uploads/2018/10/justify-content.svg" alt="flex items within a flex container demonstrating the different spacing options" width="350"></figure>
<h4>align-items</h4>
<figure class="wp-block-image is-resized"><img decoding="async" src="https://css-tricks.com/wp-content/uploads/2018/10/align-items.svg" alt="demonstration of differnet alignment options, like all boxes stuck to the top of a flex parent, the bottom, stretched out, or along a baseline" width="350"></figure>

<a href="https://css-tricks.com/snippets/css/a-guide-to-flexbox/">Flexbox Guide</a>

## Grid
* Layout anhand eines fixen Gitternetzes
* Passt sich nur bedingt an die Bildschirmgröße an
* Gut für App-Layouts
<img decoding="async" loading="lazy" src="https://css-tricks.com/wp-content/uploads/2018/11/dddgrid-template-areas.svg" alt="Example of grid-template-areas" width="347" height="268">

<a href="https://css-tricks.com/snippets/css/complete-guide-grid/">Grid Guide</a>

<a href="https://css-tricks.com/wp-content/uploads/2022/02/css-grid-poster.png">Poster</a>