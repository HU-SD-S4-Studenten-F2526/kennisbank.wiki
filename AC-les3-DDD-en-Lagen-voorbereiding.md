# Architectuur - les 2 - voorbereiding

## Doel van de les

In de les behandelen we eerst 4+N views: indicator **5.2 De student werkt volgens het 4+N viewmodel**.

Vervolgens zoomen we in op de "Development view". In dit stuk van je architectuurdocument beschrijf je de lagen-architectuur van je codebase. We gaan hier in de les mee aan de slag. Ook behandelen we ArchUnit, een statische code analyse tool waarmee je kan automatisch kan checken of jouw codebase aan de gegeven architectuur voldoet. Hiermee raken we **5.7 Code past aantoonbaar bij de architectuur** en **7.1 Conform ontwerp wordt bewaakt**.

De lagen-architectuur en het rijke domein model komen uit *Domain Driven Desing*. Dit is een belangrijke en veelgebruikte ontwerpbenadering binnen software development. Het is daarom belangrijk om er kennis van te hebben.

**Ter voorbereiding kun je de tekst over DDD hieronder lezen**.



## Wat gaan we daarmee doen in de les?

We komen in de slides van de les terug op DDD. Ook komt deze voorkennis van pas bij het maken van het hoofdstuk over lagen in je architectuur-document.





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

Om meer inzicht te krijgen in de relatie tussen Domain-Driven Design en de lagenarchitectuurbespreken we hoofdstuk 4 uit het boek van Eric Evans. 

In dit hoofdstuk legt Evans uit waarom het domein apart moet worden gehouden van de rest van de applicatie. Het domein is het deel van de software waarin de kern van het probleem zit: de begrippen, regels en processen die horen bij de business. In een applicatie voor bijvoorbeeld bankieren gaat het dan niet om schermen, knoppen, databases of netwerkverkeer, maar om regels zoals: elke bijschrijving moet een bijbehorende afschrijving hebben. Volgens Evans is dat domein vaak maar een klein deel van de totale codebase, terwijl het voor het succes van de software juist het belangrijkste deel is. Als domeincode vermengd raakt met UI-code, databasecode, infrastructuur of technische details, wordt het moeilijk om het model te zien, te begrijpen en verder te ontwikkelen. Het gevolg is dat veranderingen in de gebruikersinterface of database onbedoeld invloed kunnen hebben op businessregels, en dat de businesslogica verspreid raakt over allerlei technische plekken in het systeem.

De lagenarchitectuur helpt om dat probleem te voorkomen door verantwoordelijkheden te scheiden. Evans onderscheidt daarbij onder andere user interface, application, domain en infrastructure. De user interface toont informatie en interpreteert gebruikerscommando’s. De application layer coördineert wat de software moet doen, maar bevat zelf geen businessregels. De domain layer bevat de concepten, regels en toestand van het domein. De infrastructure layer levert technische voorzieningen, zoals persistentie, messaging of communicatie met andere systemen. Door deze scheiding kunnen ontwikkelaars zich bij het domein richten op het uitdrukken van het domeinmodel, zonder tegelijk te moeten nadenken over schermlogica, opslagtechniek of technische frameworks. Voor domain-driven design is vooral deze isolatie van de domain layer cruciaal: daar “leeft” het model.

Het essentiële principe van de lagenarchitectuur is volgens Evans dat een complex programma wordt opgedeeld in lagen, waarbij elke laag een samenhangende verantwoordelijkheid heeft en alleen afhankelijk is van lagen onder zich. Code in een hogere laag mag dus gebruikmaken van code in een lagere laag, maar niet andersom. Communicatie omhoog moet via indirecte mechanismen verlopen, bijvoorbeeld via patterns zoals callbacks of observers. Dit principe zorgt ervoor dat de afhankelijkheden in één richting lopen en voor *loose coupling*. De technische details ondersteunen het domein, maar mogen het domein niet gaan bepalen.

Volgens Evans maakt deze architectuur onderhoud “less expensive” omdat gescheiden lagen minder sterk met elkaar verweven zijn. Een wijziging in de gebruikersinterface hoeft dan niet door te werken in de domeinlogica. Een wijziging in de database hoeft niet te betekenen dat de businessregels herschreven moeten worden. Elke laag kan zich in een ander tempo ontwikkelen en kan door andere mensen of teams worden aangepast, zonder dat telkens het hele systeem opnieuw begrepen moet worden. Dat is vooral belangrijk bij complexe applicaties: de kosten van onderhoud zitten niet alleen in het typen van nieuwe code, maar vooral in het begrijpen waar een wijziging thuishoort en welke gevolgen die wijziging heeft.

Evans benadrukt daarbij dat isolatie niet betekent dat lagen niets met elkaar te maken hebben. Ze moeten juist samenwerken, maar op een gecontroleerde manier. De application layer mag bijvoorbeeld domeinobjecten aansturen, maar moet geen domeinregels overnemen. De infrastructure layer mag technische services leveren, maar moet het domeinmodel niet vervormen. Wanneer die scheiding lukt, kan het domeinmodel rijker en preciezer worden. Ontwikkelaars kunnen dan blijven werken aan een model dat de business werkelijk uitdrukt, in plaats van aan een systeem waarin businesslogica verstopt zit tussen knoppen, queries, controllers en frameworkcode.




