# Criteria beroepsproducten – S4

Dit document beschrijft de kwaliteitscriteria per beroepsproduct.  
De criteria worden gebruikt door studenten én beoordelaars.

---

## 1. De codebase

### Domein

#### Domeinbegrip & probleemfocus

- Klassen representeren concepten uit het domein
- Geen technische artefacten zoals controllers, repositories of DTO’s
- Domeintermen zijn consequent gebruikt
- Naamgeving sluit aan bij de taal van stakeholders (ubiquitous language)
- De focus ligt op het probleemgebied
- Niet op frameworks, opslag of transport

#### Centrale domeinentiteit & structuur

- Er is één duidelijk centraal domeinobject (aggregate root)
- Dit object vormt het toegangspunt tot het domein
- Het bewaakt de consistentie van het model
- De structuur van het model maakt hiërarchie duidelijk
- Ondersteunende objecten zijn logisch gegroepeerd
- De keuze voor het centrale object is te onderbouwen

#### Rijk gedrag (geen anemisch domein)

- Domeinobjecten bevatten gedrag
- Business rules zijn gemodelleerd als methoden
- Logica bevindt zich in het domein
- Niet uitsluitend in services of helpers
- Het model voorkomt een anemisch domein
- Klassen bevatten meer dan alleen data en getters/setters

#### Verantwoordelijkheden & Single Responsibility

- Elke klasse heeft één duidelijke verantwoordelijkheid
- Taken zijn niet overlappend
- Klassen zijn begrijpelijk
- In één zin te beschrijven
- Het model bevat geen “god objects”
- Verantwoordelijkheden zijn goed verdeeld

#### Encapsulatie & object-oriented kwaliteit

- Attributen zijn afgeschermd
- Directe externe manipulatie is niet mogelijk
- Objecten bewaken hun eigen invarianten
- Ongeldige toestanden worden voorkomen
- Samenwerking verloopt via gedrag
- Objecten communiceren via methoden
- Encapsulatie en informatieverberging zijn toegepast

#### Relaties & samenhang

- Relaties tussen klassen zijn expliciet gemodelleerd
- Inhoudelijk correct en betekenisvol
- In het domeinmodel zijn de juiste relatievormen zijn gekozen:
  - Associatie
  - Aggregatie
  - Compositie
  - Generalisatie
- Multipliciteiten zijn correct weergegeven
- Ze ondersteunen de domeinregels

#### Value objects & enums

- Waarden zonder eigen identiteit zijn gemodelleerd als value object of enum
- Value objects dragen betekenis
- Domeinregels worden expliciet gemaakt
- Primitieve types worden beperkt gebruikt
  - Alleen waar dit logisch is
- Waarden zijn conceptueel immutable

#### Consistentie & eenvoud

- Naamgeving is consistent
- Geen dubbele of overlappende concepten
- Elke klasse heeft een duidelijke reden om te bestaan
- Het model is overzichtelijk
- Geen onnodige complexiteit

#### Toekomstbestendigheid & uitbreidbaarheid

- Het model is uitbreidbaar
- Zonder grote herstructurering
- Nieuwe regels passen logisch binnen bestaande objecten
- Logica is niet verspreid
- Wijzigingen blijven lokaal

#### Onafhankelijkheid van infrastructuur

- Het domeinmodel is framework-onafhankelijk
- Geen Spring-, JPA- of HTTP-concerns
- Het model is los te begrijpen
- Onafhankelijk van technische implementaties
- Technische details zijn gescheiden van domeinlogica

---

### ORM (JPA / Hibernate)

#### Entity-definitie

- Elke entity is expliciet gemarkeerd met `@Entity`
- Elke entity heeft exact één veld met `@Id`
- ID-generatie (`@GeneratedValue`) is bewust gekozen en consistent toegepast
- Entities hebben een lege (protected) constructor voor JPA
- Velden die niet persistent zijn, zijn gemarkeerd met `@Transient`

#### Relaties & mapping

- Relaties (`@OneToMany`, `@ManyToOne`, etc.) zijn bewust gekozen
- `@JoinColumn` wordt expliciet gebruikt waar een foreign key logisch is
- Bidirectionele relaties worden vermeden tenzij noodzakelijk
- `mappedBy` is correct toegepast
- Cascades zijn bewust gekozen en niet standaard `ALL`
- Collecties zijn bij voorkeur `List` of `Set`, afhankelijk van semantiek

#### Enums & value types

- Value objects worden niet onnodig als entity gemodelleerd
- Enums worden opgeslagen met `@Enumerated(EnumType.STRING)`
- `EnumType.ORDINAL` wordt vermeden tenzij beargumenteerd
- Voor complexe attributen is bewust gekozen tussen:
  - `@ElementCollection`
  - `AttributeConverter`
  - aparte entity

