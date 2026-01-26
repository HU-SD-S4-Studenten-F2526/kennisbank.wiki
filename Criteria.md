# Criteria

Dit document beschrijft de criteria die van toepassing zijn op bepaalde onderwerpen.  
Criteria vormen punten van feedback waarnaar gekeken wordt door (peer)assessors.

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

- URL beschrijft een resource

- HTTP-method past bij de actie

- Statuscode klopt met het resultaat

- Path, query en body correct gebruikt

- API is stateless

- Responses zijn begrijpelijk en voorspelbaar

### JSON voorbeeldresponse

- Is syntactisch correct
- Is volledig (laat optionele waarden wel zien)
- Gebruikt correcte datatypen
- Gebruikt realistische waarden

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

## Testen

- Unit testen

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

## Design Patterns

### Singleton

- De constructor is expliciet `private`
- De Singleton bevat een statische instantievariabele van zichzelf
- De Singleton heeft een `getInstance()`- (of vergelijkbare) methode die:
  - de instantie aanmaakt indien deze nog niet bestaat
  - de instantie retourneert
- De Singleton wordt ergens in de code gebruikt
- De Singleton heeft aantoonbare meerwaarde  
  - Indien de instantie niet uniek zou zijn, zouden er fouten of gebreken optreden

### Decorator

- Alle concrete implementaties erven van dezelfde interface
- De decorators hebben een referentie naar een decoratee, en roepen deze aan
- De decorators hebben een duidelijk afgebakende verantwoordelijkheid / losse functionaliteit
- De decorator wordt ergens in de code gebruikt
- De decorator heeft meerwaarde (zijn er redenen om de functionaliteiten los te koppelen / zijn er meerdere configuraties die gebruikt zijn? / etc?)

## Teamcontract

- De afspraken zijn **concreet en duidelijk geformuleerd**
- Je kunt vaststellen of iemand zich aan de afspraak houdt
- De afspraken beschrijven **gedrag**, geen intenties of gevoelens
- Het document is **bruikbaar bij conflicten of problemen**
- Het contract is **gezamenlijk opgesteld**
- Het contract wordt **regelmatig geëvalueerd en aangepast**
- De afspraken passen bij dit vak, dit team en deze context
