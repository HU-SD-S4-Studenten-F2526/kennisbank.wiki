In een modulaire architectuur kunnen we packages maken die een bepaalde rol van betekenis spelen binnen het systeem. Grote softwaresystemen zijn vaak ingedeeld in packages op verschillende niveaus die elk een andere rol vertegenwoordigen. Een bijkomend voordeel is dat elk softwareteam tegelijkertijd aan een ander onderdeel kan werken. Een typische packagestructuur is als volgt: 

1. Op het hoofdniveau vertegenwoordigt een package een component: een losstaand onderdeel dat ziet op een subdomein van het systeem. 

2. De packages die daaronder hangen kan je vaak beschouwen als lagen die zien op een bepaalde soort logica of abstractieniveau. 

3. Ten slotte kan men per laag packages opnemen om overzichtelijk specifieke deelgebieden aan functionaliteit te groeperen. Dit zijn algemene subsystemen. 

In sommige software projecten zijn lagen en componenten omgedraaid: eerst een indeling in lagen en vervolgens een indeling in losstaande componenten.

Maar wat betekenen deze rollen precies?

## 1. Componenten

Een component is een opzichzelfstaand onderdeel van een softwaresysteem dat ziet op een bepaald deelgebied aan functionaliteit, bijvoorbeeld op een bepaald subdomein. Met een package diagram kan je aangeven welke logische componenten er zijn en hoe de relaties onderling verlopen. Logische componenten zijn een eerste groepering van algemene verantwoordelijkheden op basis van functionaliteit of subdomein. 

In Figuur 5.1 is een package diagram opgenomen dat delogische componenten en de relaties ertussen toont van het casinoproject dat we in semester 3 backend behandelden.

![Modulaire-Architectuur-Componenten.md.png](Modulaire-Architectuur-Componenten.md.png)

De indeling in logische componenten is de eerste stap. Als je deze logische componenten gaat bouwen dan maak je de stap naar *fysieke componenten*.

Vaak kun je fysieke componenten aanwijzen op basis van de herkende logische componenten. Dit zijn componenten die niet alleen logisch samenhangen, maarook als zodanig gerealiseerd (kunnen) worden. 

Vaak kan een fysieke component (met wat kleine aanpassingen) aangeboden worden alszelfstandige Java-package,-module of-applicatie. 

Een fysieke component biedt een manier aan om ermee te praten (een provided interface, ook: componentfacade). Dit is een verzameling aan services, exceptions en data transfer objecten (DTOs) om met het component te praten.

Het is de bedoeling dat andere modules binnen het systeem alleen via deze provided interface praten met het component en niet de interne klassen rechtstreeks
aanspreken. Dit noemt men **de facade convention**. Het is een voorbeeld van implementation hiding door middel van abstractie. Er is dus een soort inkapseling vanklassen binnen de package van een component, terwijl er alleen met de provided interface (de facade) gepraat wordt.

Om componenten van elkaar los te koppelen, proberen we binnen een component
dan ook niet afhankelijk te zijn van de (interne) domeinobjecten van een andere component. We kunnen daarvoor in de applicatie-laag met basistypen of DTOs te werken als vertalingsslag tussen het domein en de buitenwereld. Op die manier koppel je niet de buitenwereld aan de interne toestand van zo’n component. Als we naar het Chips-component kijken, zien we dat de componentfacade bestaat uit de ChipsService en een Balance. De ChipsService biedt de use cases aan van de Chips-component, terwijl de Balance een data transfer object is met primitieve
waarden.

![Modulaire-Architectuur-facade-convention.png](Modulaire-Architectuur-facade-convention.png)

De packaging binnen een component vindt plaats op basis van de functionele samenhang, terwijl de koppeling slechts plaatsvindt tegen de klassen van de provided interface. Dit kan bijdragen aan het bereiken van high cohesion en loose coupling. De provided interface kan aangeroepen worden door een andere component, een framework of een extern systeem. Zoals in Figuur 5.2 is te zien, wordende in de Chips component van het casinoproject de use case-gerichte, taakspecifieke diensten geboden door (onder andere) de ChipsService.

