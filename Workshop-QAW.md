# Quality Attribute Scenario's opstellen

Dit is een indicator van leeruikomst 8:

> **ISO25010-eisen zijn vertaald naar meetbaar gedrag:** per relevante eigenschap (performance efficiency, flexibility, maintainability) staat *wat betekent dit in deze context* en *hoe tonen we het aan*.



Om deze aan te tonen, stellen jullie Quality Attribute Scenario's op. Deze vormen een onderdeel van het [Architectuurdocument](Architectuur-Document).

Het doel van deze scenario's is dat ze de kwalitetisattributen uit de ISO 25010 meetbaar maken.  *“Het systeem moet snel zijn”* of *“de code moet onderhoudbaar zijn”*, maar deze vertaalt naar observeerbaar en toetsbaar gedrag.

Deze workshop geeft jullie een stappenplan met aanwijzingen en voorbeelden om tot *onderbouwde* scenario's te komen.



## Deel A: Het in kaart brengen van scenario's voor het systeem tijdens runtime/ in productie.

We richten ons in deze stap op  

### Stap 1 - Het in kaart brengen van de stakeholders en usecases.

Dit is het eerste onderdeel van een *Quality Attribute Scenario*:

1. **Bron van Stimulus (Source of Stimulus):** Dit is de entiteit die de gebeurtenis initieert. Het kan een menselijke gebruiker zijn, een extern systeem, een computeroperator of een interne systeemcomponent zoals een timer. De aard van de bron (bijv. een vertrouwde gebruiker versus een onbekende hacker) bepaalt vaak hoe het systeem de stimulus moet behandelen.



**Opdracht:**

- Beschrijf minimaal twee relevante gebruikers op van jullie systeem.

- Beschrijf per gebruiker op wat ze doen in het systeem: wat zijn de belangrijkste handelingen/ use cases die zij uitvoeren op jullie systeem?



**Bijvoorbeeld:**

```
**Stakeholder:** Klant van een webapplicatie  
**Use case:** Klant zoekt naar producten via de zoekfunctie
```



### Stap 2 – Werk de context van de use case uit

Voor de context willen we ook weten wanneer de usecases worden uitgevoerd en welk deel va het systeem betrokken is.



**Opdracht:** beantwoord per use case de vragen:

- Hoeveel gebruikers zijn er tegelijkertijd daarmee bezig tijdens normale belasting?

- Is er ook sprake van piekbelasting op jullie systeem? Zo ja, hoe ziet die eruit?
  
  *Piekbelasting kan bijvoorbeeld  ontstaan als er een nieuwsbrief is uitgegaan die gebruikers oproept iets te doen in het systeem, tijdens een voor het systeem belangrijk moment zoals black Friday voor webshops.*

- Welk deel van het systeem is betrokken?



**Bijvoorbeeld:**

```
**Situatie:** 
Tijdens een grote kortingsactie zoeken duizenden klanten tegelijk naar producten via de webinterface
```



## Stap 2 – Beschrijf use cases

Geef nu iedere ril minimaal twee use cases.

Maak je use cases concreet en observeerbaar.

**Voorbeeld (wat je opschrijft):**

```
Use case: Docent voegt een meerkeuzevraag toe aan een quiz  
Use case: Student klikt op "volgende vraag" tijdens een actieve quiz

Use case: Student levert een quiz in en ziet direct de score

Use case: Developer past de puntentelling van een quiz aan

Use case: Product owner vraagt om een nieuw vraagtype (open vraag)
```



## Stap 3 – Werk nu de eerste vijf punten van *Quality Attribute Scenario's uit*:

**Opdracht:**

Kies één usecase voor iedere gebruiker en werk daarvoor een Quality Attribute Scenario uit **dat te maken heeft met Performance Efficieny** (Uit ISO 25010). Laat punt zes nog achtwerwege.

Dit zijn de eerste 5 punten:

