# Criteria beroepsproducten – S4

Dit document beschrijft de kwaliteitscriteria per beroepsproduct.  
De criteria worden gebruikt door studenten én beoordelaars.

---

## 1. De codebase

### ORM (JPA / Hibernate)

#### Entity-definitie

- Elke entity is expliciet gemarkeerd met `@Entity`
- Elke entity heeft exact één veld met `@Id`
- ID-generatie (`@GeneratedValue`) is bewust gekozen en consistent toegepast
- Entities hebben een lege (protected) constructor voor JPA
- Velden die niet persistent zijn, zijn gemarkeerd met `@Transient`

#### Relaties & mapping

- Relaties (`@OneToMany`, `@ManyToOne`, etc.) zijn bewust gekozen
- `@JoinColumn` wordt expliciet gebruikt waar een foreign key logisch is
- Bidirectionele relaties worden vermeden tenzij noodzakelijk
- `mappedBy` is correct toegepast
- Cascades zijn bewust gekozen en niet standaard `ALL`
- Collecties zijn bij voorkeur `List` of `Set`, afhankelijk van semantiek

#### Enums & value types

- Value objects worden niet onnodig als entity gemodelleerd
- Enums worden opgeslagen met `@Enumerated(EnumType.STRING)`
- `EnumType.ORDINAL` wordt vermeden tenzij beargumenteerd
- Voor complexe attributen is bewust gekozen tussen:
  - `@ElementCollection`
  - `AttributeConverter`
  - aparte entity

#### Repositories

- Repositories extenden `JpaRepository`
- Bevatten geen businesslogica
- Custom queries zijn duidelijk benoemd
- Geen onnodige `save()` bij updates
- Alleen gebruikt voor ophalen en opslaan

#### Transacties

- Wijzigingen gebeuren binnen een `@Transactional` context
- Er wordt vertrouwd op dirty checking
- Transacties zijn logisch afgebakend
- Geen database-logica in controllers

---

### REST API

- URL beschrijft een resource
- HTTP-method past bij de actie
- Statuscode klopt met het resultaat
- Path, query en body correct gebruikt
- API is stateless
- Responses zijn begrijpelijk en voorspelbaar

---

### Creational Design Patterns

#### Creational Patterns

##### Singleton

- Constructor is expliciet private
- Bevat een statische instantie van zichzelf
- Heeft een `getInstance()`-methode
- Wordt aantoonbaar gebruikt
- Heeft duidelijke meerwaarde

##### Builder

- Heeft duidelijke meerwaarde bij complexe constructie of optionele parameters
- De constructor van het product is niet public, zodat objecten bewust via de builder worden opgebouwd
- Er is een builder-klasse
- De builder heeft methoden voor de waarden die nodig zijn om het product op te bouwen.
- Builder-methoden ondersteunen leesbare, stapsgewijze opbouw en returnen de builder zelf
- De builder maakt het mogelijk om verschillende varianten van hetzelfde product te bouwen.
- `build()` levert een geldig eindproduct op of faalt expliciet bij een ongeldige toestand
- De builder bewaakt verplichte velden en andere belangrijke voorwaarden
- Het product is bij voorkeur immutable

##### Factory Method

- Heeft duidelijke meerwaarde
- Er is een interface of abstracte klasse voor de te maken objecten gespecificeerd
- Elke implementatie van de interface of abstracte klasse vertegenwoordigt een specifiek type object
- Alle subklassen hebben hun eigen implementatie van methoden uit de interface of abstracte klasse
- De factory returned de juiste soort klasse op basis van de meegegeven types
- De methode verbergt de complexiteit van objectcreatie
- Wordt gebruikt in de codebase

### Structural Design Patterns

##### Decorator

- Alle implementaties delen dezelfde interface
- Decorators hebben een referentie naar een decoratee
- Hebben een duidelijk afgebakende verantwoordelijkheid
- Worden gebruikt in de codebase
- Hebben aantoonbare meerwaarde

#### Behavioral Patterns

- Adapter is een interface die de gewenste functionaliteit definieert
- Adapterklasse implementeert deze interface en bevat een instantie van de adaptee
- Adapter vertaalt de interface van de adaptee naar de gewenste interface
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

