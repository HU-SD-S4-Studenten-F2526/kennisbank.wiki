# Lingo – Werken met een bestaande codebase 🧩

In deze module werk je met een **bestaande Lingo-codebase**.  
De code compileert, maar is **bewust onvolledig** gemaakt.

In de codebase zitten **gaten**: methodes waarvan de implementatie ontbreekt.  
Deze gaten ga je **stap voor stap** aanvullen.

Dat doen we verdeeld over **drie opdrachten**:

---

## Overzicht van de opdrachten

### Opdracht 1 – Unit testen & domein

Je werkt aan de **domeinlaag** van het spel (zoals `Feedback`, `Round` en `Game`).

- Je leert gedrag af te leiden uit spelregels
- Je schrijft **unit tests vóór de implementatie**
- Je vult de gaten **test-driven**

### Opdracht 2 – JPA

Je breidt de codebase uit met **persistency**:

- JPA-annotaties
- Entities en repositories
- Opslaan en ophalen van speldata

### Opdracht 3 – Controllers

Je ontsluit de applicatie via HTTP:

- REST controllers
- Request/response modellen
- Koppeling tussen controller en domein

---

## Werkwijze (voor alle opdrachten)

- Je werkt **individueel**
- Je werkt in je **eigen branch**
- Je commit **klein en vaak**

Later vergelijken jullie in het team de oplossingen en kiezen jullie gezamenlijk de beste aanpak.

---

## Branchnaam

Maak een branch vanaf `main` met de naam:

```text
<jouw-naam>-lingo-opdracht
```

## Gaten in de codebase

In **alle opdrachten** geldt:

- In meerdere klassen ontbreekt implementatie

- Deze plekken herken je aan `// TODO`

- De methode bestaat al, maar doet nog niets

Voorbeeld:

`private static List<Mark> generateMarks(String solution, Attempt attempt) {    // TODO: implement generateMarks    return new ArrayList<>(); }`

### Alle TODO’s bekijken in IntelliJ

IntelliJ heeft een handige functie om **alle TODO’s in het project** te zien:

1. Kijk in het menu aan de **linkerkant**

2. Open **TODO**

3. Zie je dit menu nog niet?
   
   - Klik op **… (More tool windows)**
   
   - Kies **TODO**

Zo krijg je een overzicht van **alle plekken waar werk te doen is**.

---

## Opdracht 1 – Unit testen & domein 🧪

### Doel

In deze opdracht leer je:

- domeingedrag af te leiden uit spelregels

- unit tests te schrijven als **specificatie**

- ontbrekende implementaties test-driven te vullen

## 🔽 Volgorde van werken (belangrijk)

Je werkt in deze volgorde:

1. `Feedback`

2. `Round`

3. `Game`

Je gaat **niet door** naar een volgende klasse zolang:

- de tests niet groen zijn

- je niet begrijpt waarom de tests slagen



## Stap 1 – Feedback

In de klasse `Feedback` ontbreekt de implementatie van:

```java
private static List<Mark> generateMarks(String solution, Attempt attempt) {
    // TODO: implement generateMarks
    return new ArrayList<>();
}
```

Je gaat deze methode **test-driven** implementeren.

De spelregels van Lingo vind je hier:

[https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Lingo](Lingo)

---

---

## Werkwijze – Test Driven (stap voor stap)

Voor de eerste **twee tests** volg je **exact** deze stappen.

### Test 1 – Perfecte poging (alles CORRECT)

#### Stap 1: Lees het gedrag

- De poging is geldig

- De poging is exact gelijk aan het te raden woord

- Verwachting: **alle letters zijn CORRECT**

#### Stap 2: Schrijf de test (deze faalt nog)

Maak een nieuwe testklasse `FeedbackTest`.



