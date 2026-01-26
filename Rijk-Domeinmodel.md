## Criteria – Rijk domeinmodel (OO & DDD) (algemeen)

Een goed domeinmodel beschrijft het **probleemgebied** (de werkelijkheid waarvoor je software bouwt) en niet de technische oplossing.  
Het model bevat **rijk gedrag**, duidelijke verantwoordelijkheden en sluit aan bij de **business rules**.

De criteria hieronder helpen je te beoordelen of je domeinmodel **object-oriented**, **domeingericht (DDD)** en **onderhoudbaar** is.

> In de voorbeelden gebruiken we soms Lingo, maar de criteria gelden voor elk domein.

---

## 1. Domeinbegrip & probleemfocus (DDD-basis)

**Criteria**

- Klassen representeren **concepten uit het domein**, geen technische artefacten.
- Domeintermen zijn consequent gebruikt (ubiquitous language).
- Naamgeving is betekenisvol en sluit aan bij hoe stakeholders erover praten.

**Voorbeelden**

- ✅ Domein: `Order`, `Invoice`, `Customer`, `Payment`, `Shipment`
- ✅ Domein (Lingo): `Game`, `Round`, `Guess`, `Score`
- ❌ Techniek: `OrderController`, `OrderRepository`, `OrderDTO`, `JsonResponse`

---

## 2. Centrale domeinentiteit & structuur

**Criteria**

- Er is een **duidelijk centraal domeinobject** (vaak de *Aggregate Root*).
- Dit object bewaakt consistentie en is het “toegangspunt” voor belangrijke acties.
- Je kunt beargumenteren waarom dit object centraal is.

**Voorbeelden**

- ✅ Webshop: `Order` is centraal (bevat orderregels, status, totaalbedrag, betaalstatus).
- ✅ Lingo: `Game` is centraal (bevat rondes, score, status, spelregels).
- ❌ “Alles is centraal”: 10 objecten zonder duidelijke hiërarchie of kern.

---

## 3. Rijk gedrag (geen anemisch domein)

**Criteria**

- Domeinobjecten bevatten **gedrag** (business rules) en niet alleen data.
- Belangrijke regels zijn methoden op domeinobjecten, niet alleen in services.

**Voorbeelden**

- ✅ Webshop:
  - `order.addItem(product, qty)`
  - `order.cancel(reason)`
  - `order.calculateTotal()`
- ✅ Lingo:
  - `game.startRound()`
  - `round.submitGuess(word)`
  - `score.add(points)`
- ❌ Anemisch:
  - `Order` heeft alleen fields + getters/setters, terwijl alle logica in `OrderService` zit.

---

## 4. Verantwoordelijkheden & Single Responsibility

**Criteria**

- Elke klasse heeft één duidelijke verantwoordelijkheid.
- Klassen zijn te beschrijven in één zin (“Deze klasse …”).
- Geen “god objects” die alles doen.

**Voorbeelden**

- ✅ `Invoice` gaat over facturatie, niet over verzendlogistiek.
- ✅ `Round` regelt raadpogingen, niet database-opslag.
- ❌ `Manager`, `Helper`, `Utils`, `Processor` zonder duidelijke domeinbetekenis.

---

## 5. Encapsulatie & OO-kwaliteit

**Criteria**

- Data is afgeschermd; objecten bewaken hun eigen invarianten.
- Externe code kan geen ongeldige toestand forceren.
- Samenwerking via methoden (gedrag), niet via “data eruit halen en buitenaf wijzigen”.

**Voorbeelden**

- ✅ `orderLines` is niet zomaar vrij te muteren; je gebruikt `addItem()` / `removeItem()`.
- ✅ `round.attempts` wordt alleen verhoogd via `submitGuess()`.
- ❌ `order.getLines().add(...)` of `round.attempts++` van buitenaf.

---

## 6. Relaties & samenhang

**Criteria**

