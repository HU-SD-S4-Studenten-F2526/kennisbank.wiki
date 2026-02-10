# TLDR: dit moet je voorbereid hebben:

- [ ] Opdracht 1&2 onder branch `[jouw-naam]-gherkin`:
  - Maak `/docs/requirements.md` aan met daarin alle functionele eisen
  - Maak `src/test/resources/features/lingo.feature` aan met 2 requirements met goede dekking uitgewerkt
- [ ] Opdracht 3: branch `[jouw-naam]-domein`Een **klassendiagram** (UML) van het Lingo-domein `/docs/domeinmodel.md` met toelichting
- [ ] Portfolio item **introductieweek - requirements**
- [ ] Portfolio item **introductieweek - domein**

# Introductieweek – Lingo 🎯

Gedurende **heel Semester 4** gebruiken we **Lingo** als voorbeeld- en oefen-codebase.  
In de introductieweek checken we waar je staat ten opzichte van de in **Semester 3** geleerde principes, zodat we daarop kunnen voortbouwen.

Je vindt de spelregels en technische specificaties hier:

👉 **[Lingo Specificaties](Lingo)**

Weet je niet meer hoe Lingo precies werkt?  
Bekijk dan deze aflevering:  
https://www.youtube.com/watch?v=oSapSqxUjXM

---

## Werkwijze & voorbereiding

### Repository & samenwerken

- We werken in de **classroom repository** die je in les 1 met je team hebt geaccepteerd
- Je werkt **individueel** aan **opdracht 1 t/m 3**
- Voor elke (set van) opdracht(en) maak je een **aparte branch**
- De naam van je branch bestaat uit je **naam + het onderwerp**

**Branch-namen:**

- Opdracht **1 & 2 – Acceptance Criteria & Gherkin**  
  `[jouw-naam]-gherkin`

- Opdracht **3 – Domeinmodel**  
  `[jouw-naam]-domein`

- Als je een opdracht hebt afgerond:
  
  - maak je een **Pull Request (PR)** naar `main`

---

### Verwachting bij les 2 van de introductieweek

Aan het begin van les 2 verwachten we dat je:

- ✅ **Twee PR’s** hebt aangemaakt:
  - één voor **opdracht 1 & 2**
  - één voor **opdracht 3**
- :ledger: **Twee portfolio items**
  - introductieweek - requirements
  - introductieweek - domein
- Deze voorbereiding is nodig om:
  - **essentiële feedback** te ontvangen
  - je **tweede portfolio-item** compleet te maken
- ❗ Ben je afwezig?
  - Meld je **afwezigheid**
  - Bespreek hoe je **gemiste informatie, samenwerking en feedback** inhaalt

---

## Deel 1 – Specificaties opstellen

In dit deel ga je functionele eisen uit de Lingo-opdracht vertalen naar **duidelijke, testbare specificaties**.

We werken stap voor stap van:

> **Eisen → Acceptance Criteria → Gedrag → Gherkin-scenario’s → API → Domeinmodel**

---

## Opdracht 1 – Acceptance Criteria opstellen

**Werk in branch:** `[jouw-naam]-gherkin`

### Doel

Je leert functionele eisen herkennen en vertalen naar **acceptance criteria** die aangeven wanneer functionaliteit “af” is.

---

### Stap 1 – Eisen herkennen

Lees [de Lingo-opdrachtbeschrijving](Lingo) zorgvuldig door en:

- Onderstreep / arceer **functionele eisen**
- Laat technische details (Spring, database, classes) buiten beschouwing
- Schrijf alle eisen (requirements) in `/docs/requirements.md` en commit die naar je branch

**Voorbeelden van eisen:**

- Een speler kan meerdere spellen tegelijk spelen
- Een spel start altijd met een 5-letterwoord
- Een ongeldige raadpoging telt als poging
- Het spel eindigt wanneer een woord niet binnen 5 pogingen is geraden

---

### Stap 2 – Acceptance Criteria formuleren

