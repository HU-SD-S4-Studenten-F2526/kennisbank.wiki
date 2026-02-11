# Van inventarisatie naar README

### Werkvorm

- Ga zitten bij studenten die **hetzelfde onderdeel** hebben onderzocht:
  
  - Lingo frontend
  
  - Lingo backend
  
  - Project frontend
  
  - Project backend

Jullie vormen nu een **expertgroep** voor dit onderdeel.

---

### Doel van deze opdracht

Aan het einde van deze opdracht hebben jullie samen:

- **één README**

- die duidelijk uitlegt:
  
  - hoe je dit onderdeel **lokaal** bouwt
  
  - hoe je de **tests** draait
  
  - wat de **omgeving** nodig heeft

- zó geschreven dat **andere studenten** hier straks een **CI pipeline** op kunnen baseren

>  Schrijf alsof je dit overdraagt aan een team dat het project niet kent.

---

### Stap 1 – Vergelijk jullie uitwerkingen (±10 min)

Bespreek samen:

- Waar komen jullie antwoorden **overeen**?

- Waar verschillen ze?

- Welke aannames hebben jullie gedaan?

- Welke dingen waren **onduidelijk of impliciet**?

Doel: één **gezamenlijk beeld** krijgen van dit onderdeel.

---

### Stap 2 – Maak afspraken: wat móét in de README? (±5 min)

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

### Stap 3 – Schrijf de README samen (±15 min)

- Werk samen aan **één README**

- Gebruik duidelijke kopjes

- Gebruik concrete commando’s

- Vermijd aannames als:
  
  - “dat zie je vanzelf”
  
  - “dat staat wel ergens”

---

### Stap 4 – Check: is dit overdraagbaar? (±5 min)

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

- Klaar om te delen met andere groepen

- Klaar om als basis te dienen voor een **CI pipeline**

> 🧪 *Later maakt een ander team een CI pipeline op basis van jullie README.*

# Zet Continuous Integration (CI) op met GitHub Actions
In de README heb je vastgelegd hoe het project gebouwd en getest moet worden.
Nu gaan we dat automatiseren met een continuous integration (CI) pipeline.

Het doel:
Elke wijziging in de repository wordt automatisch gecontroleerd, zodat we snel zien of de code nog build en of de tests slagen.

### Wat is Continuous Integration?

Continuous integration betekent dat je regelmatig code integreert (commit, push, pull request) en automatisch feedback krijgt over de kwaliteit van die code.

We gebruiken hiervoor GitHub Actions: een tool van GitHub waarmee je workflows kunt draaien bij bijvoorbeeld:

* een push naar main / master
* een pull request

Bekijk deze video voor een korte introductie:
https://www.youtube.com/watch?v=cP0I9w2coGU

## Wat moet onze CI-pipeline doen?

### 1. Maak een GitHub Actions workflow
Gebruik je README als leidraad.
Wanneer iemand een commit pusht of een pull request opent, moet GitHub Actions:

1. De repository clonen
2. Het project bouwen (incl. dependencies)
3. De tests uitvoeren
4. Falen als build of tests falen

Deze stappen mogen niet falen, wanneer dat wel gebeurd kan de code niet mergen om dat het nog niet "goed genoeg" is.

## GitHub Actions workflow aanmaken
Maak in de root van je project de volgende structuur aan:

`.github/`
`└── workflows/`
    `└── maven.yml`

### 2. Gebruik het Maven-voorbeeld van GitHub
Deze use case komt zo vaak voor dat GitHub er een standaardvoorbeeld voor heeft:

🔗 https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-maven