1. **Bron van Stimulus (Source of Stimulus):** Dit is de entiteit die de gebeurtenis initieert. Het kan een menselijke gebruiker zijn, een extern systeem, een computeroperator of een interne systeemcomponent zoals een timer. De aard van de bron (bijv. een vertrouwde gebruiker versus een onbekende hacker) bepaalt vaak hoe het systeem de stimulus moet behandelen.
2. **Stimulus:** Dit is de feitelijke gebeurtenis of conditie die bij het systeem arriveert. Voorbeelden zijn een verzoek om gegevens, een servercrash, een netwerkaanval of de noodzaak om een nieuwe interface te ondersteunen.
3. **Omgeving (Environment):** De omstandigheden waaronder de stimulus optreedt. Een systeem reageert mogelijk anders op een stimulus tijdens normale bedrijfsvoering dan tijdens een herstelfase na een fout of onder extreme overbelasting.
4. **Artefact (Artifact):** Het deel van het systeem dat wordt gestimuleerd.In grootschalige systemen is het zelden het gehele systeem dat direct reageert; vaak is het een specifiek subsysteem, een database of een REST api.
5. **Respons (Response):** De actie die het systeem onderneemt na ontvangst van de stimulus.Dit kan variëren van het correct verwerken van een transactie tot het loggen van een fout, het overschakelen naar een back-up server of het succesvol doorvoeren van een code-aanpassing.



### Stap 4 het kiezen en onderbouwen van een Response Measure

**Opdracht:** Vul stap 6 in voor de scenario's:

> **6. Responsmaatstaf (Response Measure):** Dit is de metric waarmee wordt getoetst of de respons voldoet aan de eisen. Voor prestaties kan dit de latentie zijn (bijv. < 1 seconde), voor beschikbaarheid de tijd om te herstellen (bijv. < 30 seconden) en voor aanpasbaarheid de benodigde inspanning (bijv. < 8 manuren).

Dit is misschien wel de lastigste stap. Bedenk voor de twee scenario's wat de response measure moeten zijn:

- Wat is de eenheid van de response measure?

- Wat is de waarde waar we op toetsen?

- Waar baseer je deze waarde op? 

Hieronder vind je informatie uit het boek *Software Architecture in Practice*, die je kunt gebruiken.

*Google ook naar artikelen en verwijs naar betrouwbare bronnen.*

Een voorbeeld van een keuze en onderbouwing is:

```
Onderbouwing:

We kiezen voor een responstijd van 1,5 seconde.

Volgens onderzoek van Jakob Nielsen gelden de volgende grenzen:

- 0,1 seconde: direct gevoel
- 1 seconde: gebruiker blijft in flow
- 10 seconden: gebruiker haakt af

Bron:
Nielsen, J. – Response Times: The 3 Important Limits

In deze context (een zoekfunctie tijdens piekbelasting) accepteren we een iets hogere grens (1,5 seconde), omdat:

- het systeem onder zware belasting staat
- gebruikers nog steeds in flow blijven onder 2 seconden

We combineren dit met een throughput-eis (200 transacties per seconde) om ook schaalbaarheid te waarborgen.
```



### Achtergrond Performance efficiency:

Voor **performance efficiency** (prestatie-efficiëntie) worden verschillende eenheden of **responsmaatstaven** gebruikt om te bepalen hoe goed een systeem reageert op gebeurtenissen binnen gestelde tijdslimieten en met welk verbruik van middelen. Deze maatstaven maken abstracte eisen meetbaar en testbaar.

Hieronder volgt een uitgebreide uitleg van de belangrijkste responsmaatstaven, hun betekenis en hoe ze worden gemeten:

