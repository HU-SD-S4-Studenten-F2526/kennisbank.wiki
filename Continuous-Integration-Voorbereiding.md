# Voorbereidingsopdracht – CI & Omgevingen

## !Let op: nieuwe, individuele Lingo classroom

Voor het oefenen met CI/CD heb je een nieuwe, individuele Lingo classroom nodig: [Lingo CI/CD](https://classroom.github.com/a/CsVP4uD6)

## CI/CD in het kort

De komende lesen gaan we leren over en werken aan Continuous Integration, Continuous Delivery en Continuous Deploymen. 

[Continuous Integration (CI)](https://www.servicenow.com/nl/products/devops/what-is-continuous-integration.html) is een manier waarbij ontwikkelteams regelmatig kleine en beheersbare toevoegingen toevoegen in plaats van in één keer een grote wijzigingen.

Deze veranderingen worden naar een centrale plaats gebracht, elke wijzing wordt hier gecontroleerd door geautomatiseerde tests en builds. Zo zie je snel of iets stuk gaat en weet je zeker dat het project ook werkt buiten jouw eigen laptop. Dat is belangrijk, omdat een CI-pipeline niet draait op jouw lokale machine, maar in de cloud.

[Continuous Delivery (CD)](https://www.servicenow.com/nl/products/it-operations-management/what-is-continous-delivery.html) sluit aan op CI. Waar CI controleert of de code correct bouwt en getest is, zorgt CD ervoor dat de goedgekeurde code automatisch wordt uitgerold naar een test- of stagingomgeving. Continuous Deployment gaat nog een stapje verder. Bij deze strategie, worden nieuwe wijzigingen meteen gedeployed op productie.

In deze voorbereidingsopdracht ligt de focus vooral op CI. CD komt later in het traject nog aan bod.

## CI/CD in semester 4

Van ieder team verwachten we een of meerdere werkende CI/CD pipeline(s) en een onderbouwde CI/CD strategie. Gedurende Semester4, zullen we jullie mogelijkheden bieden om de pipeline uit te breiden met kwaliteitschecks. 

Je werkt daarmee gedurende het hele semester aan het aantonen van **leeruikomst 7**:

> **De student borgt iteratief dat de programmacode conform ontwerp is en continu voldoet aan kwaliteitsnormen die passend zijn voor het systeem. De student integreert en publiceert in teamverband continu een webapplicatie op een (cloud)platform. De student past een iteratief ontwikkelproces toe om in teamverband stap voor stap een product of oplossing te verbeteren op basis van feedback en evaluatie van eerdere versies.**

De komende lessen werken we in het bijzonder met deze indicatoren van leeruitkomst 7:

- **CI/CD is aantoonbaar teammatig ingericht:** pipeline stages (build/test/package/deploy), met zichtbare runs per PR/merge.  
- **Continu integreren gebeurt echt:** kleine commits, frequente merges, conflicts opgelost, main regelmatig bijgehaald; bewijs via Git history/PR-ritme.

Zie ook: [Leeruikomst 7](Leeruitkomsten-en-Rubriek#leeruitkomst-7--devops)

In de eerste twee lessen van Quality management werken we in de volgende stappen toe naar jullie eerste versie van CI/CD:

1. We inventariseren de omgeving die nodig is om je project te draaien.

2. We maken README's  die de basis vormen voor CI.

3. Iedereen krijgt de kans om individueel te oefenen met het bouwen van een CI pipeline.

4. We ontwerpen en implementeren met het projectteam een Continuous Integration strategie.

5. We breiden de Continuous Integration uit  naar Continuous Delivery of Continuous Deployment.

**De rol van de Lingo oefencodebase:**

Omdat niet iedereen tegelijk kan werken aan de pipeline voor jullie project, bieden we de mogelijkheid om individueel te oefenen met het Lingo project. Dit is niet verplicht maar we raden het je wel aan. Door zelf te oefenen, ben je beter in staat om de implementatie van iemand anders de beoordelen, verschillende mogelijkheden te overwegen en bereid je je voor op de *proeve van bekwaamheid* aan het einde van de Quality Management specialisatie.

## Voorbereiding voor de les

In de komende les werken we aan **Continuous Integration**.  
Daarbij is één vraag cruciaal:

> *Wat heeft een project nodig om te kunnen bouwen en testen — los van jouw laptop?*

Een CI pipeline draait namelijk niet op jouw machine, maar op een schone omgeving in de cloud.  
Om een goede pipeline te kunnen maken, moet je eerst begrijpen:

- wat jouw **lokale omgeving** is

- wat het **project nodig heeft** om te draaien, testen en bouwen

- wat het verschil is tussen **development** en **production builds**

In deze voorbereiding ga je dat **in kaart brengen**, nog zonder CI-configuratie te schrijven. 

## 

## :ledger: Portfolio voorbereiding

Het bouwen van een **CI/CD pipeline** is een **portfolio-item**.  
Dat betekent dat we niet alleen kijken *of* de pipeline werkt, maar ook:

- **wat jij hebt bijgedragen**

- **wat je hebt geleerd**

- **welke keuzes je hebt gemaakt**

- **welke feedback je hebt gekregen en verwerkt**

Om dit goed bij te houden, start je **nu al** met een portfolio-item.

### 

### Stap1: CI/CD als Story (met het team):

Jullie werken als team aan de CI/CD pipeline.  
Daarom behandelen we CI/CD ook als een **story** binnen Scrum.

- De **twee lessen over CI/CD** geven jullie een beeld van:
  
  - welke taken daarbij horen
  
  - hoe je dit kunt opsplitsen

- Later kunnen jullie deze taken:
  
  - onder de CI/CD story hangen
  
  - verdelen binnen het team

**Voor nu** maak je met je team:

- **één CI/CD story** op jullie sprintboard

### 

### Stap 2:  Portfolio-item aanmaken (individueel)

Iedere student maakt **zelf** een portfolio-item aan.

Maak een nieuwe activiteit aan van het type story. Geen hem deze naam: 

`Sprint 1 – Story <nummer> – CI/CD`.

### Inhoud van het portfolio-item

Voeg in dit portfolio-item een **vrij tekstveld** toe waarin je:

1. De antwoorden op deze **voorbereidingsopdracht** vastlegt
   
   - je lokale omgeving
   
   - jouw onderzochte onderdeel (frontend/backend)

2. Bijhoudt:
   
   - wat je leert over CI/CD, omgevingen en build pipelines
   
   - welke feedback je krijgt (van teamgenoten of docenten)
   
   - wat je met die feedback doet

Dit portfolio-item groeit dus **mee** met het werk dat je aan CI/CD doet.

## Opdracht:

## Deel 1 – Jouw lokale omgeving (individueel)

**Doel:** bewustwording van je eigen ontwikkelomgeving

Breng je **lokale omgeving** in kaart. Noteer concreet:

- Besturingssysteem
  
  - (bijv. Windows 11, macOS, Linux)

- Java-versie(s)
  
  - output van:

```bash
java -version
javac -version
```

Wat is het verschil tussen java en javac?

Wat gebeurt er als je deze commando's in een windows/bash terminal uitvoert en wat gebeurt er als je deze in IntelliJ-terminal uitvoert? Is daar verschil tussen? Kan daar verschil tussen zijn? Wat houdt dit in?

- Maven-versie
  
  - output van:

```bash
mvn -version
```

- Node-versie
  
  - output van:

```bash
npm -v
```

### Reflectievragen (kort beantwoorden)

- Welke van deze tools heb je **zelf geïnstalleerd**?

- Welke tools verwacht je dat **niet standaard** aanwezig zijn in een CI build environment?

- Wat zou er mis kunnen gaan als versies verschillen tussen teamleden?

## 

## Deel 2 – Teamopdracht: omgevingen inventariseren

Voor de volgende opdracht verdeel je de volgende onderdelen binnen je project team:  

- **Lingo frontend en backend**

- **Project frontend en backend**

Iedere student onderzoekt één onderdeel. We delen later de resulaten met de klas en met het team.

## Deel 3 – Onderzoek per onderdeel

Voor jouw toegewezen onderdeel beantwoord je de volgende vragen.

### 1. Benodigde omgeving

Wat heeft dit onderdeel nodig om te **kunnen draaien en bouwen**?

- Programmeertaal / runtime (bijv. Java, Node)

- Tooling (bijv. Maven, npm)

- Versies (indien te achterhalen)

- Overige afhankelijkheden
  
  - environment variables
  
  - configuratiebestanden
  
  - services (bijv. database, API)
  
  Baseer je antwoord op:

- `README`

- `pom.xml`

- `package.json`

- scripts

- documentatie in de repo

### 2. Testen

Hoe worden de **tests** uitgevoerd?

- Hoe start je de tests lokaal?

- Welke tool draait de tests?

- Zijn er meerdere soorten tests (bijv. unit / integration)?

- Wat gebeurt er als een test faalt?

Noteer de **exacte commando’s**.

### 3. Build: development vs production

Onderzoek of er verschil is tussen:

- een **development build**

- een **production build**

Beantwoord:

- Bestaan er verschillende build-commando’s?

- Wat is het doel van elke build?

- Wat is het resultaat van de build?
  
  - (bijv. artifact, bundle, jar, static files)

- Waarom zou je **niet altijd** dezelfde build willen gebruiken?

Als er **geen expliciet verschil** is:

- noteer dat ook

**Bonus opdracht:**

Als er voor jouw onderdeel geen verschil is tussen een *dev build* en een *prod build*, onderzoek dan of het framework de mogelijkheid biedt om een verschil te maken. Wat is het voordeel?
