# Opdracht: pas coverage (line/branch/mutation) toe op jullie project

### Doel

Jullie zorgen dat testkwaliteit **structureel** onderdeel wordt van jullie projectaanpak:

1. Jullie **plannen** het halen van **≥ 80% test coverage** (en wanneer).

2. Jullie **werken de CI strategie bij** zodat coverage + mutation testing onderdeel is van CI.

3. Jullie **documenteren JaCoCo + PIT** in de README (wat, hoe draaien, waar rapportage).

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

# Level Up: Maak jullie testkwaliteit zichtbaar (Dashboard + GitHub Pages)

Tot nu toe zorgen jullie dat:

- tests draaien

- coverage ≥ 80% wordt

- mutation testing wordt uitgevoerd

- CI faalt bij onvoldoende kwaliteit

Maar professionele teams doen méér dan alleen meten.  
Ze maken kwaliteit **zichtbaar**.

## Uitdaging

Maak een **automatisch gegenereerd test-dashboard** waarin zichtbaar is:

- Line coverage (JaCoCo)

- Branch coverage

- Mutation score (PIT)

- Teststatus (pass/fail)

- (optioneel) trend over tijd

Publiceer dit via:

- GitHub Pages

- of een automatisch gegenereerde HTML-rapportpagina

- of een aparte “quality dashboard” branch

Het dashboard moet automatisch geüpdatet worden via CI.

Dit zijn  opties die je kunt overwegen:

#### 1. Job Summary (in de GitHub Actions run)

Je kunt tijdens een workflow een samenvatting tonen in de **Run Summary** via:

`$GITHUB_STEP_SUMMARY`

Documentatie:

- [https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands?utm_source=chatgpt.com)

Hiermee kun je bijvoorbeeld tonen:

- Aantal geslaagde tests

- Aantal gefaalde tests

- Coverage percentages

- Link naar artifacts

Dit is de lichtste en meest directe manier om een “mini-dashboard” in GitHub zelf te maken.

#### 2. JUnit testresultaten tonen op Pull Requests

Je kunt JUnit XML rapporten (gegenereerd door Maven Surefire) laten verwerken door een GitHub Action die:

- Een samenvatting toont op de PR

- Gefaalde tests als annotaties toont

- Aantal tests zichtbaar maakt in een aparte check

Voorbeeld (Marketplace action):

JUnit Report Action  
[https://github.com/marketplace/actions/junit-report-action](https://github.com/marketplace/actions/junit-report-action?utm_source=chatgpt.com)

Alternatief:  
Test Summary Action  
[https://github.com/step-security/test-summary-action](https://github.com/step-security/test-summary-action?utm_source=chatgpt.com)

Dit zorgt ervoor dat studenten niet in logs hoeven te zoeken om te zien wat er misging.

#### 3. HTML Coverage-rapport publiceren via GitHub Pages

Voor JaCoCo en PIT is dit vaak de meest overzichtelijke optie.

Je publiceert:

- JaCoCo HTML report

- PIT HTML report

naar een vaste URL via GitHub Pages.

Officiële GitHub Pages Actions:

- [GitHub - actions/upload-pages-artifact: A composite action for packaging and uploading an artifact that can be deployed to GitHub Pages.](https://github.com/actions/upload-pages-artifact)

- [https://github.com/actions/deploy-pages](https://github.com/actions/deploy-pages?utm_source=chatgpt.com)

Voorbeeldartikel:

- [https://dev.to/mbarzeev/auto-publish-your-test-coverage-report-on-github-pages-35be](https://dev.to/mbarzeev/auto-publish-your-test-coverage-report-on-github-pages-35be?utm_source=chatgpt.com)

Resultaat:

- Eén vaste URL met je coverage dashboard

- Makkelijk deelbaar

- Visueel overzichtelijk voor studenten

#### 4. Badges in de README

Je kunt badges toevoegen voor:

- Build status

- Workflow status

- Eventueel coverage (via externe tooling)

GitHub Actions badge documentatie:

- https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/adding-a-workflow-status-badge

Dit geeft snelle visuele feedback (“groen/rood”) op repository-niveau.
