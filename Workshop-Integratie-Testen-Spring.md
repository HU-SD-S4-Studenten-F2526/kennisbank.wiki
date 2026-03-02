# Integratie testen

## Testen met verschillende reikwijdtes

In ons project werken we met een lagenarchitectuur. Dat betekent dat verantwoordelijkheden zijn verdeeld over verschillende lagen in de applicatie.

Globaal:

- **Presentatielaag** (controllers / REST)

- **Applicatielaag** (services, use cases)

- **Domeinlaag** (business rules)

- **Datalaag** (repositories / database)

- Externe componenten (database, Spring framework).

Testen kunnen verschillende reikwijdtes hebben. Zodra een test de echte implementatie van klasses en methodes in meerde lagen raakt, noemen we dat een een integratietest of unit-integratie test.

We bespreken eerst het verschil tussen unittest en integratietests en zullen dan *hands on* aan de slag gaan met integratietests van verschillende reikwijdte.

### Unittests

Wanneer je onderdelen van de lagen unittest, test je ze in isolatie. Dat betekent dat je alleen het onderdeel test dat je wilt beoordelen — de *System Under Test* — en dat je alle samenwerkende klassen vervangt door test doubles (bijvoorbeeld mocks).

Waarom doen we dat zo strikt?

Omdat testen in isolatie een aantal belangrijke voordelen heeft:

1. **Unit testen zijn snel**.

2. **foutlokalisatie**: Een unittest test één logisch stuk gedrag. Als zo’n test faalt, weet je vrijwel direct waar het probleem zit. Je hoeft niet te zoeken door meerdere lagen of afhankelijkheden heen. De fout zit in het onderdeel dat je test.

3. **Levende documentatie**: unittests laten zien hoe een klasse zich hoort te gedragen in verschillende situaties. Iemand die de tests leest, begrijpt sneller wat de bedoeling van de code is. 

4. **Veiligheidsnet bij refactoring**: Als je code wilt verbeteren of opschonen, geven unittests je vertrouwen. Zolang de tests groen blijven, weet je dat de functionaliteit nog klopt. Zonder tests wordt refactoring al snel risicovol.

5. **Voorkomen dat testen falen door externe factoren**: Je wilt dat een unittest alleen faalt wanneer jouw logica fout is — niet door iets daarbuiten. Door afhankelijkheden te vervangen door test doubles voorkom je dat je tests falen door externe factoren. Denk aan een database die niet beschikbaar is, een netwerkstoring of een andere service die onverwacht gedrag vertoont. 

6. **Makkerlijker om specifieke paden te testen**: In een echte applicatie kun je sommige scenario’s moeilijk of zelfs nooit bereiken via de normale interface. Met mocks kun je bijvoorbeeld forceren dat een repository een lege Optional teruggeeft of een exception gooit. Zo kun je ook uitzonderingssituaties gecontroleerd testen.

7. **Voorkomen van grillige of onvoorspelbare tests**: Door tests volledig onafhankelijk te maken van externe toestand en infrastructuur, zorg je dat ze consistent en betrouwbaar blijven.

Kort gezegd: unittests in isolatie zijn snel, voorspelbaar, precies en geven je controle. 

component testen

Vaak gebruik je binnen een unit test meerdere klassen. Dit noem je ook wel een **component test**. Je test in dit geval de samenhang in functionaliteit, maar integreert niet met een framework of tussen services op verschillende lagen. Onze unit testen op het domein zullen vaak component testen zijn. Bekijk bijvoorbeeld de volgende code snippets:

```java
 public LingoTrainer() {
    }

    public static LingoTrainer startGame(String solution) {
        LingoTrainer lingoTrainer = new LingoTrainer();
        lingoTrainer.status = GameStatus.IN_PROGRESS;
        lingoTrainer.rounds = new ArrayList<>();
        lingoTrainer.rounds.add(new Round(solution));
        return lingoTrainer;
    }
```

De startGame methode roept de constructor van Round aan.

Als we de volgende unittest schrijven:

```java
  @Test
        @DisplayName("startGame zet status IN_PROGRESS en start met één ronde")
        void startGame_setsInitialState() {
            LingoTrainer lingoTrainer = LingoTrainer.startGame(FIVE_LETTER_ATTEMPT);

            assertEquals(GameStatus.IN_PROGRESS, lingoTrainer.getStatus());
            assertEquals(1, lingoTrainer.getRoundNumber());
            assertEquals(0, lingoTrainer.getAttemptCount());
            assertEquals("", lingoTrainer.getSolution());
        }
```

