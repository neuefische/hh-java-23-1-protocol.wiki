Wird bei einem Request eine Exception geschmissen, leitet Spring Boot die Exception als „Internal Server Error“ mit dem Status 500 an das Frontend weiter. Dies wird über folgenden Code abgebildet:

Im Controller wird eine ungültige ID übergeben:

<img width="650" alt="1" src="https://user-images.githubusercontent.com/90548830/232581926-cb6bd628-38a4-459f-a9ff-aed2dfe384a4.png">

***

Dadurch wird im Service die Exception ausgelöst:

<img width="650" alt="2" src="https://user-images.githubusercontent.com/90548830/232582249-962fccf2-4e42-44e1-9fb6-8b52e0267b72.png">

***


Der Response lässt aber nicht auf die tatsächliche Ursache schließen:

<img width="650" alt="3" src="https://user-images.githubusercontent.com/90548830/232582013-900278bd-4279-4b1d-827c-b0742544b7f7.png">

***

Es gibt drei Möglichkeiten, den Response zu manipulieren.

## ResponeStatusException
Mit der ResponseStatusException kann der Response verändert werden. Dazu stehen 3 verschiedene Konstruktoren zur Verfügung.

Um nur den http-Status zu setzen:
```
ResponseStatusException(HttpStatus)
```

Um den http-Status und die Nachricht zu setzen:
```
ResponseStatusException(HttpStatus, Nachricht)
```

Um den http-Status, die Nachricht und die verursachende Exception zu setzen:
```
ResponseStatusException(HttpStatus, Nachricht, Exception)
```

***

Dank des Try – Catch Blocks wird die NoSuchElementException gefangen, falls die ID nicht im Repo / in der DB existiert. Es kann dann ein passender http-Status übergeben werden. Auch die Fehlernachricht kann mit angegeben werden:

<img width="650" alt="4" src="https://user-images.githubusercontent.com/90548830/232583680-cfa0c1b4-5bc8-43fe-af4a-750839efb38d.png">

Die Response verfügt nun über den korrekten Status und den passenden Error. Die Fehlernachricht wird aber nicht angezeigt:

<img width="650" alt="5" src="https://user-images.githubusercontent.com/90548830/232583770-a1031abb-037a-49a0-9f97-1d1c2248db50.png">

***

## ResponseEntity

Mit einer ResponesEntity<Type> kann eine Response zurückgegeben werden, welche sowohl den http-Status, als auch den Return Value hält. Es stehen mehrere Konstruktoren zur Verfügung. Im folgendem wird nur auf zwei eingegangen.

Dieser Konstruktor nimmt nur den http-Status entgegen
```
ResponseEntity(HttpStatus)
```

Dieser Konstruktor nimmt den http-Status und einen Body, der einem bestimmten Typs entspricht, entgegen
```
ResponseEntity(Body, HttpStatus)
```

***
Im Try wird bei Erfolg das gefundene Todo als Body zurückgegeben. Im Fehlerfall kann nur der Status angepasst werden, da dein Todo existiert:

<img width="650" alt="6" src="https://user-images.githubusercontent.com/90548830/232585439-af955a52-939b-4c37-adec-3b91941e0ca3.png">

Der Status wurde entsprechend gesetzt, der Body bleibt leer:

<img width="650" alt="7" src="https://user-images.githubusercontent.com/90548830/232585540-7c37b09e-27b0-4d3d-b4ab-a537fd8777df.png">

***

## GlobalExceptionHandler

In dieser Variante wird dank einer Annotation die in einem Controller auftretende Exception an eine extra Klasse weitergeleitet. Symbolhaft nachfolgend skizziert:

<img width="800" alt="8" src="https://user-images.githubusercontent.com/90548830/232586151-9ed56b82-5222-4b62-b41f-d278df8fe783.png">

***

Zunächst wird die GlobalExceptionHandler Klasse mit der @ControllerAdvice Annotation erstellt. Dadurch wird eine Exception, die bisher im Controller gecatched wurde an diese Klasse weitergeleitet.

<img width="650" alt="9" src="https://user-images.githubusercontent.com/90548830/232586315-094f7934-fda7-4f3e-b18d-d9ab167776d4.png">

***

Dann wird eine Methode geschrieben, welche die @ExceptionsHandler Annotation besitzt. In dieser wird die Exception, die durch diese Methode behandet werden soll, angegeben:

<img width="650" alt="10" src="https://user-images.githubusercontent.com/90548830/232586382-4b3c9350-fe39-4320-8da7-7ba7daa61524.png">

***

In der Methode kann nun noch ein Error-Typ angelegt werden. Hierzu wird ein Record angelegt. Die Message kann z.B. der Fehlernachricht der Exception entsprechen. 

<img width="220" alt="11" src="https://user-images.githubusercontent.com/90548830/232586465-d6400d8f-beb7-4b97-9dcc-055b72055519.png">

***

Dieser Record soll als Body der Response verwendet werden. Hierzu muss der Error als Typ der ResponsEntity angegeben werden:
```
public ResponseEntity<BodyType> handleNoSuchElementException(NoSuchElementException e)
```

***

Dann wird der ApiError erzeugt und als Body der ResponseEntity übergeben:

<img width="750" alt="12" src="https://user-images.githubusercontent.com/90548830/232587071-cd769e84-ff84-48dd-aa42-b5b9ca385101.png">

***

Die Methode im Controller kann dafür sehr sauber und simpel bleiben:

<img width="491" alt="13" src="https://user-images.githubusercontent.com/90548830/232587174-11b489ec-babe-4a4d-bd49-8d9b120d02cc.png">

***

Die Response erhält sowohl den korrekten http-Status, als auch die Fehlermeldung der verursachenden Exception:

<img width="540" alt="14" src="https://user-images.githubusercontent.com/90548830/232587265-a1e8813d-4c85-482c-a63c-1acefdedfb87.png">
