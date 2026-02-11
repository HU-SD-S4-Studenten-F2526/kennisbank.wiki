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

## Wat moet onze CI-pipeline doen back-end?

Gebruik je README als leidraad.
Wanneer iemand een commit pusht of een pull request opent, moet GitHub Actions:

1. De repository clonen
2. Het project bouwen (incl. dependencies)
3. De tests uitvoeren
4. Falen als build of tests falen

Deze stappen mogen niet falen, wanneer dat wel gebeurd kan de code niet mergen om dat het nog niet "goed genoeg" is.

## GitHub Actions workflow aanmaken 
### 1. Maak een GitHub Actions workflow 
Maak in de root van je project de volgende structuur aan:

`.github/`
`└── workflows/`
    `└── maven.yml`

### 2. Gebruik het Maven-voorbeeld van GitHub
Deze use case komt zo vaak voor dat GitHub er een standaardvoorbeeld voor heeft:

🔗 https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-maven

Kies een Java-versie die past bij jouw project
(check je pom.xml en je lokale ontwikkelomgeving).

## GitHub Actions workflow aanmaken front-end
Net als bij de back-end willen we ook voor de front-end automatisch controleren of:

* dependencies correct installeren
* de applicatie build
* tests (indien aanwezig) slagen

Ook dit doen we met GitHub Actions.

## Tests en CI: let op het Spring-profiel
Als je mvn test of mvn verify draait in CI, kan het zijn dat tests falen terwijl ze lokaal wel slagen. Omdat in GitHub Actions geen PostgreSQL-database draait.

Oplossing hiervoor is het gebruik van het `ci` Spring-profiel
`mvn -B verify -Dspring.profiles.active=ci
`
Voeg dit ook toe aan je `maven.yml`

In het startproject is al een configuratie aanwezig, zodat bij het profiel ci:

* een in-memory database wordt gebruikt
* testdata automatisch geladen wordt

Zie: `application-ci.properties`.

## YAML: veelgemaakte fouten

YAML is gevoelig voor spaties en inspringing.
* Eén spatie te veel of te weinig = fout
* GitHub Actions geeft meestal een foutmelding met regelnummers → kijk daar goed naar

## Resultaat controleren

Na het pushen van je workflow:

* Ga in GitHub naar je repository
* Klik op Actions
* Bekijk of je workflow slaagt of faalt

## Wat moet de front-end CI-pipeline doen?
Net als bij de back-end willen we ook voor de front-end automatisch controleren of:
* dependencies correct installeren
* de applicatie succesvol build
* tests (indien aanwezig) slagen
Ook dit doen we met GitHub Actions. Gebruik opnieuw je README als uitgangspunt. de stappen die je daar hebt beschreven, moeten nu automatisch uitgevoerd worden in CI.

Wanneer iemand een commit pusht of een pull request opent, moet GitHub Actions:

1. De repository clonen
2. Node.js installeren
3. Dependencies installeren (npm install of npm ci)
4. De front-end build uitvoeren
5. (Optioneel) front-end tests draaien
6. Falen als één van deze stappen faalt

Welke exacte commando’s je gebruikt, hangt af van:

* het framework (React, Vue, Angular, etc.)
* de scripts in je `package.json`

Gebruik het onderstaande artikel als startpunt:

🔗 https://medium.com/@revanthkumarpatha/a-beginners-guide-to-setting-up-a-ci-pipeline-for-frontend-projects-bbc425d5bab9

Lees dit artikel en beantwoord voor jezelf:

* Welke stappen komen steeds terug in een front-end CI-pipeline?
* Welke Node.js-versie wordt gebruikt en waarom?
* Welke npm-commando’s zijn geschikt voor CI?
* Wat is het verschil tussen lokaal builden en builden in CI?

## Workflow inrichten
Maak (of voeg toe aan) een workflow onder:

`.github/workflows/`

Kies en onderbouw je keuze tussen:
* een aparte workflow maken voor front-end
* of front-end en back-end combineren in één workflow

## Tests in front-end CI
Heb je front-end tests?
* zorg dat ze headless kunnen draaien
* zorg dat ze automatisch falen bij fouten

Heb je (nog) geen tests?
* documenteer dit expliciet in je README
* zorg er wél voor dat de build faalt als er iets misgaat

## Koppeling met de` README` front-end en back-end

Controleer na het opzetten van je pipeline:
* Komt elke CI-stap terug in de README?
* Kan iemand anders begrijpen wat CI doet en waarom?
* Is duidelijk welke stap niet mag falen?

➡️ De README beschrijft wat moet gebeuren
➡️ De CI-pipeline voert dit automatisch uit

