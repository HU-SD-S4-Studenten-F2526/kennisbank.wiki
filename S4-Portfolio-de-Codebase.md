# De Codebase

| Portfolio item                                                                             | LU1 Onderzoekend | LU2 Organiserend | LU3 Interactief | LU4 Lerend | LU5 Architectuur | LU6 Realiseren | LU7 DevOps | LU8 ISO |
| ------------------------------------------------------------------------------------------ | ---------------- | ---------------- | --------------- | ---------- | ---------------- | -------------- | ---------- | ------- |
| [1. Unit testen domein](#1-unittesten-domein)                                              |                  |                  |                 |            |                  | X              | X          |         |
| [2. Unittesten Service laag](#2-unittesten-service-laag)                                   |                  |                  |                 |            |                  | X              | X          |         |
| [3. Integratietesten Service en/of Controller](3-integratietesten-service-enof-controller) |                  |                  |                 |            |                  | X`             | X          |         |

## 

---

## 1. Unittesten domein

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je domeinlogica in de backend test met unit tests.

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie zijn gezamenlijk verantwoordelijk voor de kwaliteit van de codebase, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien. 

### Wat doe je

Je kiest een **story/issue** waarin domeinlogica wordt geïmplementeerd of aangepast.

Daarbij:

1. **Analyseer je de logica**
   
   - Welke beslissingen zitten er in de code?
   
   - Welke testpaden zijn er (happy path, alternatieve paden, foutpaden)?
   
   - Welke equivalentieklassen kun je onderscheiden?
   
   - Wat zijn de grenswaarden (net binnen/net buiten)?

2. **Ontwerp je je unit tests bewust**
   
   - Elk uniek pad wordt minimaal één keer getest.
   
   - Overgangen tussen paden worden getest via grenswaarden.
   
   - Je test niet alle mogelijke invoer, maar alle unieke gedragingen.

3. **Schrijf je kwalitatief sterke unit tests**
   
   - Tests volgen duidelijk **Arrange – Act – Assert (Hoare’s triple)**.
   
   - Tests voldoen aan **FIRSTT**:
     
     - Fast
     
     - Isolated
     
     - Repeatable
     
     - Self-validating
     
     - Timely (en voldoende grondig)
   
   - Testcode is simpel en leesbaar (geen “mini-applicatie” in je test).
   
   - Indien passend gebruik je parameterized tests of testtabellen.

4. **Werk je professioneel**
   
   - Je commit in kleine, logische stappen.
   
   - Je opent een PR.
   
   - Je vraagt gericht feedback.
   
   - Je verwerkt feedback zichtbaar.
   
   - Indien jullie automatische coverage-checks hebben: je toont aan dat jouw wijziging de coverage niet verlaagt.

### Wat is het resultaat

Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt -> linkje naar het project board

- je **commit(s)** en **pull request** -> link naar de PR

- de **unit tests** die je hebt geschreven/verbeterd -> link naar de commit

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan -> link naar PR

- (indien aanwezig) bewijs dat je wijziging de **(branch) coverage niet omlaag brengt**. -> link naar pipeline run met coveragecheck / screenshot

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

### Portfolio activiteit:

Story

### Inspiratie

http://xunitpatterns.com/

Quality Management les 3 en 4

[Kennisbank: Testpaden, Equivalentieklassen en grenswaarden](Testpaden-Equivalentieklassen-en-grenswaarden)

[Kennisbank: Line, branch en mutation coverage](Workshop-Line-Branch-Mutation-Coverage)

[Testing General Rules Through Property-Based Tests - A. Rothuis](https://www.arothuis.nl/posts/property-based-testing-rock-paper-scissors/)

### Kwaliteitscriteria (waaraan moet dit item voldoen)

**Testontwerp (inhoudelijk)**

- **Volledige paddekking in gedrag:** happy path, alternatieve paden en foutpaden zijn expliciet getest.

- Equivalentieklassen & grenswaarden zijn gebruikt

- **Geen “over-testen”:** je test niet “alle waarden”, maar de **unieke gedragingen**.

**Testkwaliteit (technisch)**

- Elke test volgt **Arrange–Act–Assert (Hoare/3A’s)** en is klein en doelgericht.

- Tests voldoen aantoonbaar aan **FIRSTT** (snel, geïsoleerd, herhaalbaar, self-validating, timely).

- Je vermijdt duidelijke **test smells** (obscure tests, conditionele testlogica, assertion roulette, flaky tests).

**Professionele werkwijze**

- Werk is gekoppeld aan een **issue/story** en traceerbaar via **commits + PR**.

- Je toont **feedback & verbetering**: wat was de feedback, wat heb je aangepast, en wat heb je geleerd.

- Als jullie coverage checks hebben: je toont dat je wijziging de **coverage niet verlaagt**.

---

## 2. Unittesten Service laag

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je de **service-laag in de backend** test met unit tests, in volledige isolatie van externe afhankelijkheden.

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie zijn gezamenlijk verantwoordelijk voor de kwaliteit van de codebase, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien.

### Wat doe je

Je kiest een **story/issue** waarin service-logica wordt geïmplementeerd of aangepast 

Je schrijft en ontwerpt je testen bewust zoals geleerd tijdens de workshop.

Bij service-tests betekent dat:

- Elke unieke gedragsvariant wordt getest.

- Elke exception-flow wordt getest.

- Interacties met mocks worden geverifieerd (`verify()`).

Je test:

- Dat de service de juiste dependency-methodes aanroept.

- Dat bij fouten de juiste exception wordt gegooid.

- Dat het teruggegeven object logisch en consistent is.

Je test niet:

- De interne logica van domeinobjecten (die hebben hun eigen tests).

- Frameworkgedrag (@Transactional, Spring, JPA).

- De database.

### Wat is het resultaat

Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt -> linkje naar het project board

- je **commit(s)** en **pull request** -> link naar de PR

- de **unit tests** die je hebt geschreven/verbeterd -> link naar de commit

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan -> link naar PR

- (indien aanwezig) bewijs dat je wijziging de **(branch) coverage niet omlaag brengt**. -> link naar pipeline run met coveragecheck / screenshot

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

### Portfolio activiteit:

Story

### Inspiratie

Les 5 Quality Management

--- 

### 3. Integratietesten Service en/of Controller

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je een **integratietest** hebt geschreven voor jullie eigen backend-project.

Dit mag zijn:

- een **service-integratietest** (service + domein, gemockte infrastructuur),

- een **controller-integratietest** met `@SpringBootTest` en `MockMvc`,

- of een combinatie van beide.

Je laat zien dat je bewust kiest welk integratieniveau je test en waarom.

### Wie werken er mee

Jijzelf en je projectteam.  
In dit item toon jij aan dat je begrijpt hoe integratietesten verschillen van unit tests en wanneer je welk type test inzet binnen jullie eigen architectuur.

### Wat doe je

Je kiest een story waarin meerdere lagen samenwerken (bijvoorbeeld: het uitvoeren van een belangrijke business-actie, het starten van een proces, foutafhandeling of statuswijziging).

Afhankelijk van je keuze:

#### Bij een service-integratietest:

- Je test de service als echte instantie.

- Je mockt repositories of externe afhankelijkheden.

- Je test zowel happy flow als foutscenario’s.

- Je verifieert interacties met afhankelijkheden.

Je test niet: database, JPA-configuratie of Spring-configuratie.

#### Bij een controller-integratietest:

- Je gebruikt `@SpringBootTest` en `@AutoConfigureMockMvc`.

- Je injecteert `MockMvc`.

- Je simuleert HTTP-requests met `MockMvcRequestBuilders`.

- Je controleert statuscodes én response-inhoud met matchers zoals:
  
  - `status()`
  
  - `jsonPath()`
  
  - `content()`
  
  - `header()` of `cookie()`

Je test realistisch gedrag via HTTP, zonder een externe client te gebruiken.

Minimaal toon je aan dat:

- Een geldige actie succesvol verloopt.

- Een ongeldige, niet-toegestane of foutieve situatie de juiste HTTP-status of exception oplevert.

Je maakt expliciet duidelijk wat deze integratietest toevoegt ten opzichte van je unit tests.

### Wat is het resultaat

Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt (link naar board)

- je **commit(s)** en **pull request** (link naar PR)

- de **integratietest(en)** die je hebt geschreven

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan

- (indien aanwezig) bewijs dat je wijziging de coverage niet verslechtert

Het moet voor een beoordelaar duidelijk zijn:

- Welk integratieniveau je test (service of controller).

- Waarom je daarvoor gekozen hebt.

- Welke samenwerking tussen lagen je hiermee valideert.

### Portfolio activiteit:

Story

### Inspiratie

Les 6 - Quality Management

[Workshop-Integratie-Testen-Spring](Workshop-Integratie-Testen-Spring)
