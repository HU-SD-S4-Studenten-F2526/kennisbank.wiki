# Het opzetten van Continuous Integration

### Deel 1: Het maken van een README

### Werkvorm

Eerst stel je readme's op voor zowel het project als Lingo

Oefen vervolgens individueel met een pipeline opzetten in Lingo

Maak vervolgens gezamenlijk een architectuurdocument waarin je de CI-principes vastlegt voor jullie project

Maak vervolgens een CI-pipeline voor jullie project

---

### Doel van deze opdracht

Aan het einde van deze opdracht hebben jullie samen:

- **één README**

- die duidelijk uitlegt:
  
  - hoe je dit onderdeel **lokaal** bouwt
  
  - hoe je de **tests** draait
  
  - wat de **omgeving** nodig heeft

- zó geschreven dat **teamgenoten** hier straks een **CI pipeline** op kunnen baseren

>  Schrijf alsof je dit overdraagt aan een team dat het project niet kent.

---

### Stap 1 – Vergelijk jullie uitwerkingen

Bespreek samen in paren samen:

- Waar komen jullie antwoorden **overeen**?

- Waar verschillen ze?

- Welke aannames hebben jullie gedaan?

- Welke dingen waren **onduidelijk of impliciet**?

Doel: één **gezamenlijk beeld** krijgen van dit onderdeel.

---

### Stap 2 – Maak afspraken: wat móét in de README?

De README moet minimaal antwoord geven op:

1. **Wat is dit onderdeel?**
   
   - frontend / backend
   
   - rol binnen het systeem

2. **Benodigde omgeving**
   
   - tools (Java, Node, npm, Maven, etc.)
   
   - versies (indien bekend)
   
   - overige vereisten (env vars, config)

3. **Installatie**
   
   - hoe krijg je het werkend op een schone machine?

4. **Testen**
   
   - hoe draai je de tests?
   
   - welke commando’s?
   
   - wat betekent een falende test?

5. **Build**
   
   - hoe maak je een build?
   
   - verschil tussen dev en prod (als dat er is)
   
   - wat is het resultaat van de build?

6. **Wat moet CI straks doen?**
   
   - minimale pipeline-stappen
   
   - welke stappen mogen niet falen?

---

### Stap 3 – Schrijf de README samen

- Werk samen aan **één README**

- Gebruik duidelijke kopjes

- Gebruik concrete commando’s

- Vermijd aannames als:
  
  - “dat zie je vanzelf”
  
  - “dat staat wel ergens”

---

### Stap 4 – Check: is dit overdraagbaar?

Loop samen deze check door:

- Kan iemand zonder voorkennis:
  
  - dit onderdeel bouwen?
  
  - de tests draaien?

- Is duidelijk:
  
  - welke tools nodig zijn?
  
  - welke stappen CI straks moet uitvoeren?

Zo niet → maak het explicieter.

---

### Resultaat

- Eén README per onderdeel

- Klaar om te delen met teamleden

- Klaar om als basis te dienen voor een **CI pipeline**

> 🧪 *Later maakt een ander team een CI pipeline op basis van jullie README.*

---

# Deel 2: Zet Continuous Integration (CI) op met GitHub Actions

### Wat is GitHub Actions?

Continuous integration betekent dat je regelmatig code integreert (commit, push, pull request) en automatisch feedback krijgt over de kwaliteit van die code.

We gebruiken hiervoor GitHub Actions: een tool van GitHub waarmee je workflows kunt draaien bij bijvoorbeeld:

* een push naar main / master
* een pull request

Dit deel bestaat uit twee delen:

1. Individueel oefenen met Lingo

2. Met je team werken aan een CI strategie en implementatie voor je project. Dit is een portfolio item.

## 

### Stap 1 (Individueel): je eigen pipeline bouwen voor Lingo

Je leert het meeste door zelf te oefenen met het bouwen van een pipeline. Met GitHub actions is het mogelijk om meerdere pipelines naast elkaar te draaien. Je kunt dus individueel oefenen met het Lingo project van jouw team.

Kies frontend, backend of als je jezelf wil uitdagen, allebei.

We geven hieronder aanwijzingen waar je zelf mee aan de slag kan.

#### Pipeline algemeen:

Gebruik de README die opgesteld is door diegenen die werkten aan Lingo.

Test hierbij ook of deze duidelijk en correct is. Geef feedback als dat niet het geval blijkt.

We willen een GitHub Actions pipeline maken die het volgende doet:

1. De repository clonen
2. Het project bouwen (incl. dependencies)
3. De tests uitvoeren
4. Falen als build of tests falen

### 

#### 1.1 De pipeline yaml maken

Maak in de root van je project de volgende structuur aan:

`.github/` 

`└── workflows/

` `└── <jouw naam>-pipeline.yml`

#### 1.2 Leer hoe een GitHub actions workflow in elkaar zit:

Bestudeer deze documentatie om te leren hoe een workflow in elkaat zit:

https://docs.github.com/en/actions/tutorials/create-an-example-workflow

In je eigen pipeline kun je de volgende onderdelen alvast overnemen:

```yaml
name: learn-github-actions
run-name: ${{ github.actor }} is learning GitHub Actions
on: [push]
jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Echo hello
        run: echo "hello world"
```

Zorg ervoor dat je deze pipeline laat uitvoeren:

