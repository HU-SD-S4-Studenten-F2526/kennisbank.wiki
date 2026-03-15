# Architectuurdocument

# 1. Introductie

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

Beschrijving van de globale architectuur aan de hand van UML diagrammen en uitleg.

We volgen hier de structuur van **4+1 views** (Philippe Kruchten, 1995):

1. Logische views -> componentent en klassen

2. Development views -> lagen

3. Proces views -> weegeven van gedrag met sequence diagrams

4. Physical view -> CI/CD en depolyment diagrams

## 3.1 Componenten en klassen (Logische view)

### 3.1.1 Componenten diagram

Hier vinden we een overzicht van een *Component diagram* met belangrijkste componenten.

### 3.1.2 klassen diagrammen

Van ieder component maak je de klasse diagrammen.

### 3.1.3 Design keuze: principles and patterns

We vragen jullie om design keuzes te onderbouwen. 

Aan de hand van de klasse diagram, zien we welke patterns en principles je hebt gekozen. Denk aan:

Principles:

- Separation of concerns
- Dependency inversion
- Low coupling
- High cohesion

Voorbeelden patterns:

- Strategy
- Repository
- Dependency Injection
  
  

In deze paragraaf verwijs je naar de klass diagrammen en onderbouw je het volgende:

- Waarom hebben jullie gekozen voor de aanwezige patterns/ principles
- Hoe ondersteunt dit de kwaliteitsattributen uit hoofstuk 2?



## 3.2 Lagen (Development view)

In dit hoofdstuk geef je UML een overzicht van de lagen van jouw componenten en hoe deze met elkaar communiceren.

Je beschrijft ook per laag de functie.

Je koppelt de keuze voor lage aan de kwaliteitsattributen uit hoofdstuk2.



### 3.3 Gedrag (Process view)

Beschrijving van belangrijke interacties.

Sequence diagrams voor:

- belangrijke use cases
- belangrijke scenario's 

### 3.4 CI/CD en depolyment diagrams (Physical view)

#### 3.4.1 Deployment Diagram

- applicatieserver
- database
- externe services

#### 3.4.1 CI/CD strategie



# 4. Aantonen van Kwaliteitsattributen

## 4.1 Performance

- load tests
- response time metingen
- profiler
- optimalisaties (voor/na)

---

## 4.2 Flexibility

Voorbeeld wijziging:

- nieuwe feature
- impact analyse

---

## 7.3 Maintainability

Onderbouwing:

- teststrategie
- code structuur
- documentatie