1. Latentie (Latency / Response Time)
- **Betekenis:** Dit is de tijd die verstrijkt tussen de aankomst van een stimulus (zoals een gebruikersverzoek of een interrupt) en de voltooiing van de respons door het systeem.
- **Meting:** Latentie wordt gemeten in tijdseenheden zoals milliseconden of seconden. Het is belangrijk om niet alleen naar het gemiddelde te kijken, maar ook naar de minimum-, maximum- en mediaanwaarden.
- **Long Tail Latency:** In gedistribueerde systemen of cloud-omgevingen zie je vaak een "long tail", waarbij een klein percentage verzoeken er veel langer over doet (bijv. het 95ste percentiel) door netwerkcongestie of serverwachtrijen.
2. Doorvoersnelheid (Throughput)
- **Betekenis:** Dit is het aantal gebeurtenissen of transacties dat het systeem succesvol kan verwerken binnen een bepaalde tijdsinterval.
- **Meting:** De eenheid is meestal het aantal acties per seconde (bijv. "10.000 berichten per seconde" of "150 transacties per seconde"). Het meten gebeurt door het totaal aantal voltooide verzoeken over een vaste periode te tellen terwijl het systeem onder belasting staat.
3. Middelenverbruik (Resource Utilization)
- **Betekenis:** Dit geeft aan welk percentage van de beschikbare systeemcapaciteit (hardware of software) wordt verbruikt tijdens de verwerking.
- **Meting:**
  - **Hardware:** Het gebruiksniveau van de CPU, geheugen (RAM), netwerkbandbreedte en opslagruimte.
  - **Software:** Het gebruik van softwarematige resources zoals thread pools of buffers.
  - **Energie:** In mobiele of IoT-systemen wordt ook het energieverbruik gemeten (bijv. in kilowattuur of batterijpercentage).
4. Jitter
- **Betekenis:** Jitter is de variatie in de responstijd (latentie) voor een reeks vergelijkbare gebeurtenissen.
- **Meting:** Het wordt berekend door de statistische spreiding tussen opeenvolgende latentiemetingen te analyseren. Een lage jitter is cruciaal voor real-time systemen, zoals video-streaming, om een constante stroom van data te garanderen.
5. Foutpercentage (Miss Rate / Data Loss)
- **Betekenis:** Wanneer een systeem overbelast raakt, kan het gebeuren dat verzoeken niet worden verwerkt, deadlines worden gemist of data verloren gaat.
- **Meting:** Dit wordt uitgedrukt als een percentage van de totale stimuli die niet succesvol zijn afgehandeld (bijv. "minder dan 1% van de berichten mag verloren gaan").

Hoe meet je deze waarden in de praktijk?

Om deze maatstaven vast te leggen, adviseert de literatuur de volgende technieken:

- **Instrumentatie en Logging:** Het systeem moet timing-informatie loggen om precies te kunnen achterhalen waar tijd wordt verbruikt tijdens de verwerking van een verzoek.
- **Load Testing (Belastingstests):** Hierbij wordt het systeem gesimuleerd onder normale belasting, piekbelasting (peak load) of extreme overbelasting (stress testing) om te zien wanneer de responsmaatstaven de gestelde grenzen overschrijden.
- **Monitoring Tools:** Het gebruik van gespecialiseerde sensoren of infrastructuren (zoals een "system monitor" of "metering" voor energie) om real-time data te verzamelen over het verbruik van middelen.
- **Staging Environments:** Voordat software naar productie gaat, worden kwaliteiten zoals performance getest in een "staging omgeving" die de werkelijke productieomgeving zo dicht mogelijk benadert





## Deel B: Het in kaart brengen van scenario's voor Modifiability en Flexibility

Dit onderdeel richt zich op aanpassen van het systeem.

Dit sluit aan bij de kwaliteitsattributen uit ISO 25010:

- **Maintainability (onderhoudbaarheid)**

- **Flexibility (aanpasbaarheid / uitbreidbaarheid)**

Dit gaat over de vragen:

- Hoe makkelijk kunnen we een bug oplossen?

- Hoe eenvoudig kunnen we nieuwe functionaliteit toevoegen?

- Hoe groot is de impact van een wijziging?



### Stap 1 – Het in kaart brengen van stakeholders en use cases

Ook hier begin je bij stakeholders, maar nu gericht op partijen die betrokken zijn bij het aanpassen van het systeem.

Dit is opnieuw het eerste onderdeel van een *Quality Attribute Scenario*:

1. **Bron van Stimulus (Source of Stimulus):**  
   De entiteit die de verandering initieert. Dit is vaak een ontwikkelaar, product owner of beheerder.

**Opdracht:**

- Beschrijf minimaal twee relevante stakeholders die betrokken zijn bij wijzigingen aan het systeem

- Beschrijf per stakeholder wat zij willen veranderen: wat zijn de belangrijkste use cases?