```java
@Test
void generateMarks_allCorrect_whenAttemptMatchesSolution() {
    Attempt attempt = new Attempt("groep", true);
    Feedback feedback = Feedback.createFeedback(attempt, "groep");

    assertEquals(
        List.of(
            Mark.CORRECT,
            Mark.CORRECT,
            Mark.CORRECT,
            Mark.CORRECT,
            Mark.CORRECT
        ),
        feedback.getMarks()
    );
}
```

Run de test  
De test **faalt** (dat is goed!)

---

#### Stap 3: Minimale implementatie

Ga nu pas naar `generateMarks`.

Implementeer **net genoeg** code om deze test te laten slagen.

- Negeer andere scenario’s

- Denk niet vooruit

- Maak de oplossing zo klein mogelijk

Run de test opnieuw  
De test is **groen**

---

### Test 2 – Letter komt voor maar op andere plek (PRESENT)

#### Stap 1: Lees het gedrag

- De poging is geldig

- Sommige letters zitten in het woord, maar op een andere plek

- Verwachting: mix van `CORRECT`, `PRESENT` en `ABSENT`

#### Stap 2: Schrijf de test

```java
@Test
void generateMarks_marksPresentAndAbsentCorrectly() {
    Attempt attempt = new Attempt("gerst", true);

    Feedback feedback = Feedback.createFeedback(attempt, "groep");

    assertEquals(
        List.of(
            Mark.CORRECT, // g
            Mark.PRESENT, // e
            Mark.PRESENT, // r
            Mark.ABSENT,  // s
            Mark.ABSENT   // t
        ),
        feedback.getMarks()
    );
}
```

Run de test  
De test **faalt**

---

#### Stap 3: Breid de implementatie uit

- Pas `generateMarks` aan

- Zorg dat **beide tests** slagen

- Houd de code leesbaar

Run alle tests  
Alles is **groen**

---

## Wat doe je hierna?

Nu ga je **zelfstandig** verder met testen voor `Feedback`.

Denk o.a. aan:

- Ongeldige pogingen

- Dubbele letters

- Letters die vaker in de poging voorkomen dan in de oplossing

- Hoofdletters vs kleine letters

Pas **daarna** ga je verder met:

- `Round`

- `Game`

## Opdracht 2 – JPA & relationele persistentie 🗄️

### Doel

In deze opdracht leer je:

- hoe domeinobjecten worden opgeslagen met **JPA**
- hoe **relaties** (`@OneToMany`, `@Embedded`, `@Enumerated`) werken
- hoe je database-structuur **afleidt uit je domein**
- waarom bepaalde annotaties **nodig** zijn (en andere niet)

Je werkt **stap voor stap**, net als bij TDD:

>  Elke stap moet werken voordat je doorgaat
> 
> 
>  *Je moet kunnen uitleggen waarom de mapping correct is*
> 

---

## 🔽 Volgorde van werken (belangrijk)

Je werkt in **exact deze volgorde**:

1. `Attempt` (value object)
2. `Feedback`
3. `Round`
4. `LingoTrainer`

Je gaat **niet door** naar een volgende klasse zolang:

- de applicatie niet start met JPA
- de database tabellen niet correct worden aangemaakt
- je niet begrijpt hoe de mapping eruitziet

---

## Randvoorwaarden

- Gebruik **Hibernate + JPA**
- Gebruik een **in-memory database** (H2)
- Zet `spring.jpa.hibernate.ddl-auto=create-drop`
- Zet SQL logging aan (`show-sql=true`)

---

## Stap 1 – Attempt als Value Object 

### Context

`Attempt` is een **record**:

```java
publicrecordAttempt(String attempt, boolean isValid) {
}

```

Eigenschappen:

- Heeft **geen eigen identiteit**
- Bestaat **alleen binnen Feedback**
- Wordt **niet los opgeslagen**

### Opdracht

1. Maak `Attempt` **persistent** binnen `Feedback`
2. Zorg dat:
    - er **geen aparte tabel** voor `Attempt` komt
    - de velden **wel** in de tabel van `Feedback` staan

 **Hint:**