- Relaties tussen klassen zijn inhoudelijk correct en expliciet gemodelleerd.
- De juiste relatievorm wordt gekozen:
  - associatie, aggregatie, compositie, generalisatie
- Multipliciteiten kloppen (1..1, 0..1, 1..*, etc.).

**Voorbeelden**

- ✅ Compositie: `Order` **bestaat uit** `OrderLine` (lijnen bestaan niet zonder order).
- ✅ Compositie (Lingo): `Game` **bestaat uit** `Round`.
- ✅ Associatie: `Order` verwijst naar `Customer` (customer kan ook zonder order bestaan).
- ❌ Verkeerde compositie: `Customer` “bestaat uit” `Order` (meestal niet waar).

---

## 7. Value Objects & enums (waar passend)

**Criteria**

- Waarden zonder eigen identiteit modelleer je als value object of enum.
- Deze objecten dragen betekenis en maken regels expliciet.
- Conceptueel bij voorkeur immutable.

**Voorbeelden**

- ✅ Webshop:
  - `Money(amount, currency)`
  - `Address(street, city, zip)`
  - `OrderStatus` (enum)
- ✅ Lingo:
  - `LetterResult` (CORRECT/PRESENT/ABSENT)
  - `WordLength` (5/6/7)
  - `GuessFeedback` als value object
- ❌ Overal strings/ints: `"PAID"`, `status = 3`, `currency = "EUR"` zonder betekenislaag.

---

## 8. Consistentie & eenvoud

**Criteria**

- Geen dubbele concepten voor hetzelfde (“User” én “Player” zonder reden).
- Geen onnodige klassen die weinig toevoegen.
- Het model is leesbaar en navolgbaar voor anderen.

**Voorbeelden**

- ✅ Eén duidelijke term: `Customer` (niet zowel `Client` als `Buyer` door elkaar).
- ✅ Lingo: kies consequent `Guess` of `Attempt`, niet beide voor hetzelfde.
- ❌ Onnodige lagen in het domein: `GameManager`, `GameHandler`, `GameProcessor`.

---

## 9. Toekomstbestendigheid & uitbreidbaarheid

**Criteria**

- Het model kan evolueren zonder dat regels op veel plekken verspreid staan.
- Nieuwe regels/varianten passen logisch in bestaande objecten.
- Wijzigingen zijn lokaal en niet “ripples” door het hele systeem.

**Voorbeelden**

- ✅ Webshop: nieuwe verzendmethode voeg je toe via `Shipment`/`ShippingOption`.
- ✅ Lingo: andere woordlengtes of extra feedbackregels passen in `Round`/`GuessFeedback`.
- ❌ “Als ik 1 regel wijzig moet ik 12 bestanden aanpassen” (logica te verspreid).

---

## 10. Aansluiting op implementatie (maar niet afhankelijk)

**Criteria**

- Het domeinmodel is onafhankelijk van frameworks en infrastructuur.
- Het model kan begrepen worden zonder Spring/JPA/HTTP.
- Het kan wel aansluiten op implementatie, maar dicteert niet door frameworkkeuzes.

**Voorbeelden**

- ✅ Domeinmodel bevat `Order`, `OrderLine`, `Money`
- ❌ Domeinmodel bevat `JpaOrderEntity`, `RestOrderController`, `SpringService`

---

## Samenvattende checklist

- [ ] Domeinbegrippen centraal, geen techniek
- [ ] Duidelijk centraal domeinobject (aggregate root)
- [ ] Rijk gedrag in domeinobjecten (geen anemisch model)
- [ ] Duidelijke verantwoordelijkheden per klasse (SRP)
- [ ] Encapsulatie: objecten bewaken invarianten
- [ ] Relaties + multipliciteiten zijn correct
- [ ] Value objects/enums gebruikt waar passend
- [ ] Consistent en eenvoudig model (geen dubbelingen)
- [ ] Uitbreidbaar zonder verspreide logica
- [ ] Los te begrijpen van infrastructuur/frameworks
