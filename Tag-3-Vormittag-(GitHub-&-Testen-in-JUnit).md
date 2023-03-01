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

# Testen (in INtelliJ mit JUnit)
### Test generieren:<br>
* Innerhalb der Klasse die getestet wird rechts Mausklick -> “Generate” -> "Test" (wichtig, hier JUnit Version 5.8.1 wählen)
* Test Class öffnet sich<br>

Test ist aus drei Teilen aufgebaut:
1. Given: (kontrollierte) Ausgangslage
2. When: hier findet der tatsächliche Test statt
3. Then: Überprüfung Testergebnis 

Bei Benennung der Testmethode "whenThen"-Formulierung verwenden