# GitHub 

## Zur Zusammenarbeit im Team

### Repository Erstellung:
1. Repository erstellen in GitHub und anschließend in IntelliJ importieren, oder:
2. In IntelliJ erstellen und anschließend auf GitHub stellen:<br> 
--> IntelliJ -> Git (Leiste oben) -> Share Project on GitHub 

### Import Repository in IntelliJ:<br>
File -> new project -> from version control -> URL des GitHub Projekts eingeben (zu finden im GitHub Repository unter "<> Code" (grüner Button) 
### Bearbeitung und Upload/ Download Änderungen
* nach eigener Bearbeitung: (commit and) push wählen, um Änderungen auf GitHub zu stellen (oder in IntelliJ rechts oben grünen Aufwärts-Pfeil klicken)
* um neuesten Stand Bearbeitung herunterzuladen: in IntelliJ rechts oben blauen Abwärts-Pfeil klicken
 
### Kollaborateure einladen<br>
in GitHub ins Repository gehen -> Settings (Zahnradsymbol) -> "Collaborators" --> hier Personen adden

# Testen (in IntelliJ mit JUnit)
### Test generieren:<br>
* Innerhalb der Klasse die getestet wird rechts Mausklick -> “Generate” -> "Test" (wichtig, hier JUnit Version 5.8.1 wählen)
* Test Class öffnet sich<br>

Test ist aus drei Teilen aufgebaut:
1. Given: (kontrollierte) Ausgangslage
2. When: hier findet der tatsächliche Test statt
3. Then: Überprüfung Testergebnis 

Bei Benennung der Testmethode "whenThen"-Formulierung verwenden

### Beispiel Code Test: 

``` 
class MainTest{
 @Test
 void shouldReturnTrueWhenGivenAStringLongerThan20(){
    //Given
    String longEnough = "This String will be longer than 20.";
     //When
     boolean actual = Main.isLongerThan20(longEnough);
     //Then
     assertEquals(true, actual);
  }
}

```

# Student Service
* Vorstellung Franz Wilhelmy (Ansprechpartner für alle nicht-fachlichen Fragen, Kontakt: slack, email)
* Vorstellung Career Success Management (Valeria)
* Talent-App

Links:
* [Liste der Partnerunternehmen](https://docs.google.com/spreadsheets/d/1LGj3Hqu_b4GIfdWpvYAVcfaO4YD7oHBBqP4iv-tAqHQ/edit#gid=0)
* [CSM_1.week.team.pdf](https://github.com/neuefische/hh-java-23-1-protocol/files/10869023/CSM_1.week.team.pdf)


# Test-Driven-Development
neue Herangehensweise: zuerst Tests schreiben, dann erst Produktivcode erstellen (Test -> Methode)

Vorteil: Code ist weniger fehleranfällig und "cleaner"

## Beispiel: Methode "fizzbuzz"
* 4 Anforderungen sind zu erfüllen

Workflow: 
* neue Klasse erstellen "FizzbuzzTest"
* Test für 1. Testanforderung schreiben
* Klasse "Fizzbuzz" automatisch generieren lassen (drüberhovern und create class auswählen) oder manuell anlegen
* Methode "fizzbuzz" automatisch generieren lassen (drüberhovern und create class auswählen) oder manuell anlegen
* Methode schreiben, die Testkriterien des ersten Tests erfüllt 
* Schritte für 2. Testanforderung wiederholen
* beim Anpassen der Methode Modulo-Operator verwenden (gibt den Restwert einer Division zurück)
* Schritte für 3. und 4. Testanforderung wiederholen

-> [Demo-Code "Fizzbuzz"](https://github.com/mboosch/JUnitTests-Demo)

## Bonus-Aufgabe: Methode "sumSquareOrSubstract"
* [Musterlösung](https://github.com/Flooooooooooorian/hh-23-1-SumOrSquare)

## Weitere Bonus-Aufgaben:
* [Codewars](https://www.codewars.com/kata/53da3dbb4a5168369a0000fe/train/java)