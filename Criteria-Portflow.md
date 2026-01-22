# Criteria

Dit document beschrijft de criteria die van toepassing zijn op bepaalde onderwerpen.  
Criteria vormen punten van feedback waarnaar gekeken wordt door (peer)assessors.

## Inhoud

- [Portflow](#portflow)
- [REST](#rest)
- [JSON voorbeeldresponse](#json-voorbeeldresponse)
- [UML](#uml)
  - [Class diagram](#class-diagram)
  - [ORM](#orm)
  - [Domein](#domein)
- [Testen](#testen)
- [Gherkin](#gherkin)

---

## Portflow

- Elke sprint is elke soort activiteit een keer bijgewerkt (behalve teambuilding)
- Bewijs:
  - Is doorgaans een vrije tekstveld, tenzij andere type vorm duidelijk beter is
  - Beschrijft beknopt wat je gedaan hebt
  - Bevat links / referenties naar andere bronnen (GitHub):
    - Een link moet direct wijzen naar de relevante informatie. Dus niet naar de root van je project als het ware
    - Link waar mogelijk naar specifieke commits
- Voor user story activiteiten:
  - Gelinkt aan de story in github
  - Voor elk noemenswaardig portfolio-item maak je een nieuwe activiteit aan
  - Schrijf je bewijsfeedback voor de activiteit
- Voor overige activiteiten (retro, sprint review, etc):
  - werk je de bestaande activiteit bij met een nieuwe bewijsversie
  - Schrijf je bewijsfeedback behorend bij die bewijsversie
- Bewijsfeedback:
  - Is correct gekoppeld aan de correcte leeruitkomsten
    - het moet de leeruitkomst significant dekken
  - Is beknopt genoeg om snel te kunnen lezen
  - Is niet te beknopt dat relevante data verloren gaat, het moet te beoordelen zijn
  - Beschrijft wat je geleerd hebt binnen de activiteit
  - Biedt een breed perspectief aan feedback (peers, docenten, andere expertrollen)
- leeruitkomst:
  - Feedback-overzicht laat een pad van groei zien
  - Feedback-overzicht bevat geen irrelevante data / one liners

## REST

- Verb klopt
- Pad wijst naar een resource, niet een actie
- Goed gebruik van statuscodes

### JSON voorbeeldresponse

- Is syntactisch correct
- Is volledig (laat optionele waarden wel zien)
- Gebruikt correcte datatypen
- Gebruikt realistische waarden

---

## UML

De volgende punten zijn van toepassing op alle UML.  
Voor specifieke UML-soorten, zie hieronder.

- De UML heeft een goede scope  
  - Niet te veel, niet te weinig
- De UML wordt voorzien van context
- De UML biedt meerwaarde  
  - Documenteer niet-triviale stukken  
  - Het biedt verduidelijking
- De UML is netjes gepresenteerd  
  - Goede uitlijning  
  - Weinig overlappende pijltjes

### Class diagram

- Dependencies zijn duidelijk
- Multipliciteiten zijn duidelijk
- Hoeft niet volledig te zijn  
  - Afhankelijk van de context hoeven (private) methods/attributes niet per se weergegeven te worden

### ORM

- TODO: annotaties

### Domein

- TODO: Domein met domeinlogica-gaten

---

## Testen

- Unit testen

---

## Gherkin

- Alle verschillende testpaden binnen een functionaliteit worden afgedekt  
  - Niet alleen de happy flow  
  - Gebruik meerdere scenario’s binnen één feature
- Rekening houden met grenswaarden  
  - Gebruik Scenario Outline en Gherkin-parameters
- Leesbaar voor niet-techneuten
- De ordegrootte van de test is goed  
  - Niet te veel, niet te weinig
- Given wordt gebruikt om precondities op te stellen
- When wordt gebruikt om een actie uit te voeren
- Then wordt gebruikt om te valideren
