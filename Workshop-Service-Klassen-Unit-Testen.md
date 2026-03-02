# Service klassen in Spring Unit Testen

## 1. Recap: Spring Dependency Injection en de Applicatielaag

### 1.1 Spring en Dependency Injection (Herhaling)

In Spring maken we services aan door de klasse te annoteren met de @Service annotatie. Dit wordt automatisch gedaan voor onze repositories. We kunnen met dependency injection werken door de services (en opslagmechanismen) waarvan we afhankelijk zijn aan te geven in de constructor. Spring vindt dan automatisch welke services we bedoelen op basis van onze annotaties!
Dependency injection kan je ook met domeinobjecten doen door de code waarvan een klasse afhankelijk is mee te geven. Als je dan afhankelijk bent van een interface, kan je middels polymorfisme de implementatie variëren (open closed principle en dependency inversion principle). 
Spring gaat tijdens een opstarten van de applicatie door onze code op zoek naar @Component, @Service en @Bean. Dit heet de component scan en die wordt uitgevoerd omdat dat ingesteld is op onze LingoApplication-klasse via @SpringBootApplication. Spring kijkt voor de dependencies naar de constructor en de benodigde interfaces en kijkt of er Beans zijn geconfigureerd die aan die interface voldoen. Als alternatief kan je ook werken met de @Autowired annotatie op setters, constructor parameters of properties. Als we meerdere implementaties hebben van dezelfde interface (bijvoorbeeld omdat we een testimplementatie hebben), dan moeten we specifiek aangeven welke service we willen gebruiken. Dat kunnen we doen met de @Qualifier annotatie op zowel de service als binnen de constructor. Daarmee kwalificeren we om welke implementatieklasse het gaat door dit aan te geven boven elke @Service en vóór elke parameter in de constructor die de service gebruikt.

