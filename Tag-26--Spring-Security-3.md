# Systemintegrationtests 

Durch das Hinzufügen der Annotation @WithMockUser ist das Testen mit einem eingeloggten User wieder möglich. 

![Bildschirmfoto 2023-04-13 um 09 42 30](https://user-images.githubusercontent.com/126389179/231689210-7c3b41e9-ba49-43c9-af68-571e3b158781.png)


Wird ein anonymer User getestet, sieht der Test entsprechend so aus:

![Bildschirmfoto 2023-04-13 um 09 44 41](https://user-images.githubusercontent.com/126389179/231689774-3f0edbe0-eabe-4211-b3d1-6ca4c51534a2.png)

Außerdem ist es wichtig den csrf Token mitzuschicken, sofern die Methode eine Veränderung hervorruft:

![Bildschirmfoto 2023-04-13 um 09 47 17](https://user-images.githubusercontent.com/126389179/231690725-bd4b78eb-b64b-4c0e-b500-924c719144d7.png)


Dies ist die Dependency, um @WithMockUser erfolgreich hinzuzufügen:


`<dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
        </dependency>`

# Logout einrichten

Hierbei fehlt nun nur noch der Button im Frontend:

![Bildschirmfoto 2023-04-13 um 09 54 00](https://user-images.githubusercontent.com/126389179/231692158-53410ee4-3953-4e10-a7b4-74a4ad9bb161.png)


