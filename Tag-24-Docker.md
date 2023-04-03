# Docker
## Was und warum:

* Plattform um Apps in definierter Umgebung laufen zu lassen (Container)
* Container wird aus Vorlage erstellt (Image)
* Container wird auf Plattform ausgeführt

<img width="769" alt="Screenshot 2023-04-03 at 12 35 03" src="https://user-images.githubusercontent.com/126061860/229485722-35e4a4cd-e9ed-44b6-b2b3-41b582bbfbae.png">


Docker ist eine Open-Source-Plattform, die es Entwicklern ermöglicht, Anwendungen in Containern auszuführen, die unabhängig von der zugrunde liegenden Infrastruktur sind. 

Ein Container ist ein standardisiertes Softwarepaket, das alle erforderlichen Komponenten enthält, um eine Anwendung auszuführen, einschließlich des Codes, der Laufzeitumgebung, der Bibliotheken und anderer Abhängigkeiten. 

Mit Docker können Entwickler Anwendungen in Container verpacken und bereitstellen, die auf jeder Plattform oder jedem Rechner ausgeführt werden können, der Docker unterstützt, ohne dass sie sich um die spezifische Umgebung kümmern müssen. <br>
## Wo herunterladen:
Link: https://www.docker.com/ (Achtung: Apple Chip auswählen)
## Wie steuern: 
Via Benutzungsoberfläche, oder via Terminalbefehle. 
## Wie einrichten: 

Die wichtigsten Terminalbefehle: 

* docker run: Startet einen Docker-Container aus einem Image.
* docker pull: Lädt ein Docker-Image aus einem öffentlichen oder privaten Repository herunter.
* docker ps: Zeigt eine Liste aller aktiven Docker-Container auf dem System an.
* docker stop: Stoppt einen laufenden Docker-Container.
* docker rm: Löscht einen Docker-Container.
* docker images: Zeigt eine Liste aller auf dem System vorhandenen Docker-Images an.
* docker build: Erstellt ein Docker-Image aus einem Dockerfile.