#### Facade

- Er is een complex subsysteem met meerdere klassen
- Facade biedt een eenvoudige interface voor het subsysteem
- Facade verbergt de complexiteit van het subsysteem
- Buiten de facade wordt enkel de facade gebruikt, er is geen directe link naar de subsystemen binnen de facade
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

#### Gateway

- Er is een externe service of systeem waarmee gecommuniceerd moet worden
- Gateway biedt een interface voor communicatie met deze externe service
- Gateway verbergt de details van de communicatie (bijv. HTTP, database)
- Alleen de gateway wordt gebruikt om te communiceren met de externe service
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

#### DTO

- DTO’s zijn duidelijk gemarkeerd (bijv. met `DTO` suffix, of een aparte folder)
- DTO’s bevatten alleen data, geen gedrag
- DTO’s worden gebruikt voor communicatie tussen lagen (bijv. controller ↔ service)
- DTO’s worden niet onnodig gebruikt (bijv. niet voor interne service-communicatie)
- DTO’s bevatten alleen relevante velden voor hun specifieke use case
- DTO’s zijn immutable
- Worden gebruikt in de codebase
- Hebben duidelijke meerwaarde

### Behavioral Design Patterns

#### Observer

- Er is een subject dat een lijst van observers bijhoudt
- Observers kunnen zich registreren en afmelden bij het subject
- Wanneer het subject verandert, worden alle geregistreerde observers op de hoogte gebracht
- Observers reageren op notificaties van het subject
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

#### Template Method

- Er is een abstracte klasse met een template method die het algoritme definieert
- De template method voert een gespecificeerd stappenplan/algoritme uit gedefinieerd in een opvolging van abstracte of concrete methoden
- Subklassen overschrijven specifieke stappen uit dit stappenplan waar nodig
- Er zijn minstens twee concrete implementaties van de Template pattern
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

#### State

- Er is een contextklasse die zijn gedrag verandert op basis van zijn interne staat
- Er zijn verschillende state-klassen die een specifieke staat van de context vertegenwoordigen
- Elke state-klasse implementeert een gemeenschappelijke interface die de acties definieert die kunnen worden uitgevoerd
- De contextklasse kan van state veranderen
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

#### Strategy

- Er wordt gebruik gemaakt van een interface met beschrijvende naam
- Elke concrete strategie implementeert deze interface
- Contextklasse gebruikt een strategie-object om algoritmen uit te voeren
- Wordt gebruikt in de codebase
- Heeft duidelijke meerwaarde

---

### Testen

#### Gherkin

- Alle relevante testpaden zijn afgedekt
- Niet alleen de happy flow
- Gebruik meerdere scenario’s per feature
- Rekening houden met grenswaarden
- Gebruik `Scenario Outline` en parameters
- Leesbaar voor niet-techneuten
- Goede ordegrootte
- Correct gebruik van:
  - Given
  - When
  - Then
- executable specification

### Unit testen

**Testontwerp (inhoudelijk)**

- **Volledige paddekking in gedrag:** happy path, alternatieve paden en foutpaden zijn expliciet getest.

- **Equivalentieklassen & grenswaarden zijn zichtbaar gebruikt:** je laat (bijv. in een klein tabelletje) zien welke
  klassen je hebt gekozen en welke grenswaarden je test (net binnen/net buiten).

- **Geen “over-testen”:** je test niet “alle waarden”, maar de **unieke gedragingen**.

**Testkwaliteit (technisch)**

- Elke test volgt **Arrange–Act–Assert (Hoare/3A’s)** en is klein en doelgericht.

- Tests voldoen aantoonbaar aan **FIRSTT** (snel, geïsoleerd, herhaalbaar, self-validating, timely).

- Je vermijdt duidelijke **test smells** (obscure tests, conditionele testlogica, assertion roulette, flaky tests).

- Mocks zijn correct en bewust gebruikt.

**Professionele werkwijze**

- Werk is gekoppeld aan een **issue/story** en traceerbaar via **commits + PR**.

