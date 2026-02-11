# Voorbereidingsopdracht – CI & Omgevingen

## Theorie

[Continuous Integration (CI)](https://www.servicenow.com/nl/products/devops/what-is-continuous-integration.html) is een manier waarbij ontwikkelteams regelmatig kleine en beheersbare toevoegingen toevoegen in plaats van in één keer een grote wijzigingen. 

Deze veranderingen worden naar een centrale plaats gebracht, elke wijzing wordt hier gecontroleerd door geautomatiseerde tests en builds.

Zo zie je snel of iets stuk gaat en weet je zeker dat het project ook werkt buiten jouw eigen laptop. Dat is belangrijk, omdat een CI-pipeline niet draait op jouw lokale machine, maar in de cloud.

[Continuous Delivery (CD)](https://www.servicenow.com/nl/products/it-operations-management/what-is-continous-delivery.html) sluit aan op CI. Waar CI controleert of de code correct bouwt en getest is, zorgt CD ervoor dat de goedgekeurde code automatisch wordt uitgerold naar bijvoorbeeld een test of productieomgeving.
In deze voorbereidingsopdracht ligt de focus vooral op CI. CD komt later in het traject nog aan bod.

## Context

In de komende les werken we aan **Continuous Integration**.  
Daarbij is één vraag cruciaal:

> *Wat heeft een project nodig om te kunnen bouwen en testen — los van jouw laptop?*

Een CI pipeline draait namelijk **niet op jouw machine**, maar op een **schone omgeving** in de cloud.  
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

### CI/CD als Story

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

### Portfolio-item aanmaken (individueel)

Iedere student maakt **zelf** een portfolio-item aan.

Maak een nieuwe activiteit aan van het type story. Geen hem deze naam: 

`Sprint 1 – Story <nummer> – CI/CD`.

### Inhoud van het portfolio-item

Voeg in dit portfolio-item een **vrij tekstveld** toe waarin je:

1. De antwoorden op deze **voorbereidingsopdracht** vastlegt
   
   - je lokale omgeving
   
   - jouw onderzochte onderdeel (frontend/backend)

2. Beschrijft:
   
   - wat **jouw bijdrage** is aan de CI/CD pipeline
   
   - welke stappen jij hebt onderzocht, uitgewerkt of geïmplementeerd

3. Bijhoudt:
   
   - wat je **leert** over CI/CD, omgevingen en build pipelines
   
   - welke **feedback** je krijgt (van teamgenoten of docenten)
   
   - wat je met die feedback doet

Dit portfolio-item groeit dus **mee** met het werk dat je aan CI/CD doet.

---

## Opdracht:

## Deel 1 – Jouw lokale omgeving (individueel)

**Doel:** bewustwording van je eigen ontwikkelomgeving

Breng je **lokale omgeving** in kaart. Noteer concreet:

- Besturingssysteem
  
  - (bijv. Windows 11, macOS, Linux)

- Java-versie
  
  - output van:

```bash
java -version
```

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

## Deel 2 – Teamopdracht: omgevingen inventariseren

Voor de volgende opdracht verdeel je de volgende onderdelen binnen je project team:  

- **Lingo frontend**

- **Lingo backend**

- **Project frontend**

- **Project backend**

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

---

### 2. Testen

Hoe worden de **tests** uitgevoerd?

- Hoe start je de tests lokaal?

- Welke tool draait de tests?

- Zijn er meerdere soorten tests (bijv. unit / integration)?

- Wat gebeurt er als een test faalt?

Noteer de **exacte commando’s**.

---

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

Als er voor jouw onderdeel geen verschil is tussen een *dev build* en een *prod build* zou onderzoek dan of het framework de mogelijkheid biedt om een verschil te maken. Wat is het voordeel?