Soms moet een component ook praten met andere modules of externe systemen. Dan biedt een component een required interface (ookwel: componentgateway) aan. Dit is vaak een beschrijving van diensten die het component af wil nemen, bijvoorbeeld van een ander component, een framework of een extern systeem. In Figuur 5.2 kunnen we zien dat de Chips component diensten nodig heeft die zijn
gedefinieerd in de ChipsRepository. Dit zullen diensten zijn die te maken hebben met het opslaan van Chips. Dit wordt vaak ingevuld door een framework of
library. In het casinoproject is dat een interface van Spring JPA.

In Java en andere object-georiënteerde talen zal je bij een required interface vaak een interface of abstracte klasse gebruiken. Deze geeft aan met (abstracte) publieke methoden welke functionaliteiten vereist zijn. Een implementerende klasse kan, door de interface te implementeren of de abstracte klasse te extenden, aangeven dat het de benodigde functionaliteit aanbiedt in diens publieke methodes.  

Het achterliggende mechanisme hiervoor is polymorfisme. De belofte is dat een component in zijn geheel vervangen kan worden. Het vervangend component moet dan wel voorzien in de vereiste functionaliteiten (required interface).  

**Wat zijn de components binnen het casinoproject?** 

Hoewel we in dit project minder strikt omgaan met typische regels voor fysieke componenten, zou je van de structuur van het casinoproject een UML-componentdiagram kunnen maken zoals te zien in Figuur 5.3. De controllers (provided interfaces) zijn bedoeld om door Spring te worden aangeroepen wanneer een bepaald web request moet worden afgehandeld, terwijl de repositories (required interfaces) zijn bedoeld om door Spring te worden geïmplementeerd op basis van de benodigde opslagbehoeften. Ook worden er application services aangeboden (provided interface) die zowel aangeroepen worden door de controllers van de component zelf als door de application services van andere components.  

Figuur 5.3: Een UML-componentdiagram van het casinoproject.  

![Modulaire-Architectuur-componenten-diagram.png](Modulaire-Architectuur-componenten-diagram.png)

## 2. Lagen

Een applicatie, of een deel ervan, is vaak opgedeeld in lagen die elk verantwoordelijk zijn voor een ander soort logica binnen het systeem. Het afhandelen van gebruikersinteractie is bijvoorbeeld iets heel anders dan het uitdelen van kaarten in een kaartspel of het opslaan van een speelronde. Een gelaagde structuur helpt niet alleen met het terugvinden van bepaalde klassen op basis van het soort logica dat het betreft. Bij een losgekoppeld ontwerp kunnen lagen of onderdelen ervan gemakkelijk uitgewisseld worden.  

![Modulaire-Architectuur-componenten-lagen-soorten.png](Modulaire-Architectuur-componenten-lagen-soorten.png)

Gelaagde architecturen komen in verschillende soorten en maten. Sommige applicaties zijn eerst opgesplitst in componenten en vervolgens ingedeeld in lagen. Andere zijn eerst opgesplitst in lagen, waarin vervolgens losse componenten zijn te bespeuren. Het aantal lagen kan variëren tussen de twee en vijf lagen. Dit hangt af van de verschillende soorten logica en de specifieke architecturale eisen van de onderdelen binnen een project.  

Hierbij kan je denken aan de volgende soorten logica:

**Presentatielogica** Het opbouwen en onderhouden van communicatie met de gebruiker.  

**Taakspecifieke logica**Het coördineren van taakuitvoering en het afhandelen van taakspecifieke functionaliteit. In een bijbehorende laag zitten meestal applicatieservices die use cases omzetten naar domeinacties met behulp van infrastructuurabstracties. Meestal geeft een applicatieservice een DTO terug.  

**Domeingenerieke logica**Het leveren van generieke functionaliteit die te maken heeft met het interessegebied van de business. Domeinconcepten, business rules en entiteiten vind je vaak in lagen met deze verantwoordelijkheid.  