#### Repositories

- Repositories extenden `JpaRepository`
- Bevatten geen businesslogica
- Custom queries zijn duidelijk benoemd
- Geen onnodige `save()` bij updates
- Alleen gebruikt voor ophalen en opslaan

#### Transacties

- Wijzigingen gebeuren binnen een `@Transactional` context
- Er wordt vertrouwd op dirty checking
- Transacties zijn logisch afgebakend
- Geen database-logica in controllers

---

### REST API

- URL beschrijft een resource
- HTTP-method past bij de actie
- Statuscode klopt met het resultaat
- Path, query en body correct gebruikt
- API is stateless
- Responses zijn begrijpelijk en voorspelbaar

#### JSON voorbeeldresponse

- Is syntactisch correct
- Is volledig (inclusief optionele waarden)
- Gebruikt correcte datatypen
- Gebruikt realistische waarden

---

### Design Patterns

#### Singleton

- Constructor is expliciet private
- Bevat een statische instantie van zichzelf
- Heeft een `getInstance()`-methode
- Wordt aantoonbaar gebruikt
- Heeft duidelijke meerwaarde

#### Decorator

- Alle implementaties delen dezelfde interface
- Decorators hebben een referentie naar een decoratee
- Hebben een duidelijk afgebakende verantwoordelijkheid
- Worden gebruikt in de codebase
- Hebben aantoonbare meerwaarde

---

### Testen

#### Gherkin

- Alle relevante testpaden zijn afgedekt
- Niet alleen de happy flow
- Gebruik meerdere scenario’s per feature
- Rekening houden met grenswaarden
- Gebruik `Scenario Outline` en parameters
- Leesbaar voor niet-techneuten
- Goede ordegrootte
- Correct gebruik van:
  - Given
  - When
  - Then

---

## 2. Architectuurdocument

### UML (algemeen)

- Goede scope
- Niet te veel, niet te weinig
- Voorzien van context
- Biedt meerwaarde
- Documenteert niet-triviale stukken
- Netjes gepresenteerd
- Goede uitlijning
- Weinig overlappende pijlen

### Class diagram

- Dependencies zijn duidelijk
- Multipliciteiten zijn duidelijk
- Hoeft niet volledig te zijn
- Private details alleen indien relevant

---

## 3. Visie / scope, Scrum Artefacts en Scrum Events

### Teamcontract

- Afspraken zijn concreet en duidelijk
- Gedrag is toetsbaar
- Beschrijft gedrag, geen intenties of gevoelens
- Bruikbaar bij conflicten
- Gezamenlijk opgesteld
- Regelmatig geëvalueerd
- Past bij vak, team en context

---

## 4. Overdrachts- en intake documenten

*(Geen expliciete criteria vastgesteld)*

---

## 5. Challenges, opdrachten en kennispresentaties

*(Geen expliciete criteria vastgesteld)*

---

## 6. Pipeline: build, deployment en quality checks

*(Geen expliciete criteria vastgesteld)*

---

## 7. Portflow & portfolio

### Activiteiten & bewijs

- Elke sprint elke soort activiteit bijgewerkt (behalve teambuilding)
- Voor elk noemenswaardig portfolio-item een aparte activiteit

#### Bewijs

- Doorgaans vrije tekst
- Beschrijft beknopt wat gedaan is
- Bevat links naar relevante bronnen (GitHub)
- Links verwijzen direct naar relevante informatie
- Waar mogelijk naar specifieke commits

#### User story activiteiten

- Gelinkt aan de story in GitHub

#### Overige activiteiten

- Bestaande activiteit bijwerken met nieuwe bewijsversie

---

### Bewijsfeedback & leeruitkomsten

#### Bewijsfeedback

- Correct gekoppeld aan leeruitkomsten
- Dekt de leeruitkomst significant
- Beknopt maar beoordeelbaar
- Beschrijft wat geleerd is
- Bevat feedback vanuit meerdere perspectieven

#### Leeruitkomst / feedback-overzicht

- Laat een pad van groei zien
- Bevat geen irrelevante data of one-liners

---

### Feedback

- Verwijst naar **specifiek gedrag, code, tekst of onderdeel**
  (bijv. methode, klasse, PR, test)
- Beschrijft **wat letterlijk te zien is**
- Maakt expliciet **wat het gevolg is** van wat je ziet
- Legt het effect uit voor **kwaliteit, onderhoudbaarheid, samenwerking of leerdoel**
- Is gekoppeld aan criteria
- *(Optioneel)* bevat een verbetervoorstel
