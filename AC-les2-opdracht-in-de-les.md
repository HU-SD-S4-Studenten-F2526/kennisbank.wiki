# Instructie: SOLID & ICE analyse van de codebase

## Wat ga je vandaag doen?

Je analyseert jullie eigen codebase op design-principes met GitHub Copilot,
onderzoekt de bevindingen kritisch en bouwt een beargumenteerde shortlist
die je kunt gebruiken in de eindpresentatie of overdracht.



## Stap 1 – GitHub Copilot installeren (10 min)

1. Open IntelliJ → `Settings` → `Plugins` → zoek op `GitHub Copilot`
2. Installeer de plugin → herstart IntelliJ
3. Log in via `Tools → GitHub Copilot → Login`
4. Klaar als je in de statusbalk "Copilot" ziet staan
5. 

## Stap 2 – Analyseer jullie codebase (15 min)

**Voer de prompt uit op de hele codebase.**

Gebruik in Copilot Chat: `@workspace` + de prompt. IntelliJ indexeert dan alle bestanden.

Werkt `@workspace` niet? Open dan de package(s) met de meeste logica
(domein + services) en plak de inhoud van die klassen in de chat.

**Prompt:**

> Analyseer de volgende code op design principes.
> 
> Stap 1 – Herken principes
> 
> - Welke van de volgende principes zie je terug?
>   - SOLID (SRP, OCP, LSP, ISP, DIP)
>   - ICE (Encapsulate what varies, Program to an interface, Composition over inheritance)
> 
> Stap 2 – Zoek violations
> 
> - Welke principes worden geschonden?
> - Wees specifiek: noem het principe en de exacte plek in de code
> 
> Stap 3 – Leg uit waarom
> 
> - Waar zit de variatie in deze code?
> - Waarom is de huidige oplossing problematisch?
> - Wat wordt lastig als deze code verandert of uitbreidt?
> 
> Stap 4 – Verbetering
> 
> - Geef een concrete refactoring (kort, geen complete rewrite)
> - Leg uit hoe deze oplossing het principe beter volgt
> 
> Belangrijk:
> 
> - Gebruik geen algemene uitleg
> - Verwijs altijd naar concrete code (regels, klassen, afhankelijkheden)
> - Houd het antwoord compact en technisch

**Resultaat:** één bestand `solid-ice-analyse.md` in jullie projectrepo,
met daarin alle gevonden issues — niet per persoon, maar per codeprobleem.

Voor elk issue minimaal:

- Welk principe (bijv. *SRP*, *DIP*, *Composition over Inheritance*)
- Welke klasse / methode
- Wat zegt Copilot precies?

**Je hebt 15 minuten. Stop daarna, ook als de lijst nog groeit.**



## Stap 3 – Verdeel de issues (5 min)

- Bekijk `solid-ice-analyse.md` samen
- Ieder teamlid pakt **minimaal 1 issue**
- Leg in het bestand vast wie welk issue heeft



## Stap 4 – Onderzoek jouw issue (20 min)

Jij bent nu de expert op jouw issue. Beantwoord schriftelijk
(in `solid-ice-analyse.md`, onder jouw issue):

**1. Beschrijf het issue**
Welk principe? Welke klasse / regel? Wat zegt Copilot precies?

**2. Is dit een echt probleem?**
Bekijk de code zelf. Klopt de analyse van Copilot? Of is het een false positive?
Onderbouw je antwoord met concrete verwijzingen naar de code.

**3. Wat is de impact?**
Wat gaat er mis als we dit *niet* oplossen?

- Wanneer doet het pijn? (bij welke uitbreidingen, wijzigingen?)
- Wie heeft er last van? (het team nu? het team dat dit overneemt?)

**4. Maatschappelijk perspectief: onderhoudbaarheid**
Stel: een nieuw team neemt dit project over.

- Wat is de kans dat zij op dit probleem stuiten?
- Maakt dit code moeilijk te begrijpen, testen of uitbreiden?
- Is het acceptabel om dit als technische schuld te laten staan? Waarom wel of niet?



