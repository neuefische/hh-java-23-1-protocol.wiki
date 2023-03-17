# WebClient
Ziel: wir möchten auf eine externe API zugreifen, z. B. die Futurama-API, und uns Charaktere zurückgeben lassen. 

## Workflow:
### Infos über die API einholen
- googeln nach futurama REST-API
- alle Infos zur Verwendung einer API, u. a. wie sich die URL zusammensetzt, Basis-URL, Endpunkte, Querys, Datenstruktur findet man immer in den Documentations, hier REST auswählen)

### Backend schreiben, dass diese Daten abruft
* beim Erstellen eines neuen Projekts mit Spring neben Spring Web auch Spring Reactive Web auswählen
* wir benötigen: 
#### a) Controller: Endpunkt, der die Anfrage 
GET https://localhost:8080//api/futurama 
entgegennimmt, z. B. vom Postman, und sie an den Service weiterleitet
#### b) Service: ruft dann die externe API auf, stellt die Anfrage 
GET https://api.sampleapis.com/futurama +entsprechende Pfad-Ergänzung. 
Die Daten die zurückkommen werden vom Service entgegengenommen, wieder an den Controller weitergegeben und von diesem an Postman. 
#### c) Modelklassen: Klassen oder Records, mit denen wir die Datenstruktur unserer Response nachbauen

<img width="1280" alt="Screenshot 2023-03-17 at 3 01 26 AM" src="https://user-images.githubusercontent.com/118136613/225793089-18e39972-bb90-45ec-952d-5f7caeea0076.png">

### Code Controller: 
- GET-Mapping ruft Methode des Service auf

