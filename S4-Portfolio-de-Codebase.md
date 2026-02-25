# De Codebase

| Portfolio item                                | LU1 Onderzoekend | LU2 Organiserend | LU3 Interactief | LU4 Lerend | LU5 Architectuur | LU6 Realiseren | LU7 DevOps | LU8 ISO |
| --------------------------------------------- | ---------------- | ---------------- | --------------- | ---------- | ---------------- | -------------- | ---------- | ------- |
| [1. Unit testen domein](#1-unittesten-domein) |                  |                  |                 |            |                  | X              |            |         |
| 2. Unittesten Service laag                    |                  |                  |                 |            |                  | X              |            |         |

## 

---

## 1. Unittesten domein

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je domeinlogica in de backend test met unit tests. Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt,

- je **commit(s)** en **pull request**,

- de **unit tests** die je hebt geschreven/verbeterd,

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan,

- (indien aanwezig) bewijs dat je wijziging de **(branch) coverage niet omlaag brengt**.

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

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

### Wat is het resultaat:

Een professioneel uitgewerkte story met unit tests waarin:

- Alle relevante testpaden aantoonbaar zijn afgedekt.

- Equivalentieklassen en grenswaarden bewust zijn toegepast.

- Unit tests voldoen aan de kwaliteitscriteria uit de les.

- Feedback is verwerkt en je verbetering zichtbaar is.

- (Indien van toepassing) de coverage minimaal gelijk is gebleven.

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

- **Equivalentieklassen & grenswaarden zijn zichtbaar gebruikt:** je laat (bijv. in een klein tabelletje) zien welke klassen je hebt gekozen en welke grenswaarden je test (net binnen/net buiten).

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

## Unittesten Service laag

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je de **service-laag in de backend** test met unit tests, in volledige isolatie van externe afhankelijkheden.

Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt,

- je **commit(s)** en **pull request**,

- de **unit tests** die je hebt geschreven/verbeterd,

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan,

- (indien aanwezig) bewijs dat je wijziging de **(branch) coverage niet omlaag brengt**.

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie zijn gezamenlijk verantwoordelijk voor de kwaliteit van de codebase, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien.

### Wat doe je

Je kiest een **story/issue** waarin service-logica wordt geïmplementeerd of aangepast 

#### 1. Analyseer je de service-logica

Je kijkt niet alleen naar de code, maar naar het **gedrag van de methode**.

- Welke afhankelijkheden worden aangeroepen?

- Welke beslissingen zitten er in de code?

- Welke testpaden zijn er?
  
  - happy path
  
  - alternatieve paden
  
  - foutpaden (exceptions)

- Welke interacties moeten plaatsvinden met:
  
  - repository
  
  - andere services

#### 2. Ontwerp je je unit tests bewust

Bij service-tests betekent dat:

- Elke unieke gedragsvariant wordt getest.

- Elke exception-flow wordt getest.

- Interacties met mocks worden geverifieerd (`verify()`).

- Onnodige interacties worden uitgesloten (`verifyNoInteractions()` indien passend).

Belangrijk:

Je test:

- Dat de service de juiste dependency-methodes aanroept.

- Dat bij fouten de juiste exception wordt gegooid.

- Dat het teruggegeven object logisch en consistent is.

Je test niet:

- De interne logica van domeinobjecten (die hebben hun eigen tests).

- Frameworkgedrag (@Transactional, Spring, JPA).

- De database.

### Wat is het resultaat:

Een professioneel uitgewerkte story met service-unit-tests waarin:

- Alle relevante gedrags- en foutpaden aantoonbaar zijn afgedekt.

- Interacties met dependencies correct zijn getest.

- Mocks correct en bewust zijn gebruikt.

- Tests voldoen aan de kwaliteitscriteria uit de les.

- Feedback is verwerkt en je verbetering zichtbaar is.

- (Indien van toepassing) de coverage minimaal gelijk is gebleven.

### Portfolio activiteit:

Story

### Inspiratie

Les 5 Quality Management
