# Wat is een integratietest in Spring Boot?

In een Spring Boot applicatie betekent integratie meestal:

- Jouw `@Service` werkt samen met:
  
  - echte `@Repository`
  
  - echte database (bijvoorbeeld H2)
  
  - echte Spring dependency injection
  
  - echte `@Transactional` afhandeling

We testen dus niet alleen logica, maar ook:

- Wiring (is alles goed geconfigureerd?)

- Persistence (werkt save/find écht?)

- Transacties

- Samenwerking tussen lagen



## Hoe starten we zo’n test?

Dat doen we met:

```java
@SpringBootTest

```

Bijvoorbeeld:

```java
@SpringBootTest
class LingoServiceIntegrationTest {
}

```


