# Lingo – Werken met een bestaande codebase 🧩

In deze module werk je met een **bestaande Lingo-codebase**.  
De code compileert, maar is **bewust onvolledig** gemaakt.

In de codebase zitten **gaten**: methodes waarvan de implementatie ontbreekt.  
Deze gaten ga je **stap voor stap** aanvullen.

Dat doen we verdeeld over **drie opdrachten**.

Bij het maken van de opdrachten heb je de [Lingo specificaties](Lingo) nodig.



> **Let op: voor deze opdrachten hebben jullie een nieuwe classroom nodig:** https://classroom.github.com/a/Nq1OJASu



Deze classroom bevat de implementatie van Lingo! met gaten. Deze gaan jullie opvullen in de komende opdrachten.

---

## Overzicht van de opdrachten

### :cow: Opdracht 4 – Unit testen & domein

Je werkt aan de **domeinlaag** van het spel (zoals `Feedback`, `Round` en `Game`).

- Je leidt gedrag af uit spelregels
- Je schrijft **unit tests vóór de implementatie**
- Je vult de gaten **test-driven**

### :sheep: Opdracht 5 – JPA

Je breidt de codebase uit met **persistency**:

- JPA-annotaties
- Entities en repositories
- Opslaan en ophalen van speldata

### :horse: Opdracht 6 – Controllers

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
<jouw-naam>-lingo-opdracht-<nr>
```

---

## Opdracht 4 – Unit testen & domein :cow:

### Doel

In deze opdracht leer je:

- domeingedrag af te leiden uit spelregels

- unit tests te schrijven als **specificatie**

- ontbrekende implementaties test-driven te vullen

### Gaten in de codebase

Voor deze opdracht geldt:

- In meerdere klassen ontbreekt implementatie

- Deze plekken herken je aan `// TODO`

- De methode bestaat al, maar doet nog niets

Voorbeeld:

```java
private static List<Mark> generateMarks(String solution, Attempt attempt) 
    { // TODO: implement generateMarks return new ArrayList<>(); 
}
```

#### Alle TODO’s bekijken in IntelliJ

IntelliJ heeft een handige functie om **alle TODO’s in het project** te zien:

1. Kijk in het menu aan de **linkerkant**

2. Open **TODO**

3. Zie je dit menu nog niet?
   
   - Klik op **… (More tool windows)**
   
   - Kies **TODO**

Zo krijg je een overzicht van **alle plekken waar werk te doen is**.

### 🔽 Volgorde van werken (belangrijk)

Je werkt in deze volgorde:

1. `Feedback`

2. `Round`

3. `Game`

Je gaat **niet door** naar een volgende klasse zolang:

- de tests niet groen zijn

- je niet begrijpt waarom de tests slagen

### Stap 1 – Feedback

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

### Idee achter TTD

Heel beknopt: Het idee achter TTD is om eerst een (falende) test te schrijven, en vervolgens pas de implementatie. In de praktijk blijkt vaak dat testen een nagedachte is en daarmee ook vergeten wordt. Door eerst je test te schrijven ga je ook beter nadenken over de testbaarheid van je oplossing. Binnen TTD ga je als volgt te werk:

- Bepaal het volgende kleine stukje functionaliteit / deelprobleem

- Schrijf een falende test die dit stukje test

- Schrijf een implementatie die de test (en alle testen tot dan toe) groen krijgt

- Herhaal totdat de functionaliteit naar behoren werkt

### Werkwijze – Test Driven (stap voor stap)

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

### Wat doe je hierna?

Nu ga je **zelfstandig** verder met testen voor `Feedback`.

Denk o.a. aan:

- Ongeldige pogingen

- Dubbele letters

- Letters die vaker in de poging voorkomen dan in de oplossing

- Hoofdletters vs kleine letters

Pas **daarna** ga je verder met:

- `Round`

- `Game` 

--- 

## Opdracht 5 - JPA & relationele persistentie :sheep:

### Doel

In deze opdracht pas je S3 kennis toe over:

- hoe domeinobjecten worden opgeslagen met **JPA**
- hoe **relaties** (@OneToMany, @Embedded, @Enumerated) werken
- waarom bepaalde annotaties **nodig** zijn (en andere niet)

Je werkt **stap voor stap**, net als bij TDD:

>  Elke stap moet werken voordat je doorgaat
> 
>  *Je moet kunnen uitleggen waarom de mapping correct is*

Je kunt hier je kennis ophalen: [JPA-en-Hibernate](JPA-en-Hibernate).

---

### 🔽 Volgorde van werken (belangrijk)

Je werkt in **exact deze volgorde**:

1. Attempt (value object)
2. Feedback
3. Round
4. LingoTrainer

Je gaat **niet door** naar een volgende klasse zolang:

- de applicatie niet start met JPA
- de database tabellen niet correct worden aangemaakt
- je niet begrijpt hoe de mapping eruitziet

---

### Randvoorwaarden

