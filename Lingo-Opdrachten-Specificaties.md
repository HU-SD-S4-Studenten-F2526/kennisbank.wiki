# Introductieweek – Lingo 🎯

Gedurende **heel Semester 4** gebruiken we **Lingo** als voorbeeld- en oefen codebase.  
In de introductieweek checken we waar je staat ten opzichte van de in **Semester 3** geleerde principes, zodat we daarop kunnen voortbouwen.

Je vindt de spelregels en technische specificaties hier:

👉 **[Lingo Specificaties](Lingo-Specificaties)**

Weet je niet meer hoe Lingo precies werkt?  
Bekijk dan deze aflevering:  
https://www.youtube.com/watch?v=oSapSqxUjXM

---

## Werkwijze & voorbereiding

### Repository & samenwerken

- We werken in de **classroom repository** die je in les 1 met je team hebt geaccepteerd
- Je werkt **individueel** aan **opdracht 1 t/m 4**
- Voor elke (set van) opdracht(en) maak je een **aparte branch**
- De naam van je branch bestaat uit je **naam + het onderwerp**

**Branch-namen:**

- Opdracht **1 & 2 – Acceptance Criteria & Gherkin**  
  `[jouw-naam]-gherkin`

- Opdracht **3 – Domeinmodel**  
  `[jouw-naam]-domein`

- Opdracht **4 – API contract**  
  `[jouw-naam]-api`

- Als je een opdracht hebt afgerond:
  
  - maak je een **Pull Request (PR)** naar `main`

---

### Verwachting bij les 2 van de introductieweek

Aan het begin van les 2 verwachten we dat je:

- ✅ **Drie PR’s** hebt aangemaakt:
  - één voor **opdracht 1 & 2**
  - één voor **opdracht 3**
  - één voor **opdracht 4**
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

Lees de Lingo-opdrachtbeschrijving zorgvuldig door en:

- Onderstreep / arceer **functionele eisen**
- Laat technische details (Spring, database, classes) buiten beschouwing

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
https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Specificaties-opstellen

---

### Opdracht

- Selecteer **2 user flows** uit het spel (dit zijn je *features*)

- Werk **alle scenario’s** uit:
  
  - happy flow
  
  - alternatieve / negatieve scenario’s

- Gebruik correcte Gherkin-syntax

📁 Maak in je startproject:

`src/test/resources/features/trainer.feature`



➡️ **Klaar met opdracht 1 & 2?**  
Maak een **Pull Request** van branch `[jouw-naam]-gherkin`.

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

1. Lees de **Lingo-specificaties** nog één keer goed door.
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

#### 4B – Aggregaties / composities

- **Compositie** gebruik je als het onderdeel niet kan bestaan zonder het geheel.
  
  - Bijvoorbeeld: een `Round` bestaat niet zonder `Game`.

#### 4C – Generalisatie / erfelijkheid

- Gebruik dit alleen als er echt sprake is van “is-a”.
  
  - Bijvoorbeeld: als je verschillende types guesses of feedbacks modelleert.

> **Belangrijk:** Noteer bij elke relatie de multipliciteit (1..1, 1..*, 0..1, etc.).

---

### Stap 5 – Gebruik de juiste lijnen/symbolen

Zorg dat je diagram **UML-correct** is:

- Associatie: lijn

- Compositie: gevulde ruit

- Aggregatie: lege ruit

- Erfelijkheid: pijl met open driehoek

- Multipliciteit bij de uiteinden

---

### Stap 6 – Voeg access modifiers toe

Voeg access modifiers toe als je dit nog niet gedaan hebt:

- `+` public

- `-` private

- `#` protected

> Tip: Begin met attributen meestal als `private (-)`.

---

### Stap 7 – Exporteer & voeg toe aan GitHub

1. Exporteer je domeinmodel (png/pdf of PlantUML-bestand).

2. Voeg het toe aan je repository in een map zoals:
   
   - `/docs/domain-model/`
   
   - of `/docs/uml/`

---

### Wat lever je op?

Je levert minimaal op:

- Een **klassendiagram** (UML) van het Lingo-domein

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



## Opdracht 4 – API contract

**Werk in branch:** `[jouw-naam]-api`

### Doel

Beschrijf het **API contract** van de Lingo trainer.

---

### Wat beschrijf je?

- Resources (zelfstandige naamwoorden)

- Endpoints + HTTP-methods

- Requests & responses

- Statuscodes

📁 Maak in je startproject:

`docs/api.md`

Gebruik deze template:

```
## 1. Resource Overzicht

Lijst van zelfstandige naamwoorden:

- [Resource 1]
- [Resource 2]

---

## 2. Endpoint Specificatie

### [Naam van Actie]

**Pad:**  
`/[resource]/:id`

**Methode:**  
`[HTTP-METHOD]`

***Doel:***

### Request

**Headers:**
- `Authorization: Bearer <token>`
- `Content-Type: application/json`

**Path Parameters:**
- `id` (`[type]`): [Beschrijving]

**Body (Velden & Typen):**

| Veld | Type | Verplicht | Beschrijving |
| :--- | :--- | :--- | :--- |
| [veldnaam] | [type] | [ja/nee] | [beschrijving] |

---

### Responses

**Mogelijke Statuscodes:**
- `200 OK`: [Reden]
- `201 Created`: [Reden]
- `400 Bad Request`: [Reden]
- `401 Unauthorized`: [Reden]
- `404 Not Found`: [Reden]

---

### Voorbeeld succesvol JSON Response

```json
{
  "veld": "waarde"
}
```

### Uitgewerkt Voorbeeld: Gebruikersprofiel Bijwerken

**Pad:**  
`/users/:id`

**Method:**  
`PATCH`

**Doel:**  
Het gedeeltelijk bijwerken van een speler.

---

#### Request Body

| Veld      | Type    | Verplicht | Beschrijving                    |
| --------- | ------- | --------- | ------------------------------- |
| username  | String  | Nee       | De nieuwe naam van de gebruiker |
| is_active | Boolean | Nee       | Status van het account          |

---

#### Responses

#### Voorbeeld Request

`PATCH /v1/users/550e8400-e29b-41d4-a716-446655440000`

`{   "username": "Student_2026",   "is_active": true }`

---

#### Response (200 OK)

### Responses

**Mogelijke statuscodes:**

- **`200 OK`**  
  De gebruiker met het opgegeven ID bestaat en is succesvol (gedeeltelijk) bijgewerkt.  
  De response bevat de bijgewerkte representatie van de user.

- **`401 Unauthorized`**  
  De client is niet geauthenticeerd of het meegestuurde token is ongeldig of verlopen.

- **`404 Not Found`**  
  Er bestaat geen gebruiker met het opgegeven ID.  
  De resource `/v1/users/{id}` kan daarom niet worden bijgewerkt.

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "username": "Student_2026",
  "is_active": true,
  "created_at": "2025-09-01T10:15:30Z",
  "updated_at": "2026-02-09T14:42:11Z"
}
```

➡️ **Klaar met opdracht 4?**  
Maak een **Pull Request** van branch `[jouw-naam]-api`.