Dit is een klassiek *Value Object* in JPA.

---

### Verwachting

- Je gebruikt `@Embeddable` en `@Embedded`
- De tabel `feedback` bevat kolommen voor:
    - `attempt`
    - `is_valid`

 Start de applicatie

 Bekijk de gegenereerde tabel

 Verklaar hardop waarom er **geen attempt-tabel** is

---

## Stap 2 – Feedback als Entity 

### Context

`Feedback` bevat:

- een `Attempt`
- een lijst `List<Mark>`
- een eigen `id`

```java
@Entity
publicclassFeedback {
@Embedded
private Attempt attempt;

private List<Mark> marks;

@Id
@GeneratedValue
private Long id;
}

```

### Problemen (bewust!)

- `List<Mark>` kan **niet automatisch** gemapt worden
- `Mark` is een `enum`
- JPA weet niet hoe dit opgeslagen moet worden

---

### Opdracht

1. Maak `Feedback` correct persistent
2. Zorg dat:
    - `Mark` **leesbaar** in de database staat
    - de volgorde van marks behouden blijft
    - er **geen extra entiteit** voor `Mark` ontstaat

**Hint:**

Je hebt hier een **converter** nodig.

---

### Verwachting

- Je gebruikt `@Convert`
- Je implementeert een `AttributeConverter`
- In de database zie je **één kolom** voor marks

Start de applicatie

Inspecteer de tabel `feedback`

Leg uit waarom `@ElementCollection` hier **niet** is gekozen

---

## Stap 3 – Round & One-To-Many 🔁

### Context

Een `Round`:

- heeft **één oplossing**
- heeft **meerdere Feedback-pogingen**
- beheert de levenscyclus van die pogingen

```java
@Entity
publicclassRound {

@OneToMany(cascade = CascadeType.ALL)
private List<Feedback> attempts;
}

```

### Opdracht

1. Map de relatie tussen `Round` en `Feedback`
2. Zorg dat:
    - Feedback **niet kan bestaan zonder Round**
    - verwijderen van Round ook Feedback verwijdert
    - de database **geen join-tabel** gebruikt

 **Hint:**

Denk na over **ownership** van de relatie.

---

### Verwachting

- Je gebruikt `@OneToMany`
- Je kiest bewust voor `@JoinColumn`
- Je begrijpt het verschil met `mappedBy`

Start de applicatie

Bekijk de tabellen

Leg uit waar de foreign key staat en waarom

---

## Stap 4 – LingoTrainer & Aggregates 

### Context

`LingoTrainer` is de **aggregate root**:

- Beheert meerdere `Round`s
- Bepaalt spelstatus
- Is het **enige object** dat van buitenaf wordt opgeslagen

```java
@Entity
publicclassLingoTrainer {

@OneToMany(cascade = CascadeType.ALL)
private List<Round> rounds;

@Enumerated(EnumType.STRING)
private GameStatus status;
}

```

---

### Opdracht

1. Map `LingoTrainer` als root entity
2. Zorg dat:
    - alle rounds automatisch mee worden opgeslagen
    - de status **leesbaar** in de database staat
    - de objectstructuur intact blijft bij laden

**Hint:**

Denk aan *Aggregate Design* en *Cascade Rules*.

---

### Verwachting

- Je gebruikt `CascadeType.ALL` bewust
- Je gebruikt `@Enumerated(EnumType.STRING)`
- Je kunt één `LingoTrainer` opslaan en later **volledig reconstrueren**

Schrijf een simpele repository test

* Sla een game op

* Laad hem opnieuw

* Controleer:
- rounds
- attempts
- feedback
- status

---

## Reflectievragen (verplicht)

Beantwoord schriftelijk:

1. Waarom is `Attempt` **geen Entity**?
2. Wat zou er misgaan zonder `CascadeType.ALL`?
3. Waarom is `EnumType.STRING` beter dan `ORDINAL`?
4. Welke klasse is de **aggregate root** en waarom?
