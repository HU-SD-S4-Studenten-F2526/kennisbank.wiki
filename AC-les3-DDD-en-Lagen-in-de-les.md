# Opdracht in de les: Development view, lagen en ArchUnit

In deze les verbinden jullie drie dingen aan elkaar:

1. de lagenarchitectuur zoals beschreven door Evans en DDD;
2. de Development view in jullie architectuurdocument;
3. het bewaken van architectuurafspraken met ArchUnit of een onderbouwd alternatief.

Het doel is dat jullie niet alleen beschrijven hoe de code georganiseerd zou moeten zijn, maar ook aantoonbaar onderzoeken of de code daar nog aan voldoet.

## Taakverdeling binnen het team

Verdeel de "rollen" hieronder. Bij teams van 3 combineer je rollen. Bij teams van 5 kan één rol door twee studenten worden opgepakt.

### Rol 1: schrijver Development view

Deze student is verantwoordelijk voor de eerste versie van hoofdstuk **3.2 Lagen (Development view)** in het architectuurdocument.

Deze student beschrijft:

- welke lagen jullie onderscheiden;
- welke verantwoordelijkheid elke laag heeft;
- welke packages of modules bij elke laag horen;
- waar businesslogica hoort te staan;
- welke afhankelijkheden tussen lagen wel en niet zijn toegestaan.

### Rol 2: codebase-analist

Deze student onderzoekt hoe de lagen op dit moment terugkomen in de codebase.

Deze student kijkt naar:

- waar de belangrijkste businessregels nu staan;
- of het domein als aparte laag herkenbaar is;
- waar businesslogica mogelijk in services, controllers of repositories terecht is gekomen;
- welke plekken in de code afwijken van de bedoelde architectuur;
- welke risico’s dat oplevert voor onderhoudbaarheid, wijzigbaarheid, testbaarheid of uitbreidbaarheid.

### Rol 3: ArchUnit-onderzoeker

Deze student onderzoekt of ArchUnit zinvol toepasbaar is op het project.

Deze student werkt aan:

- het toevoegen of onderzoeken van ArchUnit in het project;
- het formuleren van één of meer mogelijke architectuurregels;
- het schrijven van minimaal één ArchUnit-test als dat haalbaar is;
- het analyseren waarom ArchUnit eventueel nog niet goed toepasbaar is;
- het vastleggen van wat nodig is om ArchUnit later wél zinvol toe te passen.

### Rol 4: kwaliteitskoppeling en QAS

Deze student koppelt de lagenarchitectuur aan een *Quality Attribute Scenario* uit hoofdstuk 2.

Deze student beschrijft:

- welk Quality Attribute Scenario relevant is;
- waarom de lagenarchitectuur helpt bij dat scenario;
- welke impact een wijziging heeft op componenten, data, interfaces en risico’s;
- hoe de gekozen architectuur bijdraagt aan onderhoudbaarheid, wijzigbaarheid, testbaarheid of uitbreidbaarheid.

### Rol 5: diagrammen en overdracht

Deze student maakt of actualiseert de UML-diagrammen en denkt alvast na over de eindfase.

Deze student werkt aan:

- een package diagram, componentdiagram of klassendiagram;
- het zichtbaar maken van lagen en afhankelijkheden;
- codereferenties die later bruikbaar zijn in de overdracht;
- notities voor `technical-debt.md` of overdrachtsdocumentatie;
- de vertaling naar de eindpresentatie: wat betekent dit voor risico, kosten, onderhoudbaarheid en toekomstige wijzigingen?

## Samenvoegen en controleren

Aan het einde van de les voegen jullie de onderdelen samen. Controleer als team of het geheel klopt.

Gebruik daarbij deze controlevragen:

- Is duidelijk waar businesslogica hoort te staan?
- Is duidelijk welke lagen jullie hebben en hoe die terugkomen in de code?
- Is duidelijk welke afhankelijkheden zijn toegestaan en welke niet?
- Is duidelijk wat ArchUnit wel en niet kan aantonen?
- Is duidelijk waar de codebase nog afwijkt van de bedoelde architectuur?
- Is duidelijk welk risico dat oplevert?
- Is duidelijk welke maatregel jullie nemen tegen verdere architectural erosion?
- Is duidelijk hoe dit later terugkomt in de eindpresentatie en overdracht?