Dan testen we de LingoTrainer in strikte zin niet in isolatie. (Wat in dit geval prima is.)

### Integratietesten

Zelfs met 100% coverage van unittesten, zijn we er echter nog niet zeker van dat alles werkt zoals gespecificeerd. Er zijn drie zaken waar we ons qua verificatie functionaliteit zorgen over kunnen maken:

1. Werken de units, layers en components binnen het systeem correct met elkaar samen?

2. Werkt het systeem correct samen met de andere systemen in ons platform, zoals persistentie?

3. Werkt het systeem correct samen met gebruikte libraries en frameworks?
   
   Alle drie de vragen zien op de integratie van onderdelen: integreren de units wel met elkaar en integreert onze code wel met de omgeving waarbinnen deze wordt geplaatst? Hoewel het geen algemeen bekende termen zijn, kunnen we het soort tests die zien op de eerste vraag interne integratietests noemen. Het gaat om integratie binnen ons systeem. Het soort tests die zien op de tweede en derde vragen kunnen we dan externe integratietests noemen, deze zien op de integratie van ons systeem binnen een groter geheel. Beide soorten zien op integratie, maar het doel of de richting van deze integratie is steeds verschillend.

## Workshop: integratietesten

### Service integratie test

Een integratietest ziet ofwel op de integratie van units, lagen en componenten, ofwel op de integratie met gebruikte dependencies of andere systemen. Bij een Spring integratietest wordt het framework (inclusief dependency injection) ingeladen. We kunnen testen vanaf de servicelaag: 

![Workshop-Integratie-Testen-Spring-service-integratie.png](Workshop-Integratie-Testen-Spring-service-integratie.png)

We gaan een service integratie testen schrijven op de LingoService. 

Alles wat binnen de rode rechthoek valt, zal binnen onze test een echte instantie gebruiken. Alles daarbuiten een mock.

Om een test te maken die gebruik maakt van het Spring framework kunnen we een @SpringBootTest maken door onze testklasse daarmee te annoteren. Deze tests zorgen ervoor dat Spring eerst de applicatie, inclusief configuratie en beans inlaadt. In een @SpringBootTest kunnen we onze system under test uit de dependency injection container halen door een attribute in de test aan te maken en deze met @Autowired te annoteren. 

#### Stap A: de dependency injection container laden en service injecteren

1. Maak in de juiste folder een Test klasse aan die je `LingoServiceIntegrationTest `noemt.

2. Annoteer deze met `@SpringBootTest`

3. Autowire de LingoService

```java
@SpringBootTest
class LingoServiceIntegrationTest {

    @Autowired
    private LingoService lingoService;

}
```

4. Voeg de volgende test toe:

```java
 @Test
    void startNewGame() {
        lingoService.startNewGame();
    }
```

5. Run `docker-compose up` en run dan de startNewGame test. 

Deze test runt in een error. Waar komt dat door?

Bekijk de volgende bestanden om deze vraag te beantwoorden:

`src/main/resources/application.properties`

`src/test/resources/application.properties`

`src/test/resources/application-ci.properties`

en:

`docker-compose.yml`

`database/mount/01-init.sql`

`database/mount/lingo_words.sql`

*Als je er niet uitkomt: we beantwoorden deze vraag ook in het volgende stuk.*

#### Deel 1: Service Integration test met testinfrastructuur

Wanneer we een service-integratietest schrijven, willen we vooral testen of de servicelaag correct samenwerkt met haar directe afhankelijkheden en of Spring de configuratie goed heeft opgezet. Het doel is meestal om de integratie tussen lagen te controleren — niet om de volledige database-infrastructuur te valideren.

Het gebruik van een echte database maakt zulke tests aanzienlijk trager en gevoeliger voor bijwerkingen. Data kan blijven bestaan tussen tests, waardoor tests elkaar beïnvloeden. Daarnaast kunnen configuratie- of verbindingsproblemen ervoor zorgen dat tests falen om redenen die niets met de servicelogica te maken hebben.

Daarom kiezen we er in service-integratietesten vaak voor om de database te vervangen door een test database, een in-memory oplossing of een test double. Zo behouden we controle, snelheid en voorspelbaarheid, terwijl we nog steeds de integratie op servicelaagniveau testen.

![Workshop-Integratie-Testen-Spring-service-integratie-test-infra.png](C:\Users\annet.boog\semester4\kennisbank.wiki\Workshop-Integratie-Testen-Spring-service-integratie-test-infra.png)