- Je toont **feedback & verbetering**: wat was de feedback, wat heb je aangepast, en wat heb je geleerd.

- Als jullie coverage checks hebben: je toont dat je wijziging de **coverage niet verlaagt**.

## End to endtesten

- test gebruikersgedrag

- volgt FIRST

- gebruikt Page Object Model

- gebruikt stabiele selectors

- is klein en gericht

- is leesbaar

- werkt in CI

- is betrouwbaar

- kan cross-browser draaien

---

## 2. Architectuur

### Documentatie

- Gestructureerd, denk aan
  
  - voorblad
  
  - inhoudsopgave
  
  - inleiding
  
  - aanleiding / danwel referentie naar waar de aanleiding te vinden is
  
  - (architecturally significant) nonfunctional requirements
    
    - Kwaliteitsattribuutscenario van de ISO 25010 uitgewerkt adhv Source, Stimulus, Environment, Artifact,
      Response, Response Measure
    
    - Rationale
    
    - Voor welke stakeholder
  
  - architectuur overview
    
    - context
    
    - goals & constraints
    
    - key design principles
    
    - high level architecture
  
  - architectural views
    
    - logical (modules / componenten)
    
    - development (class)
    
    - process (sequence)
    
    - physical / deployment -> Hier valt je CI/CD strategie onder
    
    - data
  
  - Technical debt

- Formeel taalgebruik

- Gezonde afwisseling tussen diagrammen en begeleidende tekst

- Hoofdstukken en paragrafen worden ingeleid met wat tekst

- Bevat geen inhoud over ontwikkelproces (SCRUM-zaken) of teamleden

- Je documentatie bevat heldere en gestructureerde argumentatie:
  
  - Kenmerken van sterke argumentatie:
    
    - Het standpunt is helder geformuleerd.
    
    - De argumenten zijn feitelijk en relevant: er worden feiten gebruikt, je verwijst naar bronnen en concrete
      voorbeelden.
    
    - Je gebruikt signaalwoorden om de structuur aan te geven denk aan: zoals, want, dus, omdat.
    
    - Je anticipeert een tegenargument en weerlegt deze.
  
  - Opbouw:
    
    - Inleiding: Je begint met een korte introductie en je standpunt.
    
    - Kern: je geeft de argumenten voor je standpunt
    
    - Slot: je komt tot de conclusie en geeft indien nodig een korte samenvatting. Dit is alleen nodig bij een
      langer stuk.

### UML (algemeen)

- Goede scope
- Niet te veel, niet te weinig
- Voorzien van context
- Biedt meerwaarde
- Documenteert niet-triviale stukken
- Netjes gepresenteerd
- Goede uitlijning
- Weinig overlappende pijlen

### Klasse diagram

#### Domeinbegrip & probleemfocus

- Klassen representeren concepten uit het business domein
- Domeintermen zijn consequent gebruikt
- Naamgeving sluit aan bij de taal van stakeholders (ubiquitous language)

#### Centrale domeinentiteit & structuur

- Er is één duidelijk centraal domeinobject (aggregate root)
- Dit object vormt het toegangspunt tot het domein
- Het bewaakt de consistentie van het model
- De structuur van het model maakt hiërarchie duidelijk
- Ondersteunende objecten zijn logisch gegroepeerd
- De keuze voor het centrale object is te onderbouwen

#### Rijk gedrag (geen anemisch domein)

- Domeinobjecten bevatten gedrag
- Business rules zijn gemodelleerd als methoden
- Business logica bevindt zich in het domein
- Het model voorkomt een anemisch domein
- Klassen bevatten meer dan alleen data en getters/setters
- Vermijdt setters

#### Verantwoordelijkheden & Single Responsibility

- Elke klasse heeft één duidelijke verantwoordelijkheid
- Taken zijn niet overlappend
- Klassen zijn begrijpelijk en in één zin te beschrijven
- Verantwoordelijkheden zijn goed verdeeld

#### Encapsulatie & object-oriented kwaliteit

- Attributen zijn afgeschermd
- Directe externe manipulatie is niet mogelijk
- Objecten bewaken hun eigen invarianten
- Ongeldige toestanden worden voorkomen
- Samenwerking verloopt via gedrag
- Objecten communiceren via methoden
- Encapsulatie en informatieverberging zijn toegepast