```
**Stakeholder:** Product owner  
**Use case:** Product owner vraagt om een nieuw type vraag toe te voegen  

**Stakeholder:** Backend developer  
**Use case:** Developer lost een bug op in de berekening van scores  

**Stakeholder:** Developer  
**Use case:** Developer past bestaande businesslogica aan
```

### Stap 2 – Werk de context van de use case uit

Net als bij performance wil je weten **wanneer en onder welke omstandigheden** deze wijzigingen plaatsvinden.

**Opdracht:** beantwoord per use case:

- Wanneer gebeurt deze wijziging? (bijv. tijdens sprint, onderhoudsfase)

- Hoe groot is de wijziging? (kleine bugfix vs nieuwe feature)

- Hoe vaak komt dit voor?

- Welk deel van het systeem wordt aangepast?



```
*Situatie:**
Tijdens een sprint ontdekt een developer een fout in de btw-berekening van de facturatiemodule en moet deze herstellen

**Situatie:**
De product owner vraagt om een nieuw type functionaliteit dat toegevoegd moet worden zonder bestaande onderdelen te breken


```

### Stap 3 – Werk de eerste vijf punten van *Quality Attribute Scenario's uit*

**Opdracht:**

Kies één use case per stakeholder en werk een Quality Attribute Scenario uit dat te maken heeft met **Maintainability of Flexibility**. Laat punt zes nog achterwege.

Dit zijn opnieuw de eerste vijf onderdelen:

1. **Bron van Stimulus (Source of Stimulus)**

2. **Stimulus**

3. **Omgeving (Environment)**

4. **Artefact (Artifact)**

5. **Respons (Response)**



```
Source:
Een ontwikkelaar uit het team

Stimulus:
Het verzoek om een kritieke bug in de btw-berekening te herstellen

Environment:
Onderhoudsfase tijdens normale ontwikkeltijd

Artifact:
De broncode van de facturatiemodule en de bijbehorende unit-tests

Response:
De ontwikkelaar lokaliseert de fout, past de code aan, valideert de wijziging met tests en werkt documentatie bij
```

### Stap 4 – Het kiezen en onderbouwen van een Response Measure

**Opdracht:** Vul stap 6 in voor je scenario’s:

> **6. Responsmaatstaf (Response Measure):**  
> De metric waarmee je bepaalt of het systeem voldoende onderhoudbaar of flexibel is.

Denk na over:

- Wat is de eenheid? (tijd, aantal wijzigingen, aantal componenten, etc.)

- Wat is de grenswaarde?

- Waar baseer je deze waarde op?



```
Response Measure:
- De bugfix kost maximaal 4 uur
- De wijziging veroorzaakt geen regressies
- De wijziging blijft beperkt tot één component
- De publieke interface blijft ongewijzigd
```

```
We kiezen voor maximaal 4 uur omdat kleine wijzigingen volgens Continuous Integration principes snel door te voeren moeten zijn.

Bron:
Martin Fowler – Continuous Integration

Kleine wijzigingen moeten:
- snel te implementeren zijn
- beperkte impact hebben

In deze context (een lokale bugfix) verwachten we dat:
- de wijziging beperkt blijft tot één module
- implementatie binnen een halve werkdag mogelijk is

Als dit langer duurt, wijst dit op:
- hoge complexiteit
- slechte modulariteit

De eis "geen regressies" wordt ondersteund door het gebruik van unit-tests.
```

### Voorbeeld: Flexibility (nieuwe functionaliteit)

```
Response Measure:  
- Nieuwe functionaliteit kan worden toegevoegd zonder bestaande code aan te passen
- Maximaal 2 klassen hoeven aangepast te worden
- Implementatie duurt maximaal 1 werkdag

**Onderbouwing:**

We kiezen ervoor dat bestaande code niet aangepast hoeft te worden op basis van het Open/Closed Principle.

Bron:  
Robert C. Martin – Clean Architecture

In deze context betekent dit:

- nieuwe functionaliteit wordt toegevoegd via extensie
- bestaande code blijft stabiel

We beperken de wijziging tot maximaal 2 klassen om impact klein te houden.

Een implementatietijd van 1 werkdag is passend omdat:

- het een uitbreiding is (groter dan een bugfix)
- maar nog steeds beheersbaar moet blijven
```

- 