Onze Lingo voorbeeldcodebase bevat drie verschillende soorten testdatabases:

1. Iedere developer draait lokaal een eigen, geisoleerde testdatabase. Dit voorkomt dat verschillende tests van verschillende teamleden met elkaar conflicteren en de database op bijvoorbeeld de testomgeving een rotzooi wordt. We noemen dit ook wel een *database sandbox*.

2. Als we docker-compose draaien, dan worden er twee databases aangemaakt. 

Bekijk nog een keer `docker-compose.yml`:

```yml
  db:
    image: postgres
    ports:
      # This means you can connect to 'localhost:15432' from your computer
      # and it will patch it through to the container-port 5432
      - "15432:5432""
    environment:
      - POSTGRES_USER=hu-s4-lingo-dbadmin
      - POSTGRES_PASSWORD=hu-s4-lingo-pwd
      - POSTGRES_DB=hu-s4-lingo
    volumes:
      # Mount SQL init files (portable across OSes)
      - "./database/mount/01-init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro"
      - "./database/mount/lingo_words.sql:/docker-entrypoint-initdb.d/lingo_words.sql:ro"
```

Deze maakt een docker container aan met daarin een datbase die `hu-s4-lingo` heet met een bijbehorende gebruiker.

Vervolgens roept hij init files aan. In `01-init`, maken we een testdatabase en bijbehorende gebruiker aan.

In `lingo_words` worden de woorden in de datbase geladen. Maar let op: dit gebeurt alleen voor de database `hu-s4-lingo` en niet voor de database `hu-s4-lingo-test` die onze integratietesten gebruiken.

3. De derde testdatabase die we kunnen gebruiken is de m2 in memory database. De configuratie daarvoor staat hier: `src/test/resources/application-ci.properties`. Als het goed is, heb je eerder gezien hoe je de test kan draaien op deze database en staat dit beschreven in je `README.md`.

De voordelen van het gebruiken van een in memory database is dat deze veel sneller is dan een echte databaseinstantie. Daarbij begin je met een in memory database altijd met een schone lei en kunnen we deze makkelijk (en vaak goedkoop) in de pipeline draaien.

> Je hebt nu al het antwoord op de vraag hierboven
> 
> Waarom werkte onze eerste test setup niet?

> Merk ook op dat geen van de drie gegeven opties geschikt zijn om te gebruiken als productie setup. Voor iedere omgeving waar we deze applicatie willen draaien, voegen we een aparte application.properties toe.

We kunnen twee dingen doen om onze testsetup te fixen:

1. We kunnen de testdata toevoegen aan de database waarmee we testen.

2. We kunnen een mock gebruiken voor de WordService.

Voor welke optie zou jij kiezen en waarom? 

Omdat het ons doel is om het Lingo component te testen en niet het Word component, kiezen we ervoor om de WordService te mocken.

#### Stap B: De WordService mocken

In plaats van een implementatie te injecteren, kunnen we ook een mock injecteren in de testcontext die we hebben opgezet. Dat doe je met de `MockitoBean` annotatie.

Voeg dit toe aan je LingoServiceIntegrationTest:

```java
 @MockitoBean
    private WordService wordService;
```

Als we deze mock configureren, zouden we geen exception meer moeten krijgen:

```java
@Test
    void startNewGame() {
        // arrange
        when(wordService.provideRandomWord(anyInt())).thenReturn("woord");

        // act
        lingoService.startNewGame();
    }
```

#### Stap C: Assertions toevoegen

Onze test heeft nog geen assertions. Welke van de volgende stappen hebben we (indirect) al gevalideert en welke zouden we willen verifieren in de integratietest?

- `WordService` wordt aangeroepen

- Een nieuwe `LingoTrainer` wordt aangemaakt

- De repository slaat die trainer op

- Er wordt een `Progress` teruggegeven 

In deze test willen we valideren of het nieuwe spel daadwerkelijk wordt opgeslagen in de database. Om dat te checken, moeten we de repository kunnen gebruiken binnen de test. We kunnen deze te pakken krijgen door hem ook te injecteren:

```java
   @Autowired
    private GameRepository gameRepository;
```

*Merk op dat we hier inconsisten zijn geweest met de naamgeving. Mooier was als de repository: LingoTrainerRepository had geheten.*

Vervolgens kunnen we deze gebruiken in onze test:

