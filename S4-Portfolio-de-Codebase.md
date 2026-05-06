# De Codebase

| Portfolio item                                                                             | LU1 Onderzoekend | LU2 Organiserend | LU3 Interactief | LU4 Lerend | LU5 Architectuur | LU6 Realiseren | LU7 DevOps | LU8 ISO |
| ------------------------------------------------------------------------------------------ | ---------------- | ---------------- | --------------- | ---------- | ---------------- | -------------- | ---------- | ------- |
| [1. Unit testen domein](#1-unittesten-domein)                                              |                  |                  |                 |            |                  | X              | X          |         |
| [2. Unittesten Service laag](#2-unittesten-service-laag)                                   |                  |                  |                 |            |                  | X              | X          |         |
| [3. Integratietesten Service en/of Controller](3-integratietesten-service-enof-controller) |                  |                  |                 |            |                  | X`             | X          |         |
| [4. End to end testen](S4-Portfolio-de-Codebase#3-end-to-end-testen)                       |                  |                  |                 |            |                  | X              | X          |         |
| [5. Design patterns in de codebase](#5-design-patterns-in-de-codebase)                     |                  |                  |                 |            | X                | X              |            |         |
| [6. SOLID & ICE analyse van de codebase](#6-solid--ice-analyse-van-de-codebase)            | X                |                  | X               |            |                  | X              | X          |         |

## 

---

## 1. Unittesten domein

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je domeinlogica in de backend test met unit tests.

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie zijn gezamenlijk verantwoordelijk voor de kwaliteit van de codebase, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien. 

### Wat doe je

Je kiest een **story/issue** waarin domeinlogica wordt geïmplementeerd of aangepast.

Je houdt je aan de kwaliteitscriteria zoals geleerd in de les.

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

---

## 2. Unittesten Service laag

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je de **service-laag in de backend** test met unit tests, in volledige isolatie van externe afhankelijkheden.

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie zijn gezamenlijk verantwoordelijk voor de kwaliteit van de codebase, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien.

### Wat doe je

Je kiest een **story/issue** waarin service-logica wordt geïmplementeerd of aangepast 

Je schrijft en ontwerpt je testen bewust zoals geleerd tijdens de workshop.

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

---

### 3. End-to-end testen

#### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je **end-to-end tests schrijft voor de frontend** die gebruikersgedrag automatiseren in de browser.

De tests zijn opgezet met **Playwright en Cucumber** en volgen het **Page Object Model (POM)** zodat de testcode onderhoudbaar blijft.

#### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie werken samen aan de testautomatisering van het project, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien.

#### Wat doe je

Je kiest een **user flow** uit het project (bijvoorbeeld login, registreren of een kernfunctionaliteit van jullie applicatie).

Je automatiseert deze flow als **end-to-end test** met Gherkin scenario’s en Playwright.

Bij het ontwerpen van de test pas je bewust de principes toe die in de workshop behandeld zijn, zoals:

- het **Page Object Model**

- **stabiele selectors**

- de **FIRST-principes**

- kleine, gerichte scenario’s

#### Wat is het resultaat

Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt -> link naar het project board

- de **feature file(s)** met het scenario -> link naar de commit

- de **step definitions en Page Objects** die je hebt geïmplementeerd -> link naar de commit

- de **pull request** waarin de test is toegevoegd of verbeterd -> link naar de PR

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan -> link naar PR

- een **pipeline run** waarin de E2E tests succesvol draaien -> link naar pipeline run / screenshot

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

#### Extra uitdaging

Integreer de **end-to-end tests in jullie CI pipeline**.

Denk na over waar deze tests in de pipeline moeten draaien (bijvoorbeeld na unit tests en build). Pas indien nodig jullie CI-strategie aan.

Je levert aanvullend bewijs in de vorm van:

- de **GitHub Actions workflow (.yml)** waarin de E2E tests worden uitgevoerd -> link naar het bestand

- de **aanpassing van jullie CI strategie** (bijvoorbeeld in README of documentatie) -> link naar de wijziging

- een **pipeline run waarin de E2E tests automatisch worden uitgevoerd** -> link naar pipeline run / screenshot

#### Portfolio activiteit

Story

#### Inspiratie

- [Workshop End to End Testing Playwright en Cucumber · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Workshop-End-to-End-Testing-Playwright-en-Cucumber)

- https://playwright.dev/docs/best-practices

- https://playwright.dev/docs/codegen-intro

- https://cucumber.io/docs/gherkin/U

---

## 5. Design patterns in de codebase

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je **design patterns** bewust herkent, toepast en motiveert in de codebase van jullie project.

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). Jullie zijn gezamenlijk verantwoordelijk voor de kwaliteit van de architectuur, maar in dit item laat jij vooral jouw eigen bijdrage en leerproces zien.

### Wat doe je

Je kiest een **story/issue** waarbij je een of meerdere design patterns toepast of refactort.

Je onderbouwt waarom het gekozen pattern hier passend is, welk probleem het oplost en welke alternatieven je hebt overwogen.

### Wat is het resultaat

Je levert bewijs in de vorm van:

- een **issue/story** waar je aan gewerkt hebt -> link naar het project board

- je **commit(s)** en **pull request** -> link naar de PR

- de **code** waarin het design pattern is toegepast -> link naar de commit

- 

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan -> link naar PR

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

### Portfolio activiteit:

Story

### Inspiratie

Architecture les 2 en 6

[Kennisbank: Design Patterns](Design-Patterns)

https://refactoring.guru/design-patterns

## 6. SOLID & ICE analyse van de codebase

### Vorm van de opdracht

Een portfolio-item waarin je aantoont dat je **SOLID- en ICE-principes** in jullie eigen codebase herkent, kritisch beoordeelt en je conclusies beargumenteert — inclusief een onderbouwing vanuit het perspectief van onderhoudbaarheid.

### Wie werken er mee

Jijzelf en je projectteam (medestudenten). De analyse en de prioritering doen jullie als team. Het kritisch onderzoeken van een individueel issue en de portfolio-bewijsvoering doe jij zelf.

### Wat doe je

Je voert met je team een **Copilot-analyse** uit op de hele codebase en legt de gevonden issues vast in `solid-ice-analyse.md` in jullie projectrepo.

Je onderzoekt zelf **minimaal één issue** en beargumenteert of het een echt probleem is, wat de impact is en wat het betekent voor onderhoudbaarheid.

Het team maakt op basis van alle individuele analyses een **shortlist** met prioriteiten. In een carousel verdedig je deze shortlist tegenover een ander team en gebruik je de feedback om je argumentatie te verbeteren.

### Wat is het resultaat

Je levert bewijs in de vorm van:

- de **`solid-ice-analyse.md`** in jullie projectrepo, met de volledige issuelijst en de geprioriteerde shortlist -> link naar het bestand

- jouw **toegewezen issue(s)** met beargumenteerde conclusie: is het een echt probleem, wat is de impact, en wat betekent het voor onderhoudbaarheid -> link naar de sectie in het bestand

- de **commit(s)** waarin jouw bijdrage aan het bestand zichtbaar is -> link naar de commit

- de **feedback** uit de carousel (op de vijf criteria: concreet, principe correct, impact, maatschappelijk perspectief, onderbouwde prio) en wat je daarmee hebt gedaan -> kort beschreven in je portfolio

- jouw **reflectie**: welk tegenargument uit de carousel heeft je denken veranderd of bevestigd?

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

### Portfolio activiteit:

### Inspiratie

De opdracht staat hier: [Advanced Coding les 2 – In de les](AC-les2-opdracht-in-de-les)

https://refactoring.guru/refactoring/smells