- Gebruik **Hibernate + JPA**

Optioneel:

- Zet spring.jpa.hibernate.ddl-auto=create-drop
- Zet SQL logging aan (show-sql=true)

### Stap 1 – Attempt als Value Object

**Context:**

`Attempt` is een record:

```java
public record Attempt(String attempt, boolean isValid) {

}
```

**Opdracht:**

1. Maak Attempt persistent binnen `Feedback`.
2. Zorg dat er **geen aparte tabel voor Attempt** komt, maar de velden wel in `feedback` staan.

**Hint:**

- Dit is een klassieke **Value Object**.
- Zoek de juiste JPA-annotatie om een object **in te bedden** in een entity.

**Reflectie:**

- Waarom zou Attempt geen Entity zijn?
- Welke annotatie gebruik je waarschijnlijk?

---

### Stap 2 – Feedback als Entity

**Context:**

```java
public class Feedback {
   private Attempt attempt;
   private List<Mark> marks;
   private Long id;
}
```

**Opdracht:**

1. Maak Feedback correct persistent.
2. Zorg dat:
   - `Mark` leesbaar in de database staat
   - De volgorde van `marks` behouden blijft
   - Er **geen extra entity voor Mark** ontstaat

**Hint:**

- `Mark` is een enum
- Een converter kan helpen

**Reflectie:**

- Waarom wil je geen aparte tabel voor `Mark`?
- Welke annotatie gebruik je waarschijnlijk bij de converter?

---

### Stap 3 – Round & One-To-Many

**Context:**

```java
public class Round {
   private List<Feedback> attempts;
}
```

**Opdracht:**

1. Map de relatie tussen Round en Feedback
2. Zorg dat:
   - Feedback niet kan bestaan zonder Round
   - Verwijderen van Round ook Feedback verwijdert
   - De database **geen join-tabel** gebruikt

**Hint:**

- Denk aan **ownership van de relatie**.
- Je hebt waarschijnlijk `cascade` en/of `orphanRemoval` nodig.

**Reflectie:**

- Waar staat de foreign key?
- Waarom staat hij daar en niet ergens anders?

---

### Stap 4 – LingoTrainer & Aggregates

**Context:**

```java
public class LingoTrainer {
   private List<Round> rounds;
   private GameStatus status;
}
```

**Opdracht:**

1. Map LingoTrainer als **root entity**
2. Zorg dat:
   - Alle rounds automatisch mee worden opgeslagen
   - De status leesbaar in de database staat
   - De objectstructuur intact blijft bij laden

**Hint:**

- Denk aan **Aggregate Design** en **cascade rules**.
- Enum leesbaarheid = `@Enumerated(EnumType.STRING)`

**Reflectievragen (laat een paar open):**

1. Waarom is Attempt geen Entity?
2. Wat zou er misgaan zonder cascading?
3. Welke klasse is de aggregate root en waarom?

---

## Opdracht 6 - Controllers :horse:

In deze opdracht pas je S3 voorkennis toe over:

- REST 

- Testen van je controller

Mocht deze kennis weggezakt zijn dan kun je dat ophalen op deze kennisbank:

:books: [HTTP & Rest](HTTP-&-Rest)

De applicatie moet nog via HTTP te benaderen zijn. De LingoController bestaat al, maar er ontbreken annotaties waardoor deze nog niet via HTTP te benaderen is.

### Stap 1: Begin met controller

Zorg er voor dat de lingo-controller luistert naar het pad '/lingo'. Zet de correcte annotaties waar ze horen

### Stap 2: Begin met een operatie

We beginnen met een relatief eenvoudige operatie: findAllGames.

### Stap 3: TTD, hoe ga je het testen?

Hoe ga je zometeen valideren dat je implementatie werkt? Hoe wil je blijven valideren dat het werkt? Er zijn een aantal alternatieven om over na te denken:

- Browsen naar de endpoint en valideren dat je alle games ziet
  
  - Eenvoudig
  
  - Niet handig om te blijven valideren
  
  - Gaat niet werken zodra je niet meer met GETS werkt

- [Bruno](https://www.usebruno.com/)

- [HTTP client](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html)

Schrijf alvast een test die faalt, begin met een makkelijke case (findAllGames), namelijk de operatie gaat goed. Denk in specifiek goed na over:

- Het pad

- Body/request-params

- Http-method

- Statuscode

Voldoen deze aan REST?

### Stap 4: Implementeer

Implementeer:

- Pad / resource

- Annotaties

- Parameters

- HTTP-method

- Roep de correcte methode in het domein aan

- Statuscode / return

### Stap 5: Test

Voer de test uit, corrigeer waar nodig

Herhaal stap 2 t/m 5 totdat de implementatie klaar is. Schrijf zo bijvoorbeeld eerst de test voor afwijkende situaties als:

- Wat als ik ID's opgeef die niet bestaan?

- Wat als ik foutieve bodies/params meegeef? 