Schrijf de eisen uit als acceptance criteria in checklist-vorm.

**Richtlijnen:**

- Vanuit gebruikers- of systeemgedrag
- Testbaar
- Geen technische termen

**Voorbeeld:**

```md
[ ] Een speler kan meerdere spellen tegelijk actief hebben  
[ ] Bij de start van een ronde wordt de eerste letter van het woord getoond  
[ ] Een raadpoging met een fout aantal letters is ongeldig  
[ ] Een ongeldige raadpoging telt mee als poging  
[ ] Na het correct raden van een woord wordt de score verhoogd  
[ ] Het spel eindigt wanneer een woord niet binnen 5 pogingen is geraden  
```

### Opdracht 2 – Gherkin & user flows

**Werk in dezelfde branch:** `[jouw-naam]-gherkin`

### Doel

Je schrijft **features en scenario’s** voor Lingo met behulp van **Gherkin**, gebaseerd op Specification by Example en BDD.

📚 Frisse kennis nodig?  
Bekijk eerst:  
[Specificaties-opstellen](Specificaties-opstellen)

---

### Opdracht

- Selecteer **2 requirements** uit het spel (dit zijn je *features*)

- Werk **een dekkend aantal scenario’s** uit, denk aan:
  
  - happy flow
  
  - alternatieve / negatieve scenario’s

- Gebruik correcte Gherkin-syntax

📁 Maak in je startproject:

`src/test/resources/features/lingo.feature`