## Stap 5 – Terug naar het team: prioriteren (15 min)

Elk teamlid presenteert zijn bevinding in **max 2 minuten**:

- Wat is het issue?
- Is het een echt probleem? (ja/nee + reden)
- Hoe hoog is de prioriteit?

Het team maakt samen een shortlist (onderaan in `solid-ice-analyse.md`):

| Issue | Principe | Klasse | Prio (🔴/🟡/⚪) | Reden |
| ----- | -------- | ------ | -------------- | ----- |
| ...   | ...      | ...    | ...            | ...   |

**Prio-betekenis:**

- 🔴 Hoog – aanpakken vóór presentatie of overdracht
- 🟡 Laag – bewust accepteren als technische schuld, benoemen in overdracht
- ⚪ Geen issue – Copilot had het mis, motiveer waarom

Commit en push dit bestand naar de projectrepo.



## Stap 6 – Carousel: overtuig een ander team (20 min)

**Hoe de indeling werkt:**

De teams worden doormidden gesplitst en gekoppeld aan de andere helft
van een ander team. Je zit dus met 2 mensen van je eigen project +
2 mensen van een ander project.

---

**Spreek dit eerst af (1 min) — als je met meerdere van je eigen team bent:**

| Rol             | Wat doe je                                                         |
| --------------- | ------------------------------------------------------------------ |
| Gespreksvoerder | Presenteert de shortlist, verdedigt argumenten, beantwoordt vragen |
| Notulist        | Schrijft op welke vragen en tegenargumenten binnenkomen            |

> Wissel de rollen in ronde 2 als dat kan — dan heb je allebei
> beide kanten meegemaakt. Dit maakt het straks makkelijker om allebei
> een eigen portfolio item te schrijven.

---

**De criteria — als jij luistert, check je dit:**

| #   | Criterium                   | Wat je checkt                                                        |
| --- | --------------------------- | -------------------------------------------------------------------- |
| 1   | Concreet en lokaliseerbaar  | Klasse of methode genoemd? Of vaag gebleven?                         |
| 2   | Principe correct            | Klopt de koppeling aan SOLID/ICE?                                    |
| 3   | Impact aangetoond           | Wanneer doet het pijn? Niet alleen dát het een probleem is           |
| 4   | Maatschappelijk perspectief | Is er iets gezegd over onderhoudbaarheid of wie hier last van heeft? |
| 5   | Prioritering onderbouwd     | Is de keuze voor prio gemotiveerd, of is het gevoel?                 |

Geef na elke toelichting **2 minuten terugkoppeling**: welke criteria
waren sterk, welke miste je?

---

**Ronde 1 (10 min):** Jullie presenteren, zij checken en geven feedback.
**Ronde 2 (10 min):** Omgekeerd — jullie checken en geven feedback.

**Daarna, individueel noteren:**

> *Welk argument van hen heeft jouw denken veranderd of bevestigd?
> Noteer dit — je hebt het nodig voor je portfolio item.*

---

### Stap 7 – Portfolio item maken (15 min)

Open je portfolio en maak een nieuw **bewijsstuk** aan.

**Type:** vrije tekstveld **Naam:** `solid-ice-analyse` **Koppel aan:** Leeruitkomst 6 (Realiseren) en Leeruitkomst 8 (ISO)



**In het vrije tekstveld zet je:**

- Link naar `solid-ice-analyse.md`
- welk(e) issue(s) heb jij opgepakt?
- 

**In de bewijsfeedback schrijf je:**

1. *Welk argument van hen heeft jouw denken veranderd of bevestigd?* — Eén of twee zinnen.
2. **De feedback die jouw team kreeg** op de vijf criteria (concreet en lokaliseerbaar, principe correct, impact aangetoond, maatschappelijk perspectief, prioritering onderbouwd) — en wat je daarmee gaat doen voor de eindpresentatie of overdracht.

> Houd het compact. Iemand zonder toegang tot jullie code moet jouw redenering kunnen volgen via de link naar `solid-ice-analyse.md`.


