##   Zusammenarbeiten mit Git

Das, was wir uns gerade live angucken nennt man "HEAD". bei IntelliJ auch ersichtlich durch die gelbe Markierung. "main" bezeichnet hierbei die Hauptversion (die immer einwandfrei sein sollte, da diese als Grundlage für die zukünftigen Branches fungiert). 

![Bildschirmfoto 2023-03-09 um 10 23 54](https://user-images.githubusercontent.com/126389179/223977929-adb17a17-941f-4a4e-bfeb-405c70ec04ba.png)

Alle sich auf das Hauptprojekt beziehende Projekte außerhalb des "HEAD", nennen sich Branches (auch Zweige) und können als stellvertretend für die Arbeit der verschiedenen Mitarbeiter betrachtet werden, die ebenfalls an diesem Projekt arbeiten. 

![Bildschirmfoto 2023-03-09 um 10 31 31](https://user-images.githubusercontent.com/126389179/223979850-1c6d1640-0cbc-4275-918e-53345d6bb379.png)

Wenn mehrere Branches erstellt worden sind, sollte man gemeinsam überlegen welche Branches man miteinander verbinden möchte. 

![Bildschirmfoto 2023-03-09 um 10 42 27](https://user-images.githubusercontent.com/126389179/223983645-971cc72b-d50c-4748-8633-cbf3bb6396dc.png)

Durch Rechtsklick auf das entsprechende Feature lassen sich beide Features/Branches miteinander verbinden (mergen).

![Bildschirmfoto 2023-03-09 um 10 43 18](https://user-images.githubusercontent.com/126389179/223983793-1214a88f-efcc-47b7-a30f-7710bfa407fb.png)

Sind beide Branches erfolgreich miteinander verbunden worden, sieht das Ganze so aus: 

![Bildschirmfoto 2023-03-09 um 10 44 20](https://user-images.githubusercontent.com/126389179/223984225-817b897a-8185-4b9d-ad00-9f7c2666c693.png)

Sobald man ein neues Feature erstellt hat, kann man dieses auf GitHub über "Pull Requests" mit der Main vergleichen und dies gleichzeitig veröffentlichen. 

![Bildschirmfoto 2023-03-09 um 11 52 41](https://user-images.githubusercontent.com/126389179/224003468-09048311-1679-43fc-96c6-2fcff5b7e3c0.png)

Wenn man dies erfolgreich geschafft hat, wird dies unter dem Überpunkt "Pull Requests" kurzfristig so angezeigt: 

![Bildschirmfoto 2023-03-09 um 11 58 13](https://user-images.githubusercontent.com/126389179/224004419-b74b3c99-982a-4ba2-841c-57f4551e4ae5.png)

und bei IntelliJ so: 

![Bildschirmfoto 2023-03-09 um 12 00 16](https://user-images.githubusercontent.com/126389179/224004537-c17b98f1-5b29-473b-8a40-410a76fd41dc.png)

Wenn der Partner, mit dem man an einem Projekt zusammenarbeitet, dein Projekt (aka Review) noch nicht bestätigt (approved) hat, erhält man diese Sicht: 

![Bildschirmfoto 2023-03-09 um 12 08 27](https://user-images.githubusercontent.com/126389179/224006439-5cf5c40b-b1e1-42e5-8c77-7346a938ac44.png)

## Konflikte beheben

Kommt es zu Konflikten beim Versuch beide Dateien miteinander zu verbinden, öffnet IntelliJ dieses Fenster, welches einem wiederum erlaubt entweder nur die eine Version zu übernehmen oder auch beide zu fusionieren. Des Weiteren kann man im mittigen Fenster die Version auch direkt bearbeiten. 


![Bildschirmfoto 2023-03-09 um 12 40 19](https://user-images.githubusercontent.com/126389179/224014254-d92a2443-9d71-4559-b0c8-ca1ea180bb26.png)

Durch das Kreuz sowie den Pfeil links und rechts, kann man die jeweilige Version direkt übernehmen oder auch ablehnen. Der kleine Zauberstab in der oberen Leiste hat die Funktion leichte Konflikte direkt automatisch zu beheben.

![Kreuz und Pfeil](https://user-images.githubusercontent.com/126389179/224015052-fc7707ee-293a-45fc-85b7-8330e1444434.png)

![Bildschirmfoto 2023-03-09 um 12 41 56](https://user-images.githubusercontent.com/126389179/224015080-31cf98f0-2596-48d7-817e-e2982c8aceaf.png)



