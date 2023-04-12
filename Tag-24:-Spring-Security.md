# Spring Security





# Spring Security Cookies
## Principal Framework

- Identität des Benutzers


```
public String getMe(Principal principal) {  
if (principal == null) {  
	return "No one logged in";  
}  
	return principal.getName();  
}
```

_1. Möglichkeit (funktioniert nur im Controller)_

```
public String getMe() {  
return SecurityContextHolder.getContext().getAuthentication().getName();  
}
```

_2. Methode (funktioniert überall)_


<img width="1074" alt="Authrization Type" src="https://user-images.githubusercontent.com/2846693/231373098-a3c2ac99-e8b7-481f-b6c5-5545543f7333.png">

_Authorization Type "Basic Auth" auswählen, um Zugangsdaten einzugeben_

<img width="1076" alt="Base64" src="https://user-images.githubusercontent.com/2846693/231373705-42cbdc42-60c2-4552-acce-5f9c9bde241a.png">

_Unter **Headers** > **Authorization** wird Base64-Code generiert (kann mit [bestimmten Webseiten](https://www.base64decode.org) decoded werden)_

<img width="1422" alt="JSESSIONID" src="https://user-images.githubusercontent.com/2846693/231375745-24134433-bc8a-4e25-8cfa-fb52f16fb5cd.png">

_Erstellter Cookie kann bei Browser über Netzwerkanalyse angezeigt werden_

## CSRF-Token

- steht für Cross-Site Request Forgery
- Token dient zum Schutz vor Angriffen

```
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
      CsrfTokenRequestAttributeHandler requestHandler = new CsrfTokenRequestAttributeHandler();
      requestHandler.setCsrfRequestAttributeName(null);

      return http
              .csrf(csrf -> csrf
                      .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                      .csrfTokenRequestHandler(requestHandler))
              .httpBasic()
              .authenticationEntryPoint((request, response, authException) -> response.sendError(HttpStatus.UNAUTHORIZED.value(), HttpStatus.UNAUTHORIZED.getReasonPhrase()))
              .and()
              .authorizeHttpRequests()
              .requestMatchers("/api/users/**").permitAll()
              .requestMatchers("/api/**").authenticated()
              .anyRequest().permitAll()
              .and()
              .formLogin()
              .and().build();
  }
```

_Code um CSRF-Token zu generieren_

<img width="1085" alt="XSRF-TOKEN" src="https://user-images.githubusercontent.com/2846693/231378761-88b1aada-469a-43df-a503-e7e48c811be4.png">

_Wird bei Postman bei GET-Anfrage bei **Cookies** angezeigt_

<img width="1078" alt="XSRF-Token-Header" src="https://user-images.githubusercontent.com/2846693/231379350-55b7c1d1-33d6-4697-9e20-bd3e3891804f.png">

_Unter Header Token mit dem Key "X-XSRF-TOKEN" eintragen_

## Logout-Funktion

```
.logout()
```

_.logout() ersetzt formLogin()_