```java
 @Test
    void startNewGame() {
        // arrange
        when(wordService.provideRandomWord(anyInt())).thenReturn("woord");

        // act
        Progress progress = lingoService.startNewGame();

        // assert
       assertTrue(gameRepository.findById(progress.gameId()).isPresent());

    }
```

Met deze test verifieren we zowel dat onze service een *Progress* teruggeeft als dat deze is opgeslagen in de database.

**Vraag 1:** Als we dit zo laten staan, overschrijden we een FIRST principe. Welke en waarom?

#### Stap D: Testdata opruimen en lifecycles

In onze huidige integratietest slaan we daadwerkelijk een spel op in de database. We controleren vervolgens of dit spel kan worden teruggevonden via de repository. Daarmee testen we correct of de servicelaag en de datalaag samenwerken — precies wat we willen in een service-integratietest.

Er ontstaat echter een nieuw probleem: de test laat data achter in de database. Als meerdere tests dit doen, kunnen ze elkaar gaan beïnvloeden. Een volgende test kan bijvoorbeeld onverwacht extra records aantreffen, of een ID tegenkomen dat al bestaat. Tests worden dan volgorde-afhankelijk en minder betrouwbaar. Daarmee schenden we een belangrijk principe van goede tests: ze moeten onafhankelijk en herhaalbaar zijn.

Om dit te voorkomen moeten we zorgen dat iedere test in een gecontroleerde toestand start én eindigt. Dat kunnen we doen met behulp van het lifecycle-pattern in JUnit.

Een lifecycle beschrijft wat er vóór en na een test moet gebeuren. JUnit biedt hiervoor vaste annotaties zoals `@BeforeEach` en `@AfterEach`. Met name `@AfterEach` is hier relevant: deze methode wordt automatisch uitgevoerd nadat een test klaar is. We kunnen daarin expliciet de database opschonen.

In onze testklasse kunnen we bijvoorbeeld het volgende toevoegen:

```java
@AfterEach
void cleanup() {
    gameRepository.deleteAll();
}
```

Na elke test wordt nu de database geleegd. Daardoor begint elke nieuwe test weer met een schone toestand. Dit maakt de tests voorspelbaar en onafhankelijk van elkaar.

Het gebruik van zulke lifecycle-methodes noemen we een testpattern, omdat het een terugkerende, bewuste structuur is om tests beheersbaar te houden. We scheiden expliciet de fasen van een test: eerst de setup, dan het gedrag dat we willen testen, en tenslotte het opruimen. Door die structuur consequent toe te passen voorkomen we verborgen afhankelijkheden en grillig testgedrag.

#### Lifecycles als testpattern

Het gebruik van `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll` noemen we het **Lifecycle Pattern** in testen.

Een lifecycle definieert:

> Welke setup en cleanup hoort bij elke test?

JUnit biedt hiervoor vaste hooks:

@BeforeEach   // draait vóór elke test  
@AfterEach    // draait na elke test  
@BeforeAll    // draait één keer vóór alle tests  
@AfterAll     // draait één keer na alle tests

Dit is een testpattern, omdat het een terugkerende structuur is om tests:

- voorspelbaar

- onafhankelijk

- onderhoudbaar

te maken.

**Vraag 2:** Waarom zou je eerder voor `@BeforeEach` kiezen dan voor `@BeforeAll` met het oog op FIRST?

#### StartNewRound() Testen

Doorloop nu zelf de volgende stappen om de `startNewRound()` methode te testen:

Voor `startNewRound(gameId)` moet er al een spel bestaan. De service zoekt namelijk eerst:

```java
public Progress startNewRound(long gameId) {
        // we moeten een LingoTrainer in de database hebben
        // De eerste ronde moet gewonnen zijn
        LingoTrainer lingoTrainer = gameRepository.findById(gameId).orElseThrow(() -> new GameNotFoundException(gameId));
        String solution = wordService.provideRandomWord(lingoTrainer.getWordLengthForNextRound());
        lingoTrainer.startNewRound(solution);

        return mapToProgress(lingoTrainer);
    }
```

Je test moet in de *arrange*-fase een `LingoTrainer` opslaan in de database, met een toestand waarin “een volgende ronde starten” mogelijk is.

##### Stap 1 — Bepaal welke toestand “correct” is

Lees eerst `LingoTrainer.startNewRound(solution)` en kijk welke precondities daar impliciet of expliciet gelden. Denk aan vragen als:

- Moet de trainer al een bestaande ronde hebben?

- Moet de status `IN_PROGRESS` zijn?

