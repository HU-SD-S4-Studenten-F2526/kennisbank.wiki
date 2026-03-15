# Architectuurdocument

## 1. Introductie

### 1.1 Doel van dit document

Beschrijft de architectuur van het systeem en de belangrijkste ontwerpbeslissingen.

### 1.2 Scope

Welke onderdelen van het systeem worden beschreven.

### 1.3 Bronnen

Len Bass, Paul Clements, Rick Kazman  
Software Architecture in Practice (4e editie)

---

# 2. Architectural Drivers

De eisen die de architectuur bepalen.

## 2.1 Belangrijkste kwaliteitsattributen

Gebaseerd op ISO 25010.

Leeruitkomst 8 bevate:

- Performance efficiency
- Flexibility / Modifiability
- Maintainability

---

## 2.2 Quality Attribute Scenarios

Scenario's volgens:

Bass, Clements, Kazman  
Software Architecture in Practice

Structuur:

- Source
- Stimulus
- Environment
- Artifact
- Response
- Response Measure

### Scenario 1 — Performance

...

### Scenario 2 — Flexibility

...

### Scenario 3 — Maintainability

...

---

# 3. Architectuur Overzicht

Beschrijving van de globale architectuur.

## 3.1 Lagenarchitectuur

UML diagram van de lagen.

Bijvoorbeeld:

- Presentation
- Application
- Domain
- Infrastructure

---

## 3.2 Componenten

Component diagram met belangrijkste componenten.

---

# 4. Design Keuzes

Architecturale keuzes en onderbouwing.

Voor elke belangrijke keuze:

- beschrijving
- reden
- alternatief
- tradeoffs

## 4.1 Design Principles & Design Patterns

Principles:

- Separation of concerns
- Dependency inversion
- Low coupling
- High cohesion

Voorbeelden patterns:

- Strategy
- Repository
- Dependency Injection



We zien een of meerdere klasse diagrammen waar de patterns/ principes duidelijk uit naar voren komen.

Ook is er een uitleg met:

- waarom gekozen
- hoe dit de kwaliteitsattributen ondersteunt

---

# 5. Gedrag

Beschrijving van belangrijke interacties.

Sequence diagrams voor:

- belangrijke use cases
- belangrijke scenario's

---

# 6. Deployment

Allocation view volgens:

Bass, Clements, Kazman.

## 6.1 Deployment Diagram

- applicatieserver
- database
- externe services

---

## 6.2 CI/CD

Pipeline:

- build
- tests
- deployment

Link naar:

- pipeline yaml
- CI strategie

---

# 7. Aantonen van Kwaliteitsattributen

## 7.1 Performance

- load tests
- response time metingen
- profiler
- optimalisaties (voor/na)

---

## 7.2 Flexibility

Voorbeeld wijziging:

- nieuwe feature
- impact analyse

---

## 7.3 Maintainability

Onderbouwing:

- teststrategie
- code structuur
- documentatie