![Continuous-Integration-Opdracht-in-de-Les-pipeline.jpg](Continuous-Integration-Opdracht-in-de-Les-pipeline.jpg)

#### 1.3 Kies om te oefenen met frontend of backend en implementeer je pipeline. Aanwijzingen:

**backend**

Deze use case komt zo vaak voor dat GitHub er een standaardvoorbeeld voor heeft:

🔗 https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-maven

**Frontend**

Gebruik het onderstaande artikel als startpunt:

🔗 https://medium.com/@revanthkumarpatha/a-beginners-guide-to-setting-up-a-ci-pipeline-for-frontend-projects-bbc425d5bab9

Lees dit artikel en beantwoord voor jezelf:

- Welke stappen komen steeds terug in een front-end CI-pipeline?
- Welke Node.js-versie wordt gebruikt en waarom?
- Welke npm-commando’s zijn geschikt voor CI?
- Wat is het verschil tussen lokaal builden en builden in CI?

#### 1.4 Test je pipeline

Na het pushen van je workflow:

- Ga in GitHub naar je repository
- Klik op Actions
- Bekijk of je workflow slaagt of faalt

****

## Stap 2: Portfolio item (Met je team)

## CI strategie voor jullie project

**Vorm van de opdracht**

Een geschreven hoofdstuk van het architectuurdocument waarin je de CI/CD architectuurkeuzes beschrijft en onderbouwt voordat jullie de pipeline bouwen.

We beginnen met CI. Later breiden we dit document uit naar CD.

**Wie werken er mee**

Jijzelf en je projectteam. Jullie zijn gezamelijk verantwoordelijk voor de keuzes die jullie maken voor CI/CD.

**Wat ga je doen**

*Het architectuur document staat in je GitHib repo, is in md geschreven en bestaat uit 1 of meerdere pagina's.* *Maar dit document aan in je repository.*

Je behandelt met je team de volgende kwesties:

1. Draai je frontend en backend in een gezamelijke pipeline of twee aparte pipelines?

Formuleer samen een onderbouwd antwoord op de volgende vragen:

- Kun je frontend wijzigen zonder backend te raken?

- Wat gebeurt er als alleen één van de twee faalt?

- Wil je gerichte feedback per onderdeel?

- Wat betekent dit voor schaalbaarheid en onderhoudbaarheid?

Beschrijf:

- Jullie keuze

- Minimaal 2–3 inhoudelijke argumenten waarom deze keuze logisch is
2. Wanneer moet Ci draaien?

Er zijn meerdere logische momenten waarop CI kan starten, bijvoorbeeld:

- bij iedere push op een feature branch

- bij het openen of updaten van een Pull Request

- bij merge (push) naar main

- een combinatie van bovenstaande

Bespreek samen:

- Wanneer willen jullie feedback krijgen?

- Wat willen jullie beschermen (bijvoorbeeld main)?

- Wanneer is feedback te laat?

- Wanneer draait een pipeline onnodig vaak?

Formuleer een onderbouwd antwoord op:

- Op welke triggers laten jullie CI draaien?

- Waarom is dat passend binnen GitHub Flow?

Na het beantwoorden van deze vragen, schrijf je de gekozen strategie uit. Plaats deze bij de documentatie voor jullie project op zo een manier dat hij makkelijk te vinden is.

In dit ontwerp schrijf je bijvoorbeeld de volgende punten op:

- Onze CI wordt getriggerd bij …

- Frontend en backend draaien …

- Het doel hiervan is …

- Het risico dat wij hiermee beperken is …

Zorg dat jullie ontwerp helder en controleerbaar is.

**Wat is het resultaat**

Een kort ontwerpdocument waarin staat:

- Jullie keuze voor frontend/backend samen of apart

- Jullie gekozen triggers

- De onderbouwing van deze keuzes

- Een concrete beschrijving van hoe jullie CI wordt ingericht

Dit document vormt de basis voor het daadwerkelijk bouwen van jullie pipelines.

**Werk dit document bij gedurende het verloop van het semester**.



### Criteria

| Kwaliteitscriterium                 | Omschrijving                                                                                                                                                          |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Duidelijke keuze pipeline-structuur | Er is expliciet gekozen voor één gezamenlijke pipeline of aparte pipelines voor frontend en backend. Deze keuze is consequent doorgevoerd in het document.            |
| Onderbouwde argumentatie            | De gemaakte keuze(s) zijn onderbouwd met minimaal 2 inhoudelijke argumenten die passen bij jullie project. Er is minimaal één trade-off benoemd (voordeel én nadeel). |
| Heldere CI-triggers                 | Er is concreet beschreven bij welke gebeurtenissen CI draait (bijv. push, PR, merge naar main). Het is duidelijk waarom dit past binnen GitHub Flow.                  |
| Bescherming en feedbackmoment       | Het document maakt duidelijk wat jullie willen beschermen (bijv. main), wanneer feedback moet komen en wanneer feedback te laat is.                                   |
| Concreet en implementeerbaar        | De beschrijving is zo concreet dat iemand anders de pipeline kan bouwen: het is duidelijk welke checks draaien en wat er gebeurt als een stap faalt.                  |
| Professioneel en onderhoudbaar      | Het document staat op een logische plek in de repository, is makkelijk vindbaar en wordt gedurende het semester bijgewerkt bij wijzigingen.                           |
