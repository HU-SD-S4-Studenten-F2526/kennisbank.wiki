# Criteria

Dit document beschrijft de criteria die van toepassing zijn op bepaalde onderwerpen.  
Criteria vormen punten van feedback waarnaar gekeken wordt door (peer)assessors. 
**Criteria zijn richtinggevend en niet strikt verplicht.**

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



Teamcontract

- De afspraken zijn **concreet en duidelijk geformuleerd**
- Je kunt vaststellen of iemand zich aan de afspraak houdt
- De afspraken beschrijven **gedrag**, geen intenties of gevoelens
- Het document is **bruikbaar bij conflicten of problemen**
- Het contract is **gezamenlijk opgesteld**
- Het contract wordt **regelmatig geëvalueerd en aangepast**
- De afspraken passen bij dit vak, dit team en deze context

---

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

---

### ORM

Entity-definitie

- Elke entity is expliciet gemarkeerd met `@Entity`.

- Elke entity heeft **exact één** veld met `@Id`.

- ID-generatie (`@GeneratedValue`) is bewust gekozen en consistent toegepast.

- Entities hebben een **lege (protected) constructor** voor JPA.

- Velden die niet persistent zijn, zijn gemarkeerd met `@Transient`.

Relaties & mapping

- Relaties (`@OneToMany`, `@ManyToOne`, etc.) zijn **bewust gekozen**, niet “automatisch”.

- `@JoinColumn` wordt expliciet gebruikt waar een foreign key logisch is.

- Bidirectionele relaties worden **vermeden en alleen gebruikt als ze echt nodig zijn**.

- `mappedBy` is correct toegepast bij bidirectionele relaties.

- Cascades (`CascadeType.*`) zijn bewust gekozen en niet standaard `ALL` zonder reden.

- Collecties zijn bij voorkeur `List` of `Set`, afhankelijk van semantiek (volgorde / uniciteit).

Enums & value types

- Value objects worden **niet onnodig als entity gemodelleerd**.

- Enums worden opgeslagen met `@Enumerated(EnumType.STRING)`.

- `EnumType.ORDINAL` wordt vermeden tenzij expliciet beargumenteerd.

- Value objects zonder identiteit worden **niet** als entity gemodelleerd.

- Voor complexe attributen is bewust gekozen tussen:
  
  - `@ElementCollection`
  
  - `AttributeConverter`
  
  - aparte entity

Repositories

- Repositories extenden `JpaRepository` en bevatten **geen businesslogica**.

- Custom query-methodes zijn duidelijk benoemd en goed leesbaar.

- Er wordt geen onnodige `save()` aangeroepen bij updates van bestaande entities.

- Repositories worden alleen gebruikt voor **ophalen en opslaan**, niet voor proceslogica.

Transacties

- Wijzigingen aan entities gebeuren binnen een `@Transactional` context.

- Er wordt vertrouwd op **dirty checking** in plaats van handmatige updates.

- Transacties zijn logisch afgebakend (bij voorkeur op service-niveau).

- Er is geen database-logica in controllers.

---

### Domein

Domeinbegrip & probleemfocus

- Klassen representeren concepten uit het domein
  - Geen technische artefacten zoals controllers, repositories of DTO’s
- Domeintermen zijn consequent gebruikt
  - Naamgeving sluit aan bij de taal van stakeholders (ubiquitous language)
- De focus ligt op het probleemgebied
  - Niet op frameworks, opslag of transport

Centrale domeinentiteit & structuur

- Er is één duidelijk centraal domeinobject (aggregate root)
  - Dit object vormt het toegangspunt tot het domein
  - Het bewaakt de consistentie van het model
- De structuur van het model maakt hiërarchie duidelijk
  - Ondersteunende objecten zijn logisch gegroepeerd
- De keuze voor het centrale object is te onderbouwen

Rijk gedrag (geen anemisch domein)

- Domeinobjecten bevatten gedrag
  - Business rules zijn gemodelleerd als methoden
- Logica bevindt zich in het domein
  - Niet uitsluitend in services of helpers
- Het model voorkomt een anemisch domein
  - Klassen bevatten meer dan alleen data en getters/setters

Verantwoordelijkheden & Single Responsibility

- Elke klasse heeft één duidelijke verantwoordelijkheid
  - Taken zijn niet overlappend
- Klassen zijn begrijpelijk
  - In één zin te beschrijven
- Het model bevat geen “god objects”
  - Verantwoordelijkheden zijn goed verdeeld

Encapsulatie & object-oriented kwaliteit

- Attributen zijn afgeschermd
  - Directe externe manipulatie is niet mogelijk
- Objecten bewaken hun eigen invarianten
  - Ongeldige toestanden worden voorkomen
- Samenwerking verloopt via gedrag
  - Objecten communiceren via methoden
- Encapsulatie en informatieverberging zijn toegepast

Relaties & samenhang

- Relaties tussen klassen zijn expliciet gemodelleerd
  - Inhoudelijk correct en betekenisvol
- De juiste relatievormen zijn gekozen
  - Associatie
  - Aggregatie
  - Compositie
  - Generalisatie
- Multipliciteiten zijn correct
  - Ze ondersteunen de domeinregels

Value objects & enums

- Waarden zonder eigen identiteit zijn gemodelleerd
  - Als value object of enum
- Value objects dragen betekenis
  - Domeinregels worden expliciet gemaakt
- Primitieve types worden beperkt gebruikt
  - Alleen waar dit logisch is
- Waarden zijn conceptueel immutable

Consistentie & eenvoud

- Naamgeving is consistent
  - Geen dubbele of overlappende concepten
- Elke klasse heeft een duidelijke reden om te bestaan
- Het model is overzichtelijk
  - Geen onnodige complexiteit

Toekomstbestendigheid & uitbreidbaarheid

- Het model is uitbreidbaar
  - Zonder grote herstructurering
- Nieuwe regels passen logisch binnen bestaande objecten
- Logica is niet verspreid
  - Wijzigingen blijven lokaal

Onafhankelijkheid van infrastructuur

- Het domeinmodel is framework-onafhankelijk
  - Geen Spring-, JPA- of HTTP-concerns
- Het model is los te begrijpen
  - Onafhankelijk van technische implementaties
- Technische details zijn gescheiden van domeinlogica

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

## 