#### Relaties & samenhang

- Relaties tussen klassen zijn expliciet gemodelleerd
- In het domeinmodel zijn de juiste relatievormen zijn gekozen.
- Multipliciteiten zijn correct weergegeven
- Ze ondersteunen de domeinregels

#### Value objects & enums

- Waarden zonder eigen identiteit zijn gemodelleerd als value object of enum
- Value objects dragen betekenis
- Domeinregels worden expliciet gemaakt
- Primitieve types worden beperkt gebruikt
  - Alleen waar dit logisch is
- Waarden zijn conceptueel immutable

#### Consistentie & eenvoud

- Naamgeving is consistent
- Geen dubbele of overlappende concepten
- Elke klasse heeft een duidelijke reden om te bestaan
- Het model is overzichtelijk
- Geen onnodige complexiteit

#### Toekomstbestendigheid & uitbreidbaarheid

- Het model is uitbreidbaar zonder grote herstructurering
- Nieuwe regels passen logisch binnen bestaande objecten
- Logica is niet verspreid
- Wijzigingen blijven lokaal

#### Onafhankelijkheid van infrastructuur

- Het domeinmodel is framework-onafhankelijk
- Geen Spring-, JPA- of HTTP-concerns
- Het model is los te begrijpen
- Onafhankelijk van technische implementaties
- Technische details zijn gescheiden van domeinlogica

---

## 3. Visie / scope, Scrum Artefacts en Scrum Events

### Teamcontract

- Afspraken zijn concreet en duidelijk
- Gedrag is toetsbaar
- Beschrijft gedrag, geen intenties of gevoelens
- Bruikbaar bij conflicten
- Gezamenlijk opgesteld
- Regelmatig geëvalueerd
- Past bij vak, team en context

### Interview met opdrachtgever

- Voorbereid:
  
  - er is een structuur
  
  - je let op professionele houding en uitstrailing (kleding, teamopstelling)
  
  - taakverdeling

- Bevat vragen over:
  
  - zowel functionals en non-functionals
  
  - technische randvoorwaarden
  
  - projectrandvoorwaarden
  
  - organisatorische context

- Heldere en volledige documentatie (denk aan notulen, bevestigingsmails, etc.)

### Stand-up

- Iedereen is actief betrokken en doet mee
- Efficient: geen langdradige discussies, grotere problemen worden na de standup verder opgepakt
- Er is structuur in de standup
- positieve, bemoedigende sfeer. Teamleden nemen verantwoordelijkheid, communiceren helder en maken belemmeringen
  bespreekbaar.
- De stand-up is aantoonbaar gericht op voortgang richting het Sprintdoel en niet enkel op individuele statusupdates.

### User stories

Voldoen aan INVEST

### Refinement meeting

| Kwaliteitscriterium                                                              | Omschrijving                                                                                                                                                                                              |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Voorbereid                                                                       | Een goede refinement is voorbereid. Denk aan een vooropgestelde agenda, iedereen neemt vantevoren de items door om zo effectiever de refinement in te gaan                                                |
| Inhoudelijke discussies                                                          | Er wordt inhoudelijk op het specifieke item gediscussieerd. Randzaken worden wel onthouden / geadministreerd, maar niet inhoudelijk bediscussieerd                                                        |
| Getimeboxt                                                                       | Een refinement mag niet te lang duren                                                                                                                                                                     |
| Uitkomst zijn items danwel DOR, danwel expliciet geparkeerd met duidelijk nawerk | Besproken items zijn danwel klaar om op te pakken (en dus gepokerd), anderzijds kan de conclusie zijn dat een item nog niet duidelijk genoeg is, in welk geval deze nog verder uitgewerkt dient te worden |

### Retro

| Kwaliteitscriterium     | Omschrijving                                                                        |
| ----------------------- | ----------------------------------------------------------------------------------- |
| Kleine, haalbare acties | Verbeterpunten zijn realistisch en uitvoerbaar in de volgende sprint, ze zijn SMART |
| Zichtbare opvolging     | Er is aantoonbaar iets gedaan met de verbeteracties                                 |
| Interessante vorm       | Er is een interessante / nuttige vorm gekozen                                       |

