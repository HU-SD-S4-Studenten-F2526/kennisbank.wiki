# Integratie testen

Testen met verschillende reikwijdtes

In ons project werken we met een lagenarchitectuur. Dat betekent dat verantwoordelijkheden zijn verdeeld over verschillende lagen in de applicatie.

Globaal:

- **Presentatielaag** (controllers / REST)

- **Applicatielaag** (services, use cases)

- **Domeinlaag** (business rules)

- **Datalaag** (repositories / database)

- Externe componenten (database, Spring framework).



Unit tests

Wanneer je onderdelen van deze lagen unittest, test je ze in isolatie. Dat betekent dat je alleen het onderdeel test dat je wilt beoordelen — de *System Under Test* — en dat je alle samenwerkende klassen vervangt door test doubles (bijvoorbeeld mocks).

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

Vaak gebruik je binnen een unit test meerdere klassen. Dit noem je ook wel een **component test**. Je test in dit geval de samengang in functionaliteit, maar integreert niet met een framework of tussen services op verschillende lagen. Onze unit testen op het domein zullen vaak component testen zijn. Bekijk bijvoorbeeld de volgende code snippets:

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



Integratietesten

Zelfs met 100% coverage van unittesten, zijn we er echter nog niet zeker van dat alles werkt zoals gespecificeerd. Er zijn drie zaken waar we ons qua verificatie functionaliteit zorgen over kunnen maken:

1. Werken de units, layers en components binnen het systeem correct met elkaar samen?
2. Werkt het systeem correct samen met de andere systemen in ons platform, zoals persistentie?
3. Werkt het systeem correct samen met gebruikte libraries en frameworks?
   Alle drie de vragen zien op de integratie van onderdelen: integreren de units wel met elkaar en integreert onze code wel met de omgeving waarbinnen deze wordt geplaatst? Hoewel het geen algemeen bekende termen zijn, kunnen we het soort tests die zien op de eerste vraag interne integratietests noemen. Het gaat om integratie binnen ons systeem. Het soort tests die zien op de tweede en derde vragen kunnen we dan externe integratietests noemen, deze zien op de integratie van ons systeem binnen een groter geheel. Beide soorten zien op integratie, maar het doel of de richting van deze integratie is steeds verschillend.



Workshop: integratietesten met verschillende reikwijdte implementeren

Service integratie test
Een integratietest ziet ofwel op de integratie van units, lagen en componenten, ofwel op de integratie met gebruikte dependencies of andere systemen. Bij een Spring integratietest wordt het framework (inclusief dependency injection) ingeladen. We kunnen testen vanaf de servicelaag: 

![Workshop-Integratie-Testen-Spring-service-integratie.png](Workshop-Integratie-Testen-Spring-service-integratie.png)



We gaan een service integratie testen schrijven op de LingoService.

Om een test te maken die gebruik maakt van het Spring framework kunnen we een @SpringBootTest maken door onze testklasse daarmee te annoteren. Deze tests zorgen ervoor dat Spring eerst de applicatie, inclusief configuratie en beans inlaadt. In een @SpringBootTest kunnen we onze system under test uit de dependency injection container halen door een attribute in de test aan te maken en deze met @Autowired te annoteren. 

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



Service Integration test met testinfrastructuur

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








