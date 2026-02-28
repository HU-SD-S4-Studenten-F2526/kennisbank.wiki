## Opdracht: pas coverage (line/branch/mutation) toe op jullie project

### Doel

Jullie zorgen dat testkwaliteit **structureel** onderdeel wordt van jullie projectaanpak:

1. Jullie **plannen** het halen van **≥ 80% test coverage** (en wanneer).

2. Jullie **werken de CI strategie bij** zodat coverage + mutation testing onderdeel is van CI.

3. Jullie **documenteren JaCoCo + PIT** in de README (wat, hoe draaien, waar rapportage).

---

## 1) Globale planning & analyse: hoe plannen jullie 80% in?

### Stap 1 — Maak een “Coverage plan” als onderdeel van jullie globale planning.

Neem hierin minimaal op:

**A. Baseline (nulmeting)**

- Draai tests lokaal (of in CI) en noteer:
  
  - huidige **line coverage %**
  
  - huidige **branch coverage %**
  
  - (als PIT al draait) huidige **mutation score %**

- Voeg als bewijs een link toe naar:
  
  - CI-run / report artifact / screenshot in repo

**B. Scope: wat telt mee?**

- Welke modules tellen mee voor de 80%?
  
  - backend / frontend / beide?

- Wat sluit je uit? (bijv. generated code, DTO’s, config classes)

- Welke metric is leidend voor “80%”?
  
  - Spreek af: **JaCoCo line + branch** als harde gate, PIT als “kwaliteitsmeter” (meestal zwaarder/tragere run).

**C. Strategie: hoe halen jullie 80% zonder “test voor de teller”?**

- Focus op:
  
  - **domein-/service laag** (meeste waarde)
  
  - kritieke branches/edge cases
  
  - bugs/incidenten → test toevoegen (regressietests)

- Vermijd:
  
  - tests die alleen implementatie volgen zonder gedrag te checken
  
  - overmatig mocken waardoor tests weinig zeggen

**D. Planning (concreet in tijd)**  
Plan het als werkpakketten in jullie sprintboard:

- **Sprint N (nu): baseline + tooling + eerste quick wins**
  
  - JaCoCo + PIT draaien in CI
  
  - top 5 “rode” classes aanpakken

- **Sprint N+1: naar X%**
  
  - per story: “Definition of Done = tests toegevoegd”
  
  - gerichte branch coverage verbeteren

- **Sprint N+2: naar 80%**
  
  - gaten dichten + refactor waar nodig (testbaarheid)
  
  - stabiliseren CI gates (flaky tests fixen)

**E. Afspraak per story**  
Zet in jullie teamafspraken:

- Elke story/PR moet:
  
  - tests bevatten voor nieuw gedrag
  
  - geen coverage-drop veroorzaken (of “comply or explain” met motivatie)

✅ **Resultaat**: een planning waarin je **wanneer** je 80% haalt én **hoe** je daar komt, inclusief baseline.

---

## 2) CI strategie bijwerken (portfolio item)

Jullie bestaande CI-strategie blijft hetzelfde format houden, maar je voegt een sectie toe:

### Voeg sectie toe: “Quality gates: tests, coverage & mutation”

Beantwoord hierin:

**A. Welke checks draaien wanneer? (snelle vs zware checks)**  
Aanbevolen split (voorbeeld):

- **Bij PR (snel, feedback vroeg)**
  
  - build + unit/integration tests
  
  - JaCoCo report + coverage check (line/branch)

- **Bij merge naar main (strenger)**
  
  - alles van PR
  
  - eventueel PIT (mutation) óf PIT nightly (zie hieronder)

**B. Waar en wanneer draaien we PIT?**  
PIT is vaak traag. Kies bewust en onderbouw:

**C. Wat is de “cesuur” (de norm)?**

- JaCoCo: minimaal **80%** (line, en/of branch—maak expliciet)

- PIT: kies een startnorm (bijv. 40–60%) en verhoog later, of “geen harde gate maar wel trendbewaking”.
  
  - Belangrijk: mutation score is vaak lager dan coverage, dat is oké—het gaat om echte teststerkte.

**D. Wat gebeurt er als het faalt?**

- PR mag niet mergen als:
  
  - tests fail
  
  - coverage onder threshold

- Bij PIT-fail (als gate): ook blokkeren, of issue aanmaken + prioriteren

✅ **Resultaat**: jullie CI strategie beschrijft nu concreet *wat* er draait, *wanneer*, *met welke thresholds*, en *wat het team doet bij failure*.

---

## 3) README bijwerken: JaCoCo en PIT toevoegen

Voeg in de README een kopje toe: **Testing & Quality**

### Minimale inhoud die erin moet

**A. Wat gebruiken jullie?**

- JaCoCo: line/branch coverage rapport

- PIT: mutation testing rapport

**B. Hoe draai je het lokaal?**

- Commando’s voor:
  
  - tests draaien
  
  - JaCoCo report genereren
  
  - PIT draaien

- Zet er ook bij waar je het rapport vindt (pad/locatie)

**C. Hoe zit het in CI?**

- Link naar jullie GitHub Actions workflow(s)

- Leg uit:
  
  - welke pipeline stap de check doet
  
  - welke threshold geldt

**D. Interpretatie (kort)**

- Coverage ≠ kwaliteit; mutation helpt checken of tests écht falen als gedrag verandert.

- “Als mutation laag is: voeg assertions toe, test branches/edge cases, verminder over-mocking.”

✅ **Resultaat**: iemand die jullie repo cloned kan in 2 minuten zien **hoe** quality checks werken en ze lokaal runnen.