✅ Check [de criteria op de kennisbank](Criteria#gherkin)

➡️ **Klaar met opdracht 1 & 2?**  
Maak een **Pull Request** van branch `[jouw-naam]-gherkin`.

---

### :ledger: Portfolio item – *introductieweek – requirements*

*(Lingo opdracht 1 & 2)*

#### Stap 1 – Ga naar de juiste plek

1. Ga naar **Portflow**

2. Open de **S4-collectie**

3. Zet rechtsboven de weergave van **“Bewijsweergave”** naar **“Activiteiten”**

4. Zoek de activiteit **Story**

---

#### Stap 2 – Voeg bewijs toe

1. Klik bij **Story** op **“Voeg bewijs toe”**

2. Kies als type bewijs **“Vrije tekst”**

3. Geef het bewijs de naam:  
   **`introductieweek – requirements`**

---

#### Stap 3 – Inhoud van het bewijs

1. Copy/paste **de link naar je Pull Request** van **Lingo opdracht 1 & 2** in het tekstveld

2. Voeg kort context toe, zodat duidelijk is:
   
   - wat je hebt uitgewerkt;
   
   - waar deze PR over gaat;
   
   - wat jouw bijdrage of aanpak was.

> Dit hoeft geen uitgebreid verslag te zijn, maar wel voldoende context om te begrijpen *wat er beoordeeld wordt*.

---

#### Stap 4 – Leeruitkomsten controleren (onder *Bewijsdetails*)

1. Bekijk de leeruitkomsten via **[Leeruitkomsten-en-Rubriek](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Leeruitkomsten-en-Rubriek)**

2. Beantwoord voor jezelf de vraag:  
   **Bij welke leeruitkomst(en) horen Lingo opdracht 1 & 2?**

3. Standaard staat de leeruitkomst vaak op **“Realiseren”**

4. Sta hier bewust bij stil:
   
   - Klopt dit inhoudelijk voor deze opdrachten?

5. Zo niet:
   
   - **Pas de gekoppelde leeruitkomst(en) aan** onder **Bewijsdetails**

---

#### Stap 5 – Bewijstekst versterken

Breid je bewijstekst uit zodat duidelijk wordt **waarom dit bewijs bij de gekozen leeruitkomst(en) hoort**.

Gebruik steeds deze denkvraag:

> *“Als ik docent zou zijn, wat zou ik hier willen zien  
> om te begrijpen dat deze leeruitkomst wordt aangetoond?”*

Denk bijvoorbeeld aan:

- gemaakte keuzes in requirements en acceptatiecriteria;

- onderbouwing daarvan;

- hoe dit past bij de leeruitkomst(en);

- wat dit zegt over jouw manier van werken.

---

## Opdracht 3 - Domeinmodel (klassediagram) maken

**Werk in branch:** `[jouw-naam]-domein`

In deze opdracht ga je een **domeinmodel** (klassendiagram) maken van de Lingo-applicatie.  
Het doel is dat je leert **denken in domeinobjecten**: welke concepten spelen een rol in het spel, wat is hun verantwoordelijkheid, en hoe hangen ze samen?

> **Tip:** Een goed domeinmodel helpt je straks bij:
> 
> - het ontwerpen van je API (resources + endpoints),
> - het schrijven van logica (domain rules),
> - het maken van een datamodel (JPA/relaties),
> - en het schrijven van tests met realistische scenario’s.

---

### Voorbereiding: hoe kom je tot een goed domeinmodel?

#### Stap 0 – Lees & brainstorm (eerst denken, dan tekenen)

1. Lees [de **Lingo-specificaties**](Lingo) nog één keer goed door.
2. Doe een korte brainstorm (5–10 minuten):
   - Welke **objecten/zelfstandige naamwoorden** kom je tegen?
   - Welke “dingen” bestaan er in het spel?
   - Welke dingen veranderen door acties (gok doen, ronde starten, score omhoog)?

Schrijf je brainstorm als ruwe lijst op (nog geen UML, nog geen perfectie).

Voorbeelden van woorden die vaak terugkomen:

- game, round, guess, word, score, feedback, attempt, hint, state

---

### Stap 1 – Kies een tool

Kies één manier om je domeinmodel te tekenen:

- https://www.umletino.com/umletino.html
- PlantUML
- Of je eigen tool

> Zorg dat je exporteert naar een bestand dat je in GitHub kunt zetten (png/pdf/puml).

---

### Stap 2 – Bepaal de reikwijdte (scope)

Voordat je klassen tekent, bepaal je wat je **wel** en **niet** meeneemt.

1. Open het startproject in IntelliJ.
2. Bepaal: *wat hoort bij het domein van Lingo (het spel) en wat niet?*

**Modelleer wél (domeinconcepten):**

- Spelverloop (game, round, attempts)
- Regels voor hints en feedback
- Score en puntenberekening
- Raadpogingen + validatie (ongeldig / geldig)

**Modelleer níet (infrastructuur/techniek):**

- Controllers
- Spring annotations
- Repositories
- Database tabellen
- HTTP request/response DTO’s

---

### Stap 3 – Bepaal de klassen (van brainstorm naar UML)

Je gaat je brainstorm nu ordenen naar **klassen**.

#### 3A – Kies je centrale domeinobject

In elk domein zit meestal één object dat “het spel bestuurt”.

- Welk object is het **centrale domeinobject**?
- Zet dit object **bovenaan** in je domeinmodel.

> In Lingo is dat vaak `Game` (het spelverloop), maar je moet dat kunnen beargumenteren.

Schrijf onder je diagram (of in je document) 2 zinnen:

- *Het centrale domeinobject is … omdat …*

#### 3B – Werk per klasse uit

Maak nu per klasse een mini-specificatie:

- **Entiteiten** (bijv. `Game`, `Round`, `Guess`)
- **Attributen** (bijv. `score: int`, `wordLength: int`)
- **Methoden / public interfaces** (optioneel, maar nuttig als je al regels ziet)

---

### Stap 4 – Leg relaties (het “waarom” van je model)

Nu ga je de relaties tekenen en erbij uitleggen.

#### 4A – Associaties (verbindingen)

Voorbeeldvragen:

- Heeft een `Game` meerdere `Rounds`?

- Hoort een `Guess` bij precies één `Round`?

#### 4B – Generalisatie / erfelijkheid

- Gebruik dit alleen als er echt sprake is van “is-a”.
  
  - Bijvoorbeeld: als je verschillende types guesses of feedbacks modelleert.

> **Belangrijk:** Noteer bij elke relatie de multipliciteit (1..1, 1..*, 0..1, etc.).

---

### Stap 5 – Voeg access modifiers toe

Voeg access modifiers toe als je dit nog niet gedaan hebt:

- `+` public

- `-` private

- `#` protected

> Tip: Begin met attributen meestal als `private (-)`.

---

### Stap 6 – Exporteer & voeg toe aan GitHub

1. Exporteer je domeinmodel (png/pdf of PlantUML-bestand).
2. Schrijf alle eisen (requirements) in `/docs/domeinmodel.md` en commit die naar je branch

---

### Wat lever je op?

Je levert minimaal op:

- Een **klassendiagram** (UML) van het Lingo-domein `/docs/domeinmodel.md`

- Een korte toelichting (max 10 regels) met:
  
  - je **centrale domeinobject**
  
  - je **scope** (in/out)
  
  - 2 keuzes die je hebt gemaakt (bijv. waarom compositie, waarom deze klassen)

---

### Checklist (zelfcontrole vóór je inlevert)

- [ ] Ik heb eerst de specificaties gelezen en gebrainstormd

- [ ] Ik heb een centrale domeinklasse gekozen en bovenaan gezet

- [ ] Ik heb scope bepaald (wel/niet modelleren)

- [ ] Ik heb klassen met attributen (en evt. methoden)

- [ ] Relaties zijn correct + multipliciteiten staan erbij

- [ ] UML-symbolen kloppen

- [ ] Access modifiers zijn toegevoegd

- [ ] Diagram is geëxporteerd en in GitHub geplaatst

➡️ **Klaar met opdracht 3?**  
Maak een **Pull Request** van branch `[jouw-naam]-domein`.

---

### :ledger: Portfolio item – *introductieweek – domein*

*(Lingo opdracht 3)*

#### Stap 1 – Ga naar de juiste plek

1. Ga naar **Portflow**

2. Open de **S4-collectie**

3. Zet de weergave op **“Activiteiten”**

4. klikt op "Nieuwe activiteit plannen".

5. Geef de activiteit de naam: `introductieweek – domein`

6. Koppel leeruitkomst 6: Realiseren

![Activiteit-Story-Maken-Update-nieuwe-activiteit-maken-2.png](C:\Users\annet.boog\semester4\kennisbank.wiki\Activiteit-Story-Maken-Update-nieuwe-activiteit-maken-2.png)

#### Stap 2 – Inhoud van het bewijs

1. Er is nu een nieuwe activiteit aangemaakt in Portflow.

2. Klik daar op "Bewijs toevoegen" en kies voor "Vrije tekst".

3. Copy/paste **de link naar je Pull Request** van **Lingo opdracht 3** naar het vrije teksveld

4. Beschrijf kort:
   
   - hoe je het domeinmodel hebt opgezet;
   
   - welke kernconcepten je hebt gekozen;
   
   - hoe dit model past bij Lingo als systeem.

---

#### Stap 4 – Leeruitkomsten controleren (onder *Bewijsdetails*)

1. Bekijk de leeruitkomsten via **[Leeruitkomsten-en-Rubriek](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Leeruitkomsten-en-Rubriek)**

2. Beantwoord voor jezelf de vraag:  
   **Bij welke leeruitkomst(en) hoort deze domeinopdracht?**

3. Controleer welke leeruitkomst nu gekoppeld is onder **Bewijsdetails**

---

#### Stap 5 – Bewijstekst versterken

Maak kort expliciet **waarom voldoet jouw bewijs aan de criteria voor een domeinmodel?**.

Gebruik opnieuw de kernvraag:

> *“Wat moet een docent hier zien om te begrijpen  
> dat ik deze leeruitkomst daadwerkelijk aantoond?”*

De criteria vind je hier: [Criteria · HU-SD-S4-Studenten-F2526/kennisbank Wiki · GitHub](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Criteria#klasse-diagram)

---