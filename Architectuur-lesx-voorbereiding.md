# Architectuur - les 2 - voorbereiding

![Evans-Domain-Driven-Design.jpg](Evans-Domain-Driven-Design.jpg)

## Domain-Driven-Design

De lagenarchitectuur die we in semester drie gebruiken komt voort uit Domain-Driven Design (DDD). Deze manier van ontwerpen is ontstaan vanuit de behoefte om software beter te laten aansluiten op het probleem dat een systeem moet oplossen. In plaats van een systeem primair te organiseren rond technische componenten, richt DDD zich op het domein: de wereld van concepten, regels en processen uit het probleemgebied waarvoor de software wordt gebouwd. Het doel is dat de structuur van de software het domein weerspiegelt, zodat businesslogica duidelijk, begrijpelijk en onderhoudbaar blijft.

Domain-Driven Design is een ontwerpbenadering die in 2003 werd beschreven door Eric Evans. In DDD staat het domeinmodel centraal: een model van de belangrijkste concepten en regels uit het probleemgebied. Ontwikkelaars en domeinexperts werken samen aan een gedeelde taal, zodat begrippen in code, documentatie en gesprekken dezelfde betekenis hebben. Vanuit dit domeinmodel worden vervolgens architectuurkeuzes gemaakt. Een belangrijk gevolg hiervan is dat de kern van de businesslogica wordt gescheiden van technische details zoals databases, frameworks en user interfaces. Dit leidt vaak tot een lagenarchitectuur waarin het domein centraal staat en andere onderdelen daaromheen georganiseerd zijn.

Het belang van Domain-Driven Design ligt vooral in de manier waarop het helpt om complexe systemen beheersbaar te maken. Door de businesslogica expliciet te modelleren en los te koppelen van infrastructuur kan software beter aangepast worden wanneer het domein verandert. Daarnaast zorgt een goed domeinmodel ervoor dat code begrijpelijker wordt, omdat deze de taal van het probleemgebied gebruikt. Om deze reden wordt DDD veel toegepast in moderne softwarearchitecturen, bijvoorbeeld bij grote enterprise-systemen en microservices.

Feiten over DDD:

- Gebruikt door bedrijven zoals Netflix, Amazon en Microsoft

- Fundament voor veel **microservice architecturen** bij +/-30.000 GitHub repositories

- Microsoft beschrijft DDD expliciet als een aanbevolen aanpak voor complexe systemen en microservices.
  
  🔗 [Tackling Business Complexity in a Microservice with DDD and CQRS Patterns - .NET | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/)

## DDD en lagenarchitectuur

Om meer inzicht te krijgen in de relatie tussen Domain-Driven Design en de lagenarchitectuur lezen jullie hoofdstuk 4 uit het boek van Eric Evans. In dit hoofdstuk legt Evans uit waarom het belangrijk is om het domein te isoleren van andere onderdelen van een softwaresysteem. In complexe systemen raken domeinobjecten vaak vermengd met code voor de gebruikersinterface, databases en andere infrastructuur. Hierdoor wordt het domeinmodel moeilijk te herkennen en verliest het zijn waarde als basis voor ontwerpbeslissingen. Om dit te voorkomen introduceert Evans de gelaagde architectuur.

## Opdracht:

**Voor de les:**

**Lezen:**

Lees Hoofstuk 4 van *Domain-Driven-Design* en beantwoord de volgende vragen:

1. Waarom is het volgens Evans belangrijk om het domein te isoleren van de rest en hoe helpt de lagen architectuur daarbij?

2. Wat is volgens Evans het essentiele principe van de lagen architectuur?

3. Waarom maakt de lagen architectuur het makkelijker, of in zijn woorden "less expensive" om een complexe applicatie te onderhouden?

**Na de les**

Maak met je team hoofdstuk **3.2 Lagen (Development view)** aan in jullie [architectuur document.](Architectuur-Document)

- Gebruik het antwoord op de bovenstaande vragen om de lagen binnen jullie componenten te beschrijven. Je kunt daarbij ook gebruik maken van deze voorbeelden en informatie uit semester 3: [Modulaire Architectuur](Modulaire-Architectuur)

- Koppel de keuze voor de lagenarchitectuur ook aan *Quality Attribute Scenarios* uit hoofdstuk 2.

- Voeg UML diagrammen van lagen toe.
