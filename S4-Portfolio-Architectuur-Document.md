# Architectuur document

| Portfolio item                                                              | LU1 | LU2 | LU3 | LU4 | LU5 | LU6 | LU7 | LU8 |
| --------------------------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Quality Attribute Scenario's](#quality-attribute-scenarios)                |     | X   | X   |     | X   |     |     | X   |
| [Lagen in het architectuurdocument](#lagen-binnen-het-architectuurdocument) |     |     |     |     | X   |     |     |     |
| [Design pattern documentatie](#design-pattern-documentatie)                 | X   |     | X   |     | X   | X   |     |     |
|                                                                             |     |     |     |     |     |     |     |     |

### 

## Quality Attribute Scenario's

#### Vorm

Een portfolio-item waarin je aantoont dat je **stakeholderbehoeften hebt vertaald naar meetbare Quality Attribute Scenario’s** en deze hebt gekoppeld aan non-functional requirements in het architectuurdocument.

#### Wie

Jijzelf en je projectteam (medestudenten).  
Jullie werken samen om vanuit stakeholders en use cases te komen tot concrete, meetbare kwaliteitseisen en onderbouwde keuzes.

#### Wat doe je

Je volgt de stappen uit deze workshop: [https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Workshop-QAW)[Workshop-QAW](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Workshop-QAW)

#### Wat is het resultaat

Hoofstuk 3 "Architectural drivers" in [het architectuurdocument](Architectuur-Document).

#### Portfolio activiteit

Story

#### Inspiratie

- Kazman, Clements, Bass — Software architecture in practice

- [ISO 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010)

- [Architectuur les 1 voorbereidende opdracht](Architectuur-les1-voorbereiding)

---

### Lagen binnen het architectuurdocument

#### Vorm

Een portfolio-item waarin je aantoont dat je de lagenarchitectuur van jullie systeem kunt beschrijven en onderbouwen in het architectuurdocument.

#### Wie

Jijzelf en je projectteam (medestudenten).  
Jullie ontwerpen gezamenlijk de architectuur.

#### Wat doe je

Je verdiept je eerst in **Domain-Driven Design (DDD)** en de relatie tussen DDD en lagenarchitectuur.

Samen met je team maak je in jullie [architectuurdocument](Architectuur-Document) hoofdstuk:**3.2 Lagen (Development view)**.

- Gebruik het antwoord op de vragen uit de [voorbereidende opdracht](Architectuur-les2-voorbereiding) om de lagen binnen jullie componenten te beschrijven. Je kunt daarbij ook gebruik maken van deze voorbeelden en informatie uit semester 3: [Modulaire Architectuur](Modulaire-Architectuur)

- Uit de beschrijving moet duidelijk worden welke verantwoordelijkheid elke laag heeft.

- Koppel de keuze voor de lagenarchitectuur ook aan *Quality Attribute Scenarios* uit hoofdstuk 2.

- Voeg UML diagrammen van lagen toe die laten zien hoe de lagen met elkaar communiceren.

#### Wat is het resultaat

- Een **sectie 3.2 Lagen (Development view)** in jullie architectuurdocument.

- Een **beschrijving van de lagenarchitectuur** en de verantwoordelijkheden van elke laag.

- Een **UML diagram van de lagen** (bijvoorbeeld een layer diagram).

- Een **onderbouwing van hoe de lagen bijdragen aan de kwaliteitsattributen** uit hoofdstuk 2.

- Je voegt aan je portfolio toe:
  
  - Een **link naar het architectuurdocument** waarin hoofdstuk 3.2 staat.

#### Portfolio activiteit

Story

#### Inspiratie

- Eric Evans — *Domain-Driven Design*, hoofdstuk 4

- [Architectuur les 2 voorbereidende opdracht](Architectuur-les2-voorbereiding)

- Semester 3 materiaal: **[Modulaire Architectuur](Modulaire-Architectuur)**Het

---

## Design pattern documentatie

#### Vorm

Een portfolio-item waarin je aantoont dat je een **design pattern bewust hebt toegepast en gedocumenteerd** in het architectuurdocument van jullie project.

Je laat zien dat je begrijpt welk probleem het pattern oplost, waarom je het hier inzet en hoe het past binnen de architectuur van het systeem.

#### Wie

Jijzelf en je projectteam (medestudenten).
Jullie werken samen aan de architectuur, maar in dit item laat jij vooral jouw eigen bijdrage en onderbouwing zien.

#### Wat doe je

Je kiest een **design pattern** dat je in jullie project toepast of al hebt toegepast.

Je beschrijft het pattern in het [architectuurdocument](Architectuur-Document) en onderbouwt:

- welk probleem het pattern oplost binnen jullie context

- waarom dit pattern hier de beste keuze is (en niet een alternatief)

- hoe het pattern zich verhoudt tot de lagenarchitectuur of andere architectuurkeuzes

#### Wat is het resultaat

Je levert bewijs in de vorm van:

- een **UML class diagram** van het design pattern met een korte beschrijving in het [architectuurdocument](Architectuur-Document).

- een **link naar de bijbehorende code** (commit of PR) zodat de documentatie en implementatie samen te beoordelen zijn

- de **feedback** die je hebt gekregen en wat je daarmee hebt gedaan -> link naar PR

*(Kort en navolgbaar: iemand anders moet jouw redenering kunnen volgen zonder jouw project te kennen.)*

#### Portfolio activiteit

Story

#### Inspiratie

Architecture les 2, 3 en 6

https://refactoring.guru/design-patterns
