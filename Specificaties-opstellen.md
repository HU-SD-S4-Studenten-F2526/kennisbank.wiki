# Het opstellen van specificaties

Bij het ontwikkelen van software is één van de grootste risico’s dat iedereen iets **anders bedoelt** met “klaar” of “werkt”.  
Het opstellen van goede specificaties is bedoeld om dit risico zo klein mogelijk te maken.

In de loop der jaren zijn er verschillende namen ontstaan voor aanpakken die **in de kern hetzelfde idee delen**:

- Agile Acceptance Testing  
- Acceptance Test–Driven Development (ATDD)  
- Example-Driven Development  
- Story Testing  
- Behavior-Driven Development (BDD)  
- Specification by Example  

Hoewel de accenten verschillen, verwijzen ze allemaal naar **één gemeenschappelijk principe**.

---

## Het gemeenschappelijke idee

Al deze benaderingen vertrekken vanuit hetzelfde uitgangspunt:

> *Beschrijf het gewenste gedrag van het systeem aan de hand van concrete voorbeelden, in een taal die begrijpelijk is voor zowel business als techniek.*

Kenmerkend voor dit idee:

- Specificaties beschrijven **gedrag**, geen implementatie
- Verwachtingen worden vastgelegd vóór of tijdens development
- Voorbeelden maken abstracte eisen concreet
- Specificaties kunnen dienen als:
  - afspraken
  - documentatie
  - geautomatiseerde tests

Het doel is niet primair testen, maar **begrip en afstemming**.

---

## Behavior Driven Development (BDD)

**Behavior Driven Development** richt zich expliciet op het **gedrag van het systeem vanuit gebruikersperspectief**.

Bij BDD stel je vragen als:

- Wat moet het systeem doen in deze situatie?
- Wat ziet de gebruiker gebeuren?
- Welke uitkomst is zichtbaar en controleerbaar?

In plaats van:

- Welke class voert dit uit?
- Welke methode wordt aangeroepen?
- Welke databasequery hoort hierbij?

### Belangrijke kenmerken van BDD

- Gebruikt **domeintaal** (taal van de business)
- Beschrijft **extern observeerbaar gedrag**
- Tests krijgen **leesbare, beschrijvende namen**
- Tests functioneren als **levende documentatie**
- Vermijdt technische details in specificaties

BDD helpt teams om **één gedeeld beeld** te krijgen van wat het systeem moet doen.

---

## Specification by Example

**Specification by Example** is een verdieping van hetzelfde idee, met extra nadruk op **voorbeelden** als primaire vorm van specificatie.

In plaats van regels zoals:

> “Het systeem moet correcte feedback geven”

Gebruik je concrete situaties:

> “Als het woord GROEP is en de speler raadt GERST, dan is de feedback  
> CORRECT, PRESENT, PRESENT, ABSENT, ABSENT”

Deze aanpak is uitgebreid beschreven in het boek:

> *Specification by Example* – Gojko Adzic

### Kernprincipes van Specification by Example

- Specificaties ontstaan **in overleg met domeinexperts**
- Gedrag wordt vastgelegd aan de hand van **concrete voorbeelden**
- Voorbeelden maken:
  - randgevallen zichtbaar
  - aannames expliciet
  - user flows begrijpelijk
- Dezelfde voorbeelden kunnen:
  - besproken worden met de opdrachtgever
  - vastgelegd worden als documentatie
  - geautomatiseerd worden als tests

In deze cursus verwachten we dat **deze manier van denken zichtbaar is in jullie Gherkin-scenario’s**.

---

## Gherkin als specificatietaal

**Gherkin** is een gestructureerde, tekstuele taal die speciaal is ontworpen om  
BDD en Specification by Example praktisch toepasbaar te maken.

Officiële documentatie:  
https://cucumber.io/docs/gherkin/

### Waarom Gherkin?

- Leesbaar voor niet-programmeurs
- Strikt genoeg om te automatiseren
- Dwingt je om in **gedrag en voorbeelden** te denken

### Basisstructuur

```gherkin
Feature: Beschrijving van functionaliteit

  Scenario: Een concreet voorbeeld
    Given een bepaalde beginsituatie
    When een actie plaatsvindt
    Then is het verwachte resultaat zichtbaar
```