Wil je meer weten, lees dant de Spring documentatie: [Introduction to the Spring IoC Container and Beans :: Spring Framework](https://docs.spring.io/spring-framework/reference/core/beans/introduction.html)

### 1.2 De Service en de Applicatielaag (Herhaling)

In de applicatielaag zoals we dat geleerd hebben in semester 3, worden de use cases van het systeem beschikbaar gesteld. Deze laag bevat vooral services, dienstverlenende objecten, die via hun publieke methodes de use cases van de applicatie invullen. Deze services zullen worden aangesproken door presentatieklassen (bijvoorbeeld controllers), maar de services zelf weten niet welke dit precies zullen zijn. Een application service is dus een soort facade: het encapsuleert een complex systeem aan klassen en maakt deze toegankelijk via een (simpele) API.
De typische flow van een service is, in algemene zin, als volgt:

1. Valideren inputwaarden en randvoorwaarden
2. Ophalen domeinobject uit repository of aanmaken domeinobject
3. Actie uitvoeren op domeinobject
4. Domeinobject opslaan
5. Relevante toestand teruggeven
   Services kunnen gebruik maken van opslagmechanismen uit de datalaag (via een interface) of van andere applicatie services in het systeem.

## 2. Unit testen van Service Klassen met Test Doubles

### 2.1 Test Doubles

Test doubles zijn een manier om de afhankelijkheden (dependencies of collaborators) van een klasse te vervangen met testimplementaties om zo meer controle te hebben gedurende een test. Je kan test doubles gebruiken met verschillende redenen en je kan ze ook zo benoemen. Hoewel wij vooral gaan werken met *mocks*, kunnen we de volgende soorten test doubles onderscheiden:

| **Naam** | **Doel**                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------ |
| *Dummy*  | Vult een dependency, maar wordt verder niet aangeroepen                                          |
| *Stub*   | Geeft voorgeprogrammeerde antwoorden terug onafhankelijk van gegeven input                       |
| *Fake*   | Is een versimpelde implementatie van het object dat het vervangt                                 |
| *Spy*    | Stub die dingen bijhoudt om achteraf assertions over te doen                                     |
| *Mock*   | Stub, waarbij zowel te verwachte calls als de assertions daarop van tevoren te programmeren zijn |

De term *mock* of *stub* wordt ook wel gebruikt voor het algemene fenomeen van test
doubles, maar zijn in de strikte zin specifieke vormen van test doubles. Zie ook: [Mocks Aren't Stubs]([Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)

Door gebruik te maken van Java *interfaces* kunnen we onze eigen *test doubles* schrijven. Omdat dit aardig wat werk is, kunnen we ook een library gebruiken. De Mockito library is een mocking library die op basis van een klasse een *mock* of een *spy* kan genereren met behulp van Java’s Reflection API. 

https://site.mockito.org/

### Unit testen met test doubles

Als we kijken naar de FIRST-principles, willen we de service voor onze unit test zoveel mogelijk op zichzelf, geïsoleerd testen. Op die manier kunnen we namelijk gericht de logica van onze service testen, zonder afhankelijk te zijn van de toestand van onze opslag of andere services. We willen de volledige controle in onze test, maar wel testen met realistische data.

#### Voorbeeld: WordServiceTest

- Open je Lingo Codebase

- Open het betstand: `src/test/java/nl/hu/s4/project/words/application/WordServiceTest.java`

We zien hier de volgende test setup:

![Workshop-Service-Klassen-Unit-Testen-Word-Service.png](Workshop-Service-Klassen-Unit-Testen-Word-Service.png)

- Als aanroeper (test driver) gebruiken we, zoals in elke test tot dusver, het JUnit 5 framework.

- We testen WordService en indirect Word.

- Als vervangende collaborator (test double) gebruiken we een mock die we opbouwen met behulp van de Mockito library.

- Deze mock geven we mee in de constructor van de service. Dat kan dankzij dependency injection.

#### Hoe gebruiken we Mockito

**Importeer Mockito** met een algemene static import, zodat je de statische Mockito.* methoden kunt gebruiken:

`import static org.mockito.Mockito.*;`

**Maak de dependency** die je wilt mocken aan met: `Mockito.mock()`. Voorbeeld: `WordRepository mockRepository = mock(WordRepository.class);`

**Configureer de mock** door aan te geven wat hij moet teruggeven met `Mockito.when`. Je kunt hem bijvoorbeeld het woord appel laten teruggeven bij het argument "5" door het volgende te schrijven:

```java
when(mockRepository.findRandomWordByLength(5))  
        .thenReturn(Optional.of(new Word("appel")));
```

Je kunt hem ook "appel" laten teruggeven onafhankelijk van het argument:

```java
when(mockRepository.findRandomWordByLength(anyInt()))  
        .thenReturn(Optional.of(new Word("appel")));
```

## 3. Unit testen voor de LingoService

![Workshop-Service-Klassen-Unit-Testen-testopstelling.png](Workshop-Service-Klassen-Unit-Testen-testopstelling.png)

We gaan nu unit testen schrijven voor de LingoService. De eerste methode doen we voor. Implementeer de rest zelf.

```java
public Progress startNewGame() {
    String solution = wordService.provideRandomWord(LingoTrainer.MIN_WORD_LENGTH);
    LingoTrainer lingoTrainer = LingoTrainer.startGame(solution);
    gameRepository.save(lingoTrainer);
    return mapToProgress(lingoTrainer);
}
```

### Stap 1 Analyseer de methode

#### Wat gebeurt hier?

1. `WordService` wordt aangeroepen

2. Een nieuwe `LingoTrainer` wordt aangemaakt

3. De repository slaat die trainer op

4. Er wordt een `Progress` teruggegeven

#### Hoeveel paden?

Er is maar **één pad**:

- Happy flow

Geen branching, geen exception in deze methode.

### Stap 2: Wat testen we wel en niet?

We testen het gedrag van de service. Niet het framwork of de werking van LingoTrainer.

#### ✅ WEL

- WordService wordt aangeroepen met `MIN_WORD_LENGTH`

- Repository.save wordt aangeroepen

- Er wordt een Progress teruggegeven

- De Progress bevat consistente data

#### ❌ NIET

- Dat Spring `@Transactional` werkt

- Dat JPA echt opslaat

- De interne logica van `LingoTrainer`

- De volledige mapping van elk veld

Stap 3: Test implementeren

```java
package nl.hu.s4.project.lingo.application;

import nl.hu.s4.project.lingo.data.GameRepository;
import nl.hu.s4.project.lingo.domain.LingoTrainer;
import nl.hu.s4.project.words.application.WordService;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class LingoServiceTest {

    @Test
    @DisplayName("starts a new game and saves it in the repository")
    void startNewGame() {

        // Arrange
        WordService mockWordService = mock(WordService.class);
        GameRepository mockRepository = mock(GameRepository.class);

        when(mockWordService.provideRandomWord(LingoTrainer.MIN_WORD_LENGTH))
                .thenReturn("appel");

        LingoService service = new LingoService(mockWordService, mockRepository);

        // Act
        Progress result = service.startNewGame();

        // Assert

        // 1. WordService is aangeroepen
        verify(mockWordService)
                .provideRandomWord(LingoTrainer.MIN_WORD_LENGTH);

        // 2. Repository.save is aangeroepen
        verify(mockRepository)
                .save(any(LingoTrainer.class));

        // 3. Resultaat is logisch
        assertNotNull(result);
        assertEquals("appel", result.solution());
        assertEquals(1, result.roundNumber()); // afhankelijk van domeinlogica
    }
}
```

### Doorloop nu zelf dezelfde stappen voor de andere methoden van de LingoService.
