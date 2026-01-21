# Specificaties – Lingo Trainer

In deze opdracht ga je functionele eisen uit de Lingo-opdracht vertalen naar **duidelijke, testbare specificaties**.  
Je werkt hierbij stap voor stap van **eisen → acceptance criteria → gedrag → Gherkin-scenario’s**.

---

## Opdracht 1 – Acceptance Criteria opstellen

### Doel

Je leert eisen uit een opdrachttekst te herkennen en te vertalen naar **acceptance criteria** die aangeven wanneer functionaliteit “af” is.

---

### Stap 1 – Eisen herkennen

Lees de Lingo-opdrachtbeschrijving zorgvuldig door en:

- Onderstreep of arceer **functionele eisen**
- Laat technische details (Spring, database, classes) buiten beschouwing

Voorbeelden van eisen uit de tekst:

- Een speler kan meerdere spellen tegelijk spelen
- Een spel start altijd met een 5-letterwoord
- Een ongeldige raadpoging telt als poging
- Het spel eindigt wanneer een woord niet binnen 5 pogingen is geraden

---

### Stap 2 – Acceptance Criteria formuleren

Schrijf de gevonden eisen uit als acceptance criteria in checklist-vorm.

**Richtlijnen:**

- Formuleer criteria vanuit gebruikers- of systeemgedrag
- Zorg dat elk criterium testbaar is
- Vermijd technische termen

**Voorbeeld:**

```md
[ ] Een speler kan meerdere spellen tegelijk actief hebben  
[ ] Bij de start van een ronde wordt de eerste letter van het woord getoond  
[ ] Een raadpoging die niet exact het juiste aantal letters bevat is ongeldig  
[ ] Een ongeldige raadpoging telt mee als poging  
[ ] Na het correct raden van een woord wordt de score verhoogd  
[ ] Het spel eindigt wanneer een woord niet binnen 5 pogingen is geraden  
```
