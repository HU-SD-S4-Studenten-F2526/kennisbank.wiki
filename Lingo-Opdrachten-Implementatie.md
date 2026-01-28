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

## 🔍 Gaten in de codebase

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

👉[https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Lingo](Lingo)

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

👉 Run de test  
👉 De test **faalt** (dat is goed!)

---

#### Stap 3: Minimale implementatie

Ga nu pas naar `generateMarks`.

Implementeer **net genoeg** code om deze test te laten slagen.

- Negeer andere scenario’s

- Denk niet vooruit

- Maak de oplossing zo klein mogelijk

👉 Run de test opnieuw  
👉 De test is **groen**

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

👉 Run de test  
👉 De test **faalt**

---

#### Stap 3: Breid de implementatie uit

- Pas `generateMarks` aan

- Zorg dat **beide tests** slagen

- Houd de code leesbaar

👉 Run alle tests  
👉 Alles is **groen**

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