![Screenshot 2023-03-17 at 3 18 54 AM](https://user-images.githubusercontent.com/118136613/225795454-7ac44d3b-48c8-4ad4-9cee-39a59f728387.png)

### Code Service: 
- für den Zugriff auf die externe API benötigen wir den WebClient
- WebClient = umfangreiches Framework mit dem komplexe Anfragen vorbereitet und durchgeführt werden können
- in die Klammern nach create wird die Basis-URL eingesetzt

![Screenshot 2023-03-17 at 3 34 38 AM](https://user-images.githubusercontent.com/118136613/225797818-c942f469-d2ea-49dd-9528-d71d180abde1.png)

- Dependency in die pom.xml einbinden: 

<img width="662" alt="Screenshot 2023-03-17 at 3 33 00 AM" src="https://user-images.githubusercontent.com/118136613/225797525-040e7631-1064-4ed8-9d66-4730632e096a.png">

- wir schreiben eine Methode, die uns einen Charakter zurückgeben soll

![Screenshot 2023-03-17 at 3 38 01 AM](https://user-images.githubusercontent.com/118136613/225798427-0539d667-b1de-408c-8a5a-e3c516c2ea28.png)

- hierzu nutzen wir den WebClient mit .get
- die URL bekommt die notwendige Pfadergänzung (siehe Documentations)
- mit .retrieve() und .toEntity() geben wir an, in welcher Form wir die Daten erhalten wollen
- hier müssen wir eine Datenform in Java angeben, die dem entspricht, was wir von der API zurückbekommen
- dafür entsprechende Klassen oder Records anlegen; sind die Daten verschachtelt, müssen wir das mit unseren Records nachbauen 
- Daten, die zurückkommen, genau anschauen: pro geschweifter Klammer eine Klasse/Record erstellen, eckige Klammert heißt, es ist eine Liste 
- Eigenschaften in Objekten, die wir nicht wollen, können einfach weggelassen werden 

![Screenshot 2023-03-17 at 3 53 59 AM](https://user-images.githubusercontent.com/118136613/225800623-1561c606-b160-4039-bdd9-eac040dbeb17.png)

![Screenshot 2023-03-17 at 3 54 33 AM](https://user-images.githubusercontent.com/118136613/225800701-bd33b755-a561-4087-a1a6-393912ecdbd2.png)

- mit .block() sagen wir, dass wir auf das Ergebnis warten
- im return holen wir uns mit .getBody() den Body, die Daten die wir möchten
- .requireNonNull() benutzen wir, um Warnungen zu vermeiden
- wenn die API eine Liste zurückgeben soll, geben wir bei .toEntity() folgendes ein: 

![Screenshot 2023-03-17 at 4 02 32 AM](https://user-images.githubusercontent.com/118136613/225801936-65bbe25d-5c0c-4096-aca8-f3073fe3593d.png)

- jetzt können wir unseren Server starten und eine Request z. B. bei Postman eingeben
- wir bekommen die gewünschten Daten und können mit diesen weiter arbeiten

Link: [free API's](https://apipheny.io/free-api/)


# Integration Tests mit zufälligen IDs
In unserem Beispiel testen wir, ob bei einem Post-Request einer Bestellung eben diese Bestellung wie gewünscht zurückgegeben wird. Die Bestellung hat folgende Eigenschaften:
* zufällige ID 
* Produktliste

### Problem: zufällige ID lässt sich nicht vorhersagen, wie sollen wir also testen, ob die richtige ID zurückgegeben wird?

Eine Möglichkeit: wir lassen die Abfrage nach der ID weg. In unserem Beispiel prüfen wir also zunächst nur die Produktliste der Bestellung. Im Anschluss prüfen wir dann, **ob** eine Bestellungs-ID vorhanden ist, aber nicht, **wie** sie aussieht.

```
@Test
    void postOrder() throws Exception {
        String responseBody = mockMvc.perform(post("/api/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                []
                                """))
                .andExpect(status().isOk())

  //*******Hier prüfen wir nur auf die Produktliste, nicht auf die ID!!********    
                .andExpect(content().json("""             
                        {
                            "products": []            
                        }
                        """))

       //*******Hier prüfen wir, ob eine ID vorhanden ist!********
                .andExpect(jsonPath("$.id").isNotEmpty())   

```

### Um zu prüfen, ob die Bestellung auch tatsächlich im Order-Repository gespeichert wurde: 
1. erstellen wir zunächst eine **String-Variable mit dem Namen responseBody**, in die wir das **Ergebnis unseres Post-Requests** speichern.
2. sorgen wir dafür, dass das Ergebnis des Post-Requests auch wirklich als String gespeichert wird.
3. erstellen wir einen **Object-Mapper**.
4. nutzen wir den Object-Mapper, um unseren String responseBody, der im JSON-Format vorliegt, in ein Java-Object vom Typ Order zu konvertieren.
5. prüfen wir, ob die Order wirklich im Order-Repository gespeichert wurde


```
@SpringBootTest
@AutoConfigureMockMvc
public class OrderIntegrationTest {

    @Autowired
    MockMvc mockMvc;

    @Autowired
    OrderRepository orderRepository;

//******** 3. erstelle ObjectMapper **********
    @Autowired
    ObjectMapper objectMapper;

    @Test
    @DirtiesContext
    void postOrder() throws Exception {

       
//******* 1. erstelle String-Variable  mit dem Namen responseBody und speichere dort den Post-Request ******
         String responseBody = mockMvc.perform(post("/api/orders")      
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                []
                                """))
                .andExpect(status().isOk())
                .andExpect(content().json("""
                        {
                            "products": []
                        }
                        """))
                .andExpect(jsonPath("$.id").isNotEmpty())

//****** 2. In den folgenden drei Zeilen sorgen wir dafür, dass der String responseBody auch wirklich ein String ist *********
                .andReturn()                                  
                .getResponse()                                 
                .getContentAsString();                        

 //******* 4. Konvertierung vom JSON Body in ein Java Objekt vom Typ Order ********
        Order order = objectMapper.readValue(responseBody, Order.class);

//******* 5. Prüfe ob die Order wirklich im Repository gespeichert wurde ********
        Order actual = orderRepository.get(order.id());
        Order expected = new Order(order.id(), List.of());

        assertEquals(expected, actual);
    }
}


```
