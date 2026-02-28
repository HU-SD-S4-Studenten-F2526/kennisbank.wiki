## CI/CD: pipeline met de build, de deployment, geautomatiseerde quality checks en bijbehorende rapporten

| Portfolio item                                                                                                                                  | LU1 | LU2 | LU3 | LU4 | LU5 | LU6 | LU7 | LU8 |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Portfolio Item - CI/CD strategie voor je project](#portfolio-item---cicd-strategie-voor-je-project)                                            |     | X   |     |     | X   |     | X   |     |
| [Portfolio Item - CI/CD implementatie](S4-Portfolio-CI-CD#portfolio-item---cicd-implementatie-github-actions)                                   |     |     |     |     |     |     | X   |     |
| [Portfolio Item - de deployment op Azure](#dp-portfolio-item-de-deployment-op-azure)                                                            |     |     |     |     |     |     | X   |     |
| [Portfolio Item - automatische clean code check frontend](#dp-portfolio-item-automatische-clean-code-check-frontend)                            |     |     |     |     |     |     |     |     |
| [Portfolio Item - Automatische gegenereerde testrapport(en)](#dp-portfolio-item-automatische-gegenereerde-testrapport-en)                       |     |     |     |     |     |     |     |     |
| [Portfolio Item - end-to-end testen: cucumber + playwright](#dp-portfolio-item-end-to-end-testen-cucumber-playwright)                           |     |     |     |     |     |     |     |     |
| [Portfolio Item - Datapunt: coveragetool met ingestelde thresholds (FE)](#dp-portfolio-item-datapunt-coveragetool-met-ingestelde-thresholds-fe) |     |     |     |     |     |     |     |     |
| [Portfolio Item - coveragetool met ingestelde thresholds (BE)](#dp-portfolio-item-coveragetool-met-ingestelde-thresholds-be)                    |     |     |     |     |     |     |     |     |
| [Portfolio Item - Automatische check op clean code backend](#dp-portfolio-item-automatische-check-op-clean-code-backend)                        |     |     |     |     |     |     |     |     |
| [Portfolio Item - statische architectuur analyse]()                                                                                             |     |     |     |     |     |     |     |     |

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

- Een korte beschrijving van:
  
  - Hoe jullie CI is ingericht
  
  - Hoe jullie CD is ingericht
  
  - Welke triggers zijn geïmplementeerd

- Link(s) naar de workflow-bestanden

- Screenshots of bewijs van:
  
  - Geslaagde build
  
  - Gefaalde build
  
  - (Indien van toepassing) succesvolle deployment

#### Portfolio activiteit

Story

#### Inspiratie:

----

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

### Portfolio Item - Datapunt: coveragetool met ingestelde thresholds (FE)

#### Vorm:

#### Wie:

#### Wat doe je:

#### Wat is het resultaat:

#### Portfolio activiteit:

#### Inspiratie:

---

### Portfolio Item - coveragetool met ingestelde thresholds (BE)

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