### Review

| Kwaliteitscriterium                 | Omschrijving                                                                      |
| ----------------------------------- | --------------------------------------------------------------------------------- |
| Werkend increment                   | Er wordt echt werkende functionaliteit getoond, geen mock‑ups                     |
| Duidelijke koppeling met sprintdoel | Het team toont dat het sprintdoel aantoonbaar is behaald of bespreekt waarom niet |
| Actieve interactie met stakeholders | Feedback wordt actief opgehaald en besproken                                      |
| Transparantie                       | Zowel successen als beperkingen worden eerlijk benoemd                            |
| Impact op de backlog                | Het team laat zien wat er wordt aangepast naar aanleiding van feedback            |

---

## 4. Overdrachts- en intake documenten

*(Geen expliciete criteria vastgesteld)*

---

## 5. Challenges, opdrachten en kennispresentaties

*(Geen expliciete criteria vastgesteld)*

---

## 6. Pipeline: build, deployment en quality checks

### CI Strategie

| Kwaliteitscriterium                 | Omschrijving                                                                                                                                                          |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Duidelijke keuze pipeline-structuur | Er is expliciet gekozen voor één gezamenlijke pipeline of aparte pipelines voor frontend en backend. Deze keuze is consequent doorgevoerd in het document.            |
| Onderbouwde argumentatie            | De gemaakte keuze(s) zijn onderbouwd met minimaal 2 inhoudelijke argumenten die passen bij jullie project. Er is minimaal één trade-off benoemd (voordeel én nadeel). |
| Heldere CI-triggers                 | Er is concreet beschreven bij welke gebeurtenissen CI draait (bijv. push, PR, merge naar main). Het is duidelijk waarom dit past binnen GitHub Flow.                  |
| Bescherming en feedbackmoment       | Het document maakt duidelijk wat jullie willen beschermen (bijv. main), wanneer feedback moet komen en wanneer feedback te laat is.                                   |
| Concreet en implementeerbaar        | De beschrijving is zo concreet dat iemand anders de pipeline kan bouwen: het is duidelijk welke checks draaien en wat er gebeurt als een stap faalt.                  |
| Professioneel en onderhoudbaar      | Het document staat op een logische plek in de repository, is makkelijk vindbaar en wordt gedurende het semester bijgewerkt bij wijzigingen.                           |

---

## 7. Portflow & portfolio

### Activiteiten & bewijs

- Elke sprint elke soort activiteit bijgewerkt (behalve teambuilding)
- Voor elk noemenswaardig portfolio-item een aparte activiteit

#### Bewijs

- Doorgaans vrije tekst
- Beschrijft beknopt wat gedaan is
- Bevat links naar relevante bronnen (GitHub)
- Links verwijzen direct naar relevante informatie
- Waar mogelijk naar specifieke commits

#### User story activiteiten

- Gelinkt aan de story in GitHub

#### Overige activiteiten

- Bestaande activiteit bijwerken met nieuwe bewijsversie

---

### Bewijsfeedback & leeruitkomsten

#### Bewijsfeedback

- Correct gekoppeld aan leeruitkomsten
- Dekt de leeruitkomst significant
- Beknopt maar beoordeelbaar
- Beschrijft wat geleerd is
- Bevat feedback vanuit meerdere perspectieven
- Eigen bewijsfeedback is gevalideerd

#### Leeruitkomst / feedback-overzicht

- Laat een pad van groei zien
- Bevat geen irrelevante data of one-liners

---

### Feedback

- Verwijst naar **specifiek gedrag, code, tekst of onderdeel**
  (bijv. methode, klasse, PR, test)
- Beschrijft **wat letterlijk te zien is**
- Maakt expliciet **wat het gevolg is** van wat je ziet
- Legt het effect uit voor **kwaliteit, onderhoudbaarheid, samenwerking of leerdoel**
- Is gekoppeld aan criteria
- *(Optioneel)* bevat een verbetervoorstel
