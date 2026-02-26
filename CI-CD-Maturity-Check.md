# Continuous Delivery Maturity Scan

Scoor elk onderdeel van 0–5.

0 = niet aanwezig  
5 = volledig volwassen en stabiel

---

## 1. Continuous Integration Discipline

- We mergen regelmatig naar main (continuous delivery)

- De build is meestal groen

- Als de build faalt, krijgt dit direct prioriteit (“stop-the-line” mentaliteit)

- We werken niet langdurig op losse branches (short lived)

Score: ___ / 5

Wat gaat hier goed?  
Wat is hier onze zwakste plek?

---

## 2. Teststrategie

- We hebben unittests

- We hebben integratietests

- We hebben acceptatietests

- Tests draaien automatisch in de pipeline

- We vertrouwen onze tests

Score: ___ / 5

Waar vertrouwen we onze tests nog niet?

---

## 3. Deploymentautomatisering

- Deployment naar testomgeving is automatisch

- Deployment naar staging is automatisch

- Deployment naar productie is geautomatiseerd

- We gebruiken hetzelfde proces voor alle omgevingen

Score: ___ / 5

Welke handmatige stappen bestaan nog?

---

## 4. Infrastructure as Code

- Infrastructuur staat in versiebeheer

- Omgevingen zijn reproduceerbaar

- Configuratieverschillen zijn expliciet vastgelegd

- Nieuwe omgevingen kunnen automatisch worden opgezet

Score: ___ / 5

Wat zou er gebeuren als we morgen een nieuwe omgeving moeten maken?

---

## 5. Cultuur & Verantwoordelijkheid

- We hebben een stop-the-line mentaliteit

- Iedereen voelt zich verantwoordelijk voor de pipeline

- Releasen voelt niet stressvol

- We weten wat er in productie draait

Score: ___ / 5

Wat zegt onze cultuur over onze CD-volwassenheid?

---

# Interpretatie

0–10 → We zijn nog niet klaar voor Continuous Delivery  
10–18 → We zitten in de overgangsfase  
18–25 → We zijn dicht bij Continuous Delivery  
25+ → We kunnen serieus nadenken over Continuous Deployment

---

# Afsluitende reflectie

Beantwoord met je team de volgende vragen:

1. Wat is onze grootste bottleneck richting Continuous Delivery?

2. Wat moeten we als eerste verbeteren?

3. Welke stappen gaan we met ons team zetten om naar Continuous Delivery te groeien?

4. Is Continuous Deployment realistisch voor ons project?

Verwerk de antwoorden op je vragen in je CI/CD-strategiedocument dat hoort bij dit portfolio-item: [S4 Portfolio CI/CD · CI/CD Strategie.](S4-Portfolio-CI-CD#portfolio-item---cicd-strategie-voor-je-project)
