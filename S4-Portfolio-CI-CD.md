## CI/CD: pipeline met de build, de deployment, geautomatiseerde quality checks en bijbehorende rapporten

| Portfolio item                                                                                                                      | LU1 Onderzoekend | LU2 Organiserend | LU3 Interactief | LU4 Lerend | LU5 Architectuur | LU6 Realiseren | LU7 DevOps | LU8 ISO |
| ----------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---------------- | --------------- | ---------- | ---------------- | -------------- | ---------- | ------- |
| [Portfolio Item - CI/CD strategie voor je project](#portfolio-item---cicd-strategie-voor-je-project)                                |                  | X                |                 |            | X                |                | X          |         |
| [Portfolio Item - CI/CD implementatie](S4-Portfolio-CI-CD#portfolio-item---cicd-implementatie-github-actions)                       |                  |                  |                 |            |                  |                | X          |         |
| [Portfolio Item - de deployment op Azure](#dp-portfolio-item-de-deployment-op-azure)                                                |                  |                  |                 |            |                  |                | X          |         |
| [Portfolio Item- Coveragetool met ingestelde thresholds](S4-Portfolio-CI-CD#portfolio-item--coveragetool-met-ingestelde-thresholds) |                  | X                | X               |            |                  | X              | X          |         |
| [Portfolio Item - automatische clean code check frontend](#dp-portfolio-item-automatische-clean-code-check-frontend)                |                  |                  |                 |            |                  |                |            |         |
| [Portfolio Item - Automatische gegenereerde testrapport(en)](#dp-portfolio-item-automatische-gegenereerde-testrapport-en)           |                  |                  |                 |            |                  |                |            |         |
| [Portfolio Item - end-to-end testen: cucumber + playwright](#dp-portfolio-item-end-to-end-testen-cucumber-playwright)               |                  |                  |                 |            |                  |                |            |         |
| [Portfolio Item - Automatische check op clean code backend](#dp-portfolio-item-automatische-check-op-clean-code-backend)            |                  |                  |                 |            |                  |                |            |         |
| [Portfolio Item - statische architectuur analyse]()                                                                                 |                  |                  |                 |            |                  |                |            |         |

## Portfolio Item - CI/CD strategie voor je project

#### Vorm:

Een geschreven hoofdstuk van het architectuur document waarin je de CI/CD architectuurkeuzes beschrijft en onderbouwt voordat jullie de pipeline bouwen.

Dit document staat in je project repo en is geschreven in markdown.

#### Wie:

Jijzelf en je projectteam. Jullie zijn gezamelijk verantwoordelijk voor de keuzes die jullie maken voor CI/CD.

#### Wat doe je:

- Je maakt met je team expliciete architectuurkeuzes voor een of meerdere pipelines.

- Je bepaalt wanneer hoe en waarom CI draait. Vul hiertoe bijvoorbeeld de volgende zinnen aan:
  
  Onze CI wordt getriggerd bij …  
  Het doel hiervan is …  
  Het risico dat wij hiermee beperken is …

- Je beschrijft de CD strategie van jouw team:
  
  - Wanneer mag software door naar productie?
  
  - Wat zijn jullie kwaliteitscriteria vóór deployment?
  
  - Hoe zorgen jullie dat main altijd “releaseable” blijft?
  
  Onze CD-strategie is …  
  Software wordt automatisch gedeployed naar …  
  Een release naar productie gebeurt …  
  Het doel hiervan is …  
  Het risico dat wij hiermee beperken is …

- Je beschrijft welke kwaliteitschecks jullie opnemen in de pipeline:

- Unit tests

- Integratietests

- Linting

- Code coverage

- Security scan

- Build artefacts

- Infrastructure-as-Code validatie (indien van toepassing)
  
  Leg uit:
  
  - Waarom zijn deze checks belangrijk?
  
  - Welke kwaliteitsattributen (bijv. ISO 25010) versterken jullie hiermee?
    
    - Betrouwbaarheid
    
    - Onderhoudbaarheid
    
    - Beveiliging
    
    - Overdraagbaarheid

#### Wat is het resultaat:

Een helder en controleerbaar ontwerpdocument waarin staat:

- Jullie keuze voor gezamenlijke of gescheiden pipelines

- Jullie CI-triggers en onderbouwing

- Jullie CD-strategie

- De kwaliteitschecks in de pipeline

- De onderbouwing van alle keuzes

Dit document:

- Staat in jullie projectdocumentatie (goed vindbaar)

- Wordt gebruikt als basis voor het daadwerkelijk bouwen van de pipeline

- **Wordt bijgewerkt naarmate we meer kwaliteitschecks toevoegen aan de pipeline.**

#### Portfolio activiteit:

Story

#### Inspiratie:

QM - Les 1&2

[Continuous Integration Opdracht in de Les ](Continuous-Integration-Opdracht-in-de-Les)

[CI CD Theorie](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/CI-CD-Theorie)

Het boek en de bijbehorende website [Continuous Delivery, Jez Humble en David Farley](https://continuousdelivery.com/)

---

## Portfolio-item - CI/CD Implementatie (GitHub Actions)

#### Vorm:

Een werkende implementatie van één of meerdere CI/CD pipelines in GitHub Actions, gebaseerd op jullie eerder opgestelde CI/CD-ontwerpdocument.

De nadruk ligt op:

- Correcte technische inrichting

- Automatische kwaliteitsbewaking

- Werkende deployment (indien van toepassing)

- Traceerbaarheid in jullie repository

#### Wie:

Jijzelf en je projectteam.

Jullie zijn gezamenlijk verantwoordelijk voor:

- De technische werking van de pipelines

- De gemaakte keuzes in de configuratie

- Het oplossen van build- en deployfouten

#### Wat doe je:

**Implementeren CI**

Jullie realiseren in GitHub Actions een pipeline die:

- Automatisch triggert op de gekozen events (bijv. PR, push naar `main`)

- De applicatie bouwt

- Geautomatiseerde tests uitvoert

- Quality checks draait (bijv. linting, coverage, security scan)

- Failt wanneer kwaliteitscriteria niet worden gehaald

De CI-pipeline moet:

- `main` beschermen tegen broken builds

- Direct feedback geven bij fouten

- Volledig reproduceerbaar zijn

**Implementeren CD**

Indien opgenomen in jullie ontwerp:

De pipeline:

- Deployt automatisch naar test- of stagingomgeving

- Eventueel met een handmatige goedkeuringsstap

- Of deployt automatisch naar productie (indien gekozen)

Beschrijf kort in jullie portfolio:

- Naar welke omgeving wordt gedeployed?

- Wanneer gebeurt dat automatisch?

- Welke voorwaarden moeten eerst slagen?

**Technische inrichting**

De repository bevat:

- Eén of meerdere `.yml` bestanden in `.github/workflows/`

- Heldere naamgeving van workflows

- Logische scheiding tussen build/test/deploy

De pipeline moet aantoonbaar:

- Slagen bij correcte code

- Falen bij defecte code

- Inzicht geven in logs en foutmeldingen

**Wat is het resultaat**

In jullie portfolio:

- Link(s) naar de workflow-bestanden

- Link naar de deployment

- Screenshots of bewijs van:
  
  - Geslaagde build
  
  - Gefaalde build
  
  - (Indien van toepassing) succesvolle deployment



#### Portfolio activiteit

Story

#### Inspiratie:

[CI CD Theorie · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/CI-CD-Theorie)

[CI CD Maturity Check · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/CI-CD-Maturity-Check)

[Continuous Integration Opdracht in de Les · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Continuous-Integration-Opdracht-in-de-Les)

----

## Portfolio Item – Coveragetool met ingestelde thresholds

### Vorm:

Een portfolio-item waarin je aantoont dat je in de backend:

- Een of meerdere coverage tools hebt geconfigureerd.

- een minimale **branch coverage threshold** hebt ingesteld

- de build automatisch laat falen wanneer de ingestelde grens niet wordt gehaald

- coverage hebt geïntegreerd in je **CI-strategie**

- je README of projectdocumentatie hebt aangepast om deze kwaliteitsafspraken vast te leggen

Je levert bewijs in de vorm van:

- relevante **wijzigingen in de pom.xml**

- de aangepaste **GitHub Actions workflow(s)**

- een verwijzing naar de **pull request** waarin dit is geïmplementeerd

- de aangepaste **README of CI-strategie sectie**

Het moet voor een beoordelaar duidelijk navolgbaar zijn wat je hebt aangepast en waarom.

### Wie:

Jijzelf en je projectteam.

### Wat doe je:

Je implementeert een coverage-tool in je backendproject en zorgt dat deze:

1. Coverage verzamelt tijdens unit tests

2. Een HTML-rapport genereert

3. Een minimale **branch coverage** afdwingt

4. De build laat falen wanneer deze onder de ingestelde grens komt

5. Automatisch draait in GitHub Actions bij push en/of pull request

Daarnaast pas je de **CI-strategie** aan:

- Je beschrijft wanneer coverage wordt gecontroleerd (bij push? bij PR? beide?)

- Je maakt expliciet dat coverage een kwaliteitsgate is

- Je legt vast wat de minimale branch coverage is

En je past de **README** (of aparte CI-documentatie) aan met:

- De gekozen threshold

- Een korte uitleg van de kwaliteitsafspraak

- Eventueel een badge of verwijzing naar de pipeline

### Wat is het resultaat:

Na implementatie:

- Draait de coverage-check automatisch in CI

- Faalt de pipeline wanneer branch coverage onder de ingestelde grens komt

- Is het JaCoCo-rapport beschikbaar als artifact

- Is de coverage-afspraak expliciet vastgelegd in de README

De coverage-tool is nu onderdeel van jullie formele kwaliteitsstrategie.

### Portfolio activiteit:

Story.

### Inspiratie:

[Workshop Line Branch Mutation Coverage · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Workshop-Line-Branch-Mutation-Coverage)

[Line Branch en Mutation Coverage in je project · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Line-Branch-en-Mutation-Coverage-in-je-project)

[CI CD Theorie · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/CI-CD-Theorie)

---

## Portfolio Item - de deployment op Azure

#### Vorm:

Een werkende deployment van jullie applicatie naar Microsoft Azure, gekoppeld aan jullie CD-pipeline in GitHub Actions.

Het doel is dat de applicatie bereikbaar is via een publieke URL. 

#### Wie:

Jijzelf en je projectteam.

#### Wat doe je:

- Richt een Azure resource in.

- Configureer deployment vanuit GitHub Actions.

- Zorg dat:
  
  - De applicatie succesvol wordt gedeployed.
  
  - De applicatie start zonder runtime errors.
  
  - Environment variables correct zijn ingesteld.

#### Wat is het resultaat:

Een werkende deployment op Azure. Je opdrachtgever kan deze omgeving gebruiken om jullie applicatie te testen.

#### Portfolio activiteit:

Story

#### Inspiratie:

---

### Portfolio Item - automatische clean code check frontend

#### Vorm:

#### Wie:

#### Wat doe je:

#### Wat is het resultaat:

#### Portfolio activiteit:

#### Inspiratie:

---

### Portfolio Item - Automatische gegenereerde testrapport(en)

#### Vorm:

#### Wie:

#### Wat doe je:

#### Wat is het resultaat:

#### Portfolio activiteit:

#### Inspiratie:

---

### Portfolio Item - end-to-end testen: cucumber + playwright

#### Vorm:

#### Wie:

#### Wat doe je:

#### Wat is het resultaat:

#### Portfolio activiteit:

#### Inspiratie:

--- 

### Portfolio Item - Automatische check op clean code backend

#### Vorm:

#### Wie:

#### Wat doe je:

#### Wat is het resultaat:

#### Portfolio activiteit:

#### Inspiratie:

---

### Portfolio Item - statische architectuur analyse

#### Vorm:

#### Wie:

#### Wat doe je:

#### Wat is het resultaat:

#### Portfolio activiteit:

#### Inspiratie:

### 
