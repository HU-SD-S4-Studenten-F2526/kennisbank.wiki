Deze handleiding legt uit:

- wat **REST** is en welke **constraints** daarbij horen
- aan welke **kwaliteitscriteria** een REST API moet voldoen

Bij elk onderdeel vind je **goede** en **foute** voorbeelden.

---

## 1. Wat is REST?

**REST** staat voor **Representational State Transfer**.  
Het is een *architecturale stijl* voor het bouwen van web-API’s waarbij gewerkt wordt met:

- **resources** (domeinconcepten)
- **representations** (bijv. JSON)
- **gestandaardiseerde HTTP-methodes en statuscodes**

REST is geen framework en geen protocol, maar een set **ontwerpprincipes (constraints)**.

---

## 2. De 5 REST constraints

### 2.1 Client–Server

**Wat betekent dit?**  
Client en server hebben elk een eigen verantwoordelijkheid:

- de **client** regelt presentatie en interactie
- de **server** regelt data en businesslogica

**Waarom?**

- betere schaalbaarheid
- clients en servers kunnen onafhankelijk evolueren

✅ **Goed voorbeeld**

```text
Frontend vraagt data op via /api/persons
Backend levert alleen JSON terug
```

❌ **Fout voorbeeld**

`Backend onthoudt UI-state (bijv. welk scherm open staat)`

---

### 2.2 Stateless interaction

**Wat betekent dit?**  
De server onthoudt **geen sessiestatus** tussen requests.

- Elk request bevat alle informatie die nodig is

- Geen server-side sessions

**Waarom?**

- schaalbaar

- makkelijker debuggen

- requests zijn los van elkaar te begrijpen

✅ **Goed voorbeeld**

`GET /api/orders Authorization: Bearer <jwt-token>`

❌ **Fout voorbeeld**

`Server onthoudt via een sessie-cookie wie de gebruiker is`

### 2.3 Cache

**Wat betekent dit?**  
Responses moeten kunnen aangeven of ze **gecached** mogen worden.

**Waarom?**

- minder netwerkverkeer

- betere performance

✅ **Goed voorbeeld**

`HTTP/1.1 200 OK Cache-Control: max-age=3600`

❌ **Fout voorbeeld**

`Altijd dynamische data teruggeven zonder cache-informatie`

---

### 2.4 Layered System

**Wat betekent dit?**  
Clients weten niet of ze met:

- de echte server praten

- een proxy

- een gateway

- een load balancer

**Waarom?**

- backend kan veranderen zonder impact op clients

✅ **Goed voorbeeld**

`Client praat met /api/* Achterliggende services mogen wijzigen`

❌ **Fout voorbeeld**

`Client is afhankelijk van interne microservice-URLs`

### 2.5 Uniform Interface

**Wat betekent dit?**  
Er is een **gestandaardiseerde manier** van communiceren.

Dit bestaat uit:

1. Resources worden geïdentificeerd met URLs

2. Acties gebeuren via HTTP-methodes

3. Responses zijn zelfbeschrijvend

4. (Optioneel) links naar mogelijke acties (HATEOAS)

✅ **Goed voorbeeld**

`GET /api/persons/42`

❌ **Fout voorbeeld**

`GET /api/getPersonById?id=42`

## 3. Kwaliteitscriteria voor REST services

---

### 3.1 HTTP-methodes: betekenis, safety en idempotentie

De HTTP-specificatie beschrijft een aantal **HTTP-methodes** waarmee een client acties kan uitvoeren op resources op een server.  
Het is belangrijk om de **juiste HTTP-methode** te gebruiken, omdat:

1. de methode **aangeeft wat voor soort actie** de client wil uitvoeren  
2. clients en servers op basis van de HTTP-specificatie **bepaald gedrag mogen verwachten**

Die verwachtingen zijn vastgelegd in twee belangrijke eigenschappen:

- **Safety**
- **Idempotentie**

---

#### Safety (veilig in de zin van: geen state change)

Een HTTP-methode wordt als **safe** beschouwd als deze **niet de intentie heeft om de toestand van de server te wijzigen**.  
Het gaat hierbij dus om **read-only** methodes.

> ⚠️ Safety heeft **niets te maken met beveiliging** (security).  
> Het betekent dat het *veilig is om de methode uit te voeren*, omdat deze geen server state kan aanpassen.

Safe methodes:

- maken cachen eenvoudiger
- kunnen zonder risico herhaald worden
- mogen door clients of proxies automatisch opnieuw worden uitgevoerd

Voorbeeld:

`GET /api/persons`
→ haalt data op, maar verandert niets



---

#### Idempotentie

Een HTTP-methode is **idempotent** als je hetzelfde request **meerdere keren kunt uitvoeren**,  
zonder dat de uiteindelijke toestand van de server verandert.

Dit betekent **niet** dat de response elke keer identiek moet zijn,  
maar dat het **effect op de server hetzelfde blijft**.

Waarom is dit belangrijk?

- maakt API’s robuuster tegen netwerkfouten

- clients mogen requests veilig opnieuw versturen als ze twijfelen of een request is aangekomen

Voorbeeld:

`DELETE /api/persons/42`

- 1e keer → resource wordt verwijderd

- 2e keer → resource was al weg  
  ➡️ eindtoestand is hetzelfde → **idempotent**

