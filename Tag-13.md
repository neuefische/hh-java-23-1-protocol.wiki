## Integration Tests mit zufälligen IDs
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