**Infrastructuurabstractie logica**Het vertalen van functionele (technologie-onafhankelijke) vragen in technologieafhankelijke vragen aan de infrastructuur. Hierin zitten meestal interfaces of abstracte klassen die door infrastructuurklassen moeten worden ingevuld (gateways).  

**Infrastructuurlogica**Het leveren van breed herbruikbare, niet businessspecifieke diensten, zoals data persistentie, security, logging, deployment, etcetera.  

### Regels

Zoals er voor components geldt dat aanroepen naar binnen toe via de provided interface moet gebeuren en aanroepen naar buiten toe via de required interface moet gebeuren, zo gelden er voor lagen ook vaak regels. In het geval van lagen zijn deze gebaseerd op het soort logica of het abstractieniveau.  

Een veelvoorkomende regel is dat de afhankelijkheden enkel mogen plaatsvinden van hoger gelegen lagen naar lager gelegen lagen en niet andersom. Back calls zijn niet toegestaan. Een alternatief voor deze regel is dat afhankelijkheden enkel van buiten naar binnen mogen lopen: van een flexibele infrastructuur (presentation en persistentie) naar een stabiele kern (business logic). Vaak kan je afhankelijkheden omdraaien door een interface of abstracte klasse tussen lagen op te nemen.  

Een andere regel die je in strict layered architectures tegenkomt is dat afhankelijkheden geen lagen mogen overslaan. Skip calls zijn dan niet toegestaan: tussen een hoger gelegen laag en een lager gelegen laag mag er alleen een afhankelijkheid zijn als er in de bedoelde architectuur geen andere laag tussen hoort te zitten. Bij een drielagenarchitectuur (bijvoorbeeld: presentatie, domein, data) mogen klassen in de presentatielaag dan niet rechtstreeks praten met klassen in de datalaag. Daar moet een afhankelijkheid op een domein-module tussenzitten. Dit is vaak ook op te lossen door een tussenliggende interface op te nemen. De reden om dit op deze manier in te richten is om de koppeling tussen lagen te reduceren en het makkelijker te maken lagen (of delen daarvan) makkelijk en flexibel inwisselbaar te maken. In relaxed layered architectures kom je deze regel overigens niet tegen.  

### Hoeveel lagen hebben onze voorbeeldprojecten?

![Modulaire-Architectuur-componenten-lagen-die-wij-gebruiken.png](Modulaire-Architectuur-componenten-lagen-die-wij-gebruiken.png)

## 3. Samenvatting

In dit hoofdstuk hebben we onderzocht op welke manier we een project kunnen indelen in modules ten behoeve van de onderhoudbaarheid ervan. We hebben kennisgemaakt met softwarearchitectuur en verschillende modulesoorten.  

### Modulaire architectuur

Een modulaire architectuur is opgebouwd uit verschillende modules die elk hun eigen rol hebben binnen het gehele project.  

Fysieke componenten zijn algemene groeperingen van deelfunctionaliteit die een provided interface of componentfacade aanbieden waar het component mee aangesproken kan worden. Ook kunnen ze een required interface of componentgateway verlangen waarin de door het component benodigde diensten worden beschreven. Een component verbergt diens implementerende klassen. Daarom mag er alleen via de provided interface met het component gepraat worden (facade convention).  

Componenten kunnen worden ingedeeld in lagen naar gelang het soort logica dat daarin een rol speelt en in hoeverre een onderliggende laag hergebruikt kan of moet worden. Andersom kan een architect ervoor kiezen om lagen onder te verdelen in componenten. De aanroepen binnen een lagenmodel lopen alleen van boven naar beneden (back call ban). In een strikte laging mogen er geen lagen worden overgeslagen (skip call ban).  

Binnen componenten en lagen kunnen samenhangende modules in het algemeen worden aangegeven met subsystemen. Dit is bijvoorbeeld handig voor het aanwijzen van deelgebieden binnen een domein.  

Een onderhoudbare packagestructuur is begrijpelijk opgesteld, zodat je zaken kunt terugvinden. Het helpt om aan te sluiten bij de bedoelde architecturale verdeling.  