| Method  | Bedoeling                                                           | Safe | Idempotent |
| ------- | ------------------------------------------------------------------- | ---- | ---------- |
| GET     | Opvragen van resource(s)                                            | Ja   | Ja         |
| POST    | Aanmaken van een nieuwe resource onder een URL zonder identifier    | Nee  | Nee        |
| PUT     | Aanmaken of volledig vervangen van een resource op basis van de URL | Nee  | Ja         |
| PATCH   | Wijzigen van een deel van een resource                              | Nee  | Nee        |
| DELETE  | Verwijderen van een resource op basis van de URL                    | Nee  | Ja         |
| HEAD    | Opvragen van alleen de headers (bijv. vóór een grote GET)           | Ja   | Ja         |
| OPTIONS | Opvragen van toegestane communicatiemogelijkheden                   | Ja   | Ja         |

#### Praktische interpretatie

- **GET**
  
  - mag *nooit* server state aanpassen
  
  - mag gecached worden

- **POST**
  
  - wordt gebruikt voor *nieuwe* resources
  
  - is **niet idempotent** (meerdere POSTs = meerdere resources)

- **PUT**
  
  - gebruikt een **volledige representatie**
  
  - meerdere PUTs met dezelfde data → zelfde resultaat

- **PATCH**
  
  - wijzigt slechts een *deel* van een resource
  
  - niet idempotent (afhankelijk van implementatie)

- **DELETE**
  
  - meerdere keren uitvoeren mag geen extra effect hebben

---

### 3.2 Juiste statuscode teruggeven

Het teruggeven van de juiste statuscode is erg belangrijk wanneer je een API ontwerpt. Het maakt een bepaalde verwachting duidelijk en clients krijgen zo de mogelijkheid om slim om te gaan als er bijvoorbeeld een redirection moet plaatsvinden of als de client wat verkeerd heeft gedaan.

HTTP status codes worden onderverdeeld 5 categorieën, waarbij het eerste getal steeds de categorie aangeeft (we noemen er hier een paar):

- **1xx Informational**: request ontvangen, verwerking gaat door
  
  - **100 Continue**: wordt gebruikt als een client eerst wil checken of de server het verzoek gaat accepteren, bijvoorbeeld bij grote request bodies.

- **2xx Successful**: request ontvangen, begrepen, en geaccepteerd zonder problemen
  
  - **200 OK**: standaardresponse voor succesvolle afhandeling
  
  - **201 Created**: verzoek is afgehandeld; een resource is succesvol aangemaakt
  
  - **202 Accepted**: verzoek is succesvol binnengekomen, maar de uitvoering volgt nog

- **3xx Redirection**: meer actie is vereist om het verzoek af te handelen
  
  - **303 See Other**: de response voor het request kan worden opgehaald (met GET) via de getoonde URI
  
  - **307 Temporary Redirect**: dit verzoek, niet volgende verzoeken, moet worden herhaald naar een andere URI (met dezelfde method)
  
  - **308 Permanent Redirect**: dit verzoek en volgende verzoeken moeten worden herhaald naar een andere URI (met dezelfde method)

- **4xx Client Error**: de client heeft iets fout gedaan bij het doen van het verzoek
  
  - **400 Bad Request**: algemene fout om aan te geven dat het request van de client niet klopt
  
  - **401 Unauthorized**: lijkt op 403, maar client moet zich authenticeren
  
  - **402 Payment Required**: er moet betaald worden om de request af te handelen (wordt weinig gebruikt)
  
  - **403 Forbidden**: client heeft geen toestemming om de request te laten afhandelen
  
  - **404 Not Found**: resource kan niet gevonden worden
  
  - **405 Method not Allowed**: de betreffende HTTP-methode mag niet worden uitgevoerd
  
  - **406 Not Acceptable**: de gespecificeerde Content-Type kan niet afgehandeld worden

- **5xx Server Error**: het verzoek lijkt er goed uit te zien, maar er gaat iets fout op de server
  
  - **500 Internal Server Error**: algemene fout om aan te geven dat er iets fout is gegaan op de server
  
  - **502 Bad Gateway**: de server gaf de afhandeling door aan een ander systeem, maar daar gaat iets fout
  
  - **503 Service Unavailable**: de server kan het verzoek niet afhandelen vanwege onderhoud of drukte

Deze statuscodes zijn als enum opgenomen in Spring, te vinden in [`HttpStatus`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/HttpStatus.html). Standaard geeft Spring een `200 OK` terug als het een object in de controller teruggeeft en een `500 Server Error` als er iets fout gaat bij de verwerking.

✅ **Goed voorbeeld**

`HTTP/1.1 404 Not Found`

❌ **Fout voorbeeld**

`HTTP/1.1 200 OK { "error": "person not found" }`

---

### 3.3 De URL is een resource

Een URL verwijst naar een **zelfstandig domeinconcept**, geen actie.

✅ **Goed voorbeeld**

`/api/persons /api/persons/42`

❌ **Fout voorbeeld**

`/api/game/start`

---

### 3.4 Correct gebruik van parameters

#### Path parameters – identiteit van een resource

`✅GET /api/persons/42`

#### Query parameters – filteren, zoeken, sorteren

`✅GET /api/persons?prefix=ad`

`✅GET /api/persons?age=30`

#### Request body – representatie van een resource

✅ **Goed voorbeeld**

`POST /api/persons { "name": "Ada", "age": 30 }`

❌ **Fout voorbeeld**

`POST /api/persons?id=42&name=Ada`

---

## 4. Samenvatting – REST checklist

Gebruik deze checklist bij ontwerp en review:

- [ ] URL beschrijft een resource

- [ ] HTTP-method past bij de actie

- [ ] Statuscode klopt met het resultaat

- [ ] Path, query en body correct gebruikt

- [ ] API is stateless

- [ ] Responses zijn begrijpelijk en voorspelbaar

> **API design is een vak.**  
> Deze regels helpen je om **leesbare, schaalbare en beoordeelbare** REST---
> 
> 