- Moet er al een `solution` bestaan voor de huidige ronde?

- Wordt `getWordLengthForNextRound()` gebaseerd op bestaande rondes/attempts?

Kortom: je wil een trainer opslaan die voldoet aan de regels die je domeinmodel afdwingt.

##### Stap 2 — Maak de trainer op een domein-veilige manier aan

Probeer de trainer niet “handmatig half” te construeren met setters of losse velden, maar gebruik bij voorkeur een factory/constructor zoals jullie ook bij unit tests doen. In jullie workshop stond bijvoorbeeld iets als:

- `LingoTrainer.startGame("woord")`

- of een andere startmethode waarmee je zeker weet dat alle invarianten kloppen.

Het doel is: **geen testdata maken die in productie nooit kan bestaan**.

##### Stap 3 — Sla de trainer op met de repository

Als je een geldige trainer hebt, sla je hem op via `gameRepository.save(...)`. Daarna heb je een ID dat je in `startNewRound(id)` kunt gebruiken.

Belangrijk: doe dit in je arrange-fase en lees daarna eventueel terug met `findById` om te checken dat hij echt persistent is.

##### Stap 4 — Stub de WordService (zoals eerder)

Net als bij `startNewGame()` wil je hier meestal niet afhankelijk zijn van “echte” woorden uit de DB. Dus mock `wordService.provideRandomWord(...)` zodat jouw test altijd dezelfde solution krijgt en voorspelbaar blijft.

##### Stap 5 — Assert op effect (niet alleen “geen exception”)

Bedenk wat `startNewRound` moet opleveren of veranderen. Bijvoorbeeld:

- er is een extra ronde toegevoegd

- de status blijft correct

- progress bevat de nieuwe ronde/nieuwe attempt count/andere verwachte waarden

Kies één of twee assertions die de kern van het gedrag aantonen.

#### Schijf nu zelf een test voor de guess methode.

---

### Deel 2: Controller integratie test

In een `@SpringBootTest` kunnen we ook HTTP simuleren, zodat we vanaf de controller kunnen testen alsof we HTTP gebruiken. Hiervoor gebruiken we MockMvc. Zie als voorbeeld de controller test van de words component. 

```java
@SpringBootTest
@AutoConfigureMockMvc
class WordControllerIntegrationTest {
    // Define test fixtures to be inserted before and deleted after each test
    // See: @BeforeEach and @AfterEach
    private static final String RANDOM_WORD_5 = "groep";
    private static final String RANDOM_WORD_6 = "school";
    private static final String RANDOM_WORD_7 = "student";

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private WordRepository repository;

    @Test
    @DisplayName("only supports 5, 6 and 7 letter words")
    void notSupportedWordLength() throws Exception {
        RequestBuilder request = MockMvcRequestBuilders
                .get("/words/random")
                .param("length", "8");

        mockMvc.perform(request)
                .andExpect(status().isBadRequest());
    }
```

- MockMvc moet klaargezet worden voor onze test, annoteer de testklasse met `@AutoConfigureMockMvc`.

- MockMvc kan je als dependency laten injecteren via property injection:
  `@Autowired
  private MockMvc mockMvc;`
  
  Vervolgens kan je de *MockMvcRequestBuilder* gebruiken om een request op te bouwen. Deze request kan je aan meegeven aan de perform-methode: `mockMvc.perform(request)`. Daar kan je vervolgens rechtstreeks matchen op eigenschappen om assertions op uit te voeren:

```java
mockMvc.perform(request)
        .andExpect(status().isOk())
```

  De `status()` is hier een static import van MockMvcResultMatchers. 

  Matchers richten de focus op een bepaalde eigenschap van je response. Daar kan je vervolgens een assertion op doen. Te importeren met:
  `import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;`

  Natuurlijk willen we meer dan alleen de statuscode verifiëren. Daar zijn weer andere result matchers voor, bijvoorbeeld: 
  •    `content()`: match op de gehele response body
  •    `jsonPath()`: match op een bepaalde path binnen de response body JSON 

  Zie voor een voorbeeld: https://mkyong.com/spring-boot/spring-test-how-to-test-a-json-array-in-jsonpath/ 
  •    `cookie()`: match op een specifieke response cookie
  •    `header()`: match op een specfieke response header

  **Opdracht:** Schrijf met `@SpringBootTest` een controller integration test voor ten minste de volgende functionaliteiten: 
  •    Starten van een nieuwe ronde
  •    Je kan geen nieuwe ronde starten als er nog een ronde gaande is
