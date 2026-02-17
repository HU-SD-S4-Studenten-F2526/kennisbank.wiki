# Continuous Delivery, Continuous Delivery en Continuous Deployment

## 1. Waar staan we nu? Continuous Integration als fundament

In de vorige les hebben jullie een Continuous Integration (CI) pipeline gebouwd. Dat betekent dat elke wijziging die jullie maken regelmatig wordt samengevoegd met de gedeelde hoofdbranch van het project: meestal de **main**-branch.

Continuous Integration draait om één fundamenteel principe:  
**integratie vindt continu plaats, niet aan het einde van het project.**

Elke keer dat iemand code pusht naar main:

- wordt de applicatie automatisch gebouwd,

- draaien geautomatiseerde tests,

- en wordt gecontroleerd of de wijziging het systeem niet heeft “gebroken”.

Dit verkleint de risico’s van softwareontwikkeling enorm. Zonder CI kunnen onderdelen van een systeem weken los van elkaar ontwikkeld worden, waarna ze pas vlak voor een deadline samenkomen. Dat leidt vaak tot onverwachte fouten, grote merge-conflicten en stressvolle integratiefases – ook wel “integration hell” genoemd.

Met CI verschuift het paradigma. In plaats van:

> “We hopen dat het werkt wanneer we alles samenvoegen.”

wordt het:

> “We bewijzen continu dat het systeem niet kapot is.”

Maar een systeem dat bouwt en tests haalt, is nog niet automatisch productie-klaar. Daar begint Continuous Delivery.

## 2. Continuous Delivery

Continuous Delivery betekent dat de software op elk moment in een staat verkeert waarin deze veilig naar productie kan worden gebracht. Het gaat dus niet alleen om werkende code, maar om een releasable systeem.

Het belangrijke verschil met CI is dat CI zich vooral richt op technische integratie, terwijl Continuous Delivery zich richt op het leverbaar maken van waarde.

In een Continuous Delivery-proces wordt elke wijziging niet alleen gebouwd en getest, maar ook door een bredere deployment pipeline geleid. Die pipeline controleert of de wijziging geschikt is om daadwerkelijk aan gebruikers te leveren.

Dat kan onder andere betekenen dat:

- er naast unit tests ook integratie- en acceptatietests draaien,

- de applicatie automatisch wordt uitgerold naar een test- of stagingomgeving,

- configuraties correct worden toegepast,

- en eventueel aanvullende controles plaatsvinden.

Een belangrijk punt is dat Continuous Delivery niet betekent dat alles volledig automatisch moet gebeuren. Het kan bijvoorbeeld heel goed zijn dat een tester handmatig acceptatietests uitvoert in een testomgeving, of dat een Product Owner een feature functioneel beoordeelt voordat deze naar productie mag.

Het verschil zit niet in de afwezigheid van menselijke controle, maar in het feit dat de software technisch klaar is om te releasen. De beslissing om daadwerkelijk live te gaan is vaak een zakelijke keuze. Misschien wil men wachten tot een marketingmoment, of meerdere kleine wijzigingen bundelen.

Continuous Delivery betekent dus:

> We kunnen op elk moment releasen.  
> Of we het doen, is een bewuste keuze.

## 3. DTAP binnen Continuous Delivery

Veel organisaties werken met een DTAP-structuur: Development, Test, Acceptance en Production.

In traditionele projecten zijn deze omgevingen vaak verschillend ingericht. Deployment naar elke omgeving gebeurt met aparte scripts of zelfs handmatig. Hierdoor ontstaan verschillen tussen omgevingen. Wat werkt in Development, werkt soms niet in Production.

Continuous Delivery verandert dit niet door DTAP af te schaffen, maar door het proces tussen die omgevingen te standaardiseren en te automatiseren.

In een volwassen proces:

- wordt deployment naar Test en Acceptance automatisch uitgevoerd door dezelfde pipeline,

- is het verschil tussen omgevingen expliciet vastgelegd in configuratie,

- en is het deploymentproces overal identiek.

Het doel is dat Production geen “speciale omgeving” meer is waarvoor aparte handelingen nodig zijn. Het moet simpelweg de volgende stap zijn in dezelfde keten.

Dat verkleint het risico dat productie zich anders gedraagt dan de eerdere omgevingen.

## 4. Infrastructure as Code

Een belangrijk concept binnen Continuous Delivery is **Infrastructure as Code (IaC)**.

Traditioneel werd infrastructuur handmatig ingericht. Een systeembeheerder maakte een server aan, installeerde software, configureerde rechten en stelde netwerken in. Veel van die kennis zat in hoofden of losse documentatie.

Infrastructure as Code betekent dat de infrastructuur zelf wordt beschreven in code of configuratiebestanden. Denk aan scripts of declaratieve bestanden die exact beschrijven:

- welke servers nodig zijn,

- welke software geïnstalleerd moet worden,

- welke poorten openstaan,

- welke omgevingsvariabelen ingesteld zijn.

Deze configuratie wordt opgeslagen in versiebeheer, net als de applicatiecode.

Het voordeel daarvan is groot:

- Omgevingen worden reproduceerbaar.

- Wijzigingen zijn traceerbaar.

- Configuratiefouten worden zichtbaar in code reviews.

- Nieuwe omgevingen kunnen automatisch worden aangemaakt.

Infrastructure as Code zorgt ervoor dat infrastructuur niet langer een handmatige en foutgevoelige activiteit is, maar onderdeel wordt van hetzelfde gecontroleerde proces als de software zelf.

## 5. De “stop-the-line” mentaliteit

Een essentieel cultureel element binnen CI en Continuous Delivery is de zogenaamde **stop-the-line mentaliteit**.

Dit principe komt oorspronkelijk uit de Lean manufacturing. Het idee is eenvoudig: als er een probleem optreedt in de productielijn, wordt de lijn stilgelegd totdat het probleem is opgelost.

Toegepast op software betekent dit:

Als de build faalt of een test rood wordt, stopt het team met het ontwikkelen van nieuwe functionaliteit totdat de pipeline weer groen is.

Dit klinkt streng, maar het voorkomt een belangrijk probleem: normalisatie van fouten. Wanneer teams gewend raken aan een kapotte build, verliezen ze vertrouwen in hun feedbackmechanisme. Nieuwe fouten worden moeilijker te herleiden, technische schuld groeit en de kwaliteit daalt.

Een stop-the-line mentaliteit zegt:

> Een kapotte pipeline is een noodsituatie.

Het is geen bijzaak en geen taak voor “later”. Het herstellen van de betrouwbaarheid van het systeem heeft prioriteit boven nieuwe features. Dit vraagt discipline en gezamenlijke verantwoordelijkheid. Het betekent ook dat kwaliteit niet wordt gezien als een aparte fase, maar als een continue activiteit.

## 6. Continuous Deployment

Continuous Deployment gaat een stap verder dan Continuous Delivery.

Bij Continuous Delivery is de software altijd klaar om live te gaan, maar wordt de laatste stap vaak bewust uitgevoerd door een mens.

Bij Continuous Deployment wordt elke wijziging die succesvol door de volledige pipeline komt automatisch uitgerold naar productie.

Er is geen aparte releasehandeling meer. De pipeline zelf is de release.

Dit vereist een extreem hoog vertrouwen in:

- de geautomatiseerde tests,

- de stabiliteit van de infrastructuur,

- monitoring en logging,

- en de mogelijkheid om snel terug te draaien bij problemen.

Continuous Deployment werkt vooral goed bij systemen waar kleine, frequente wijzigingen mogelijk zijn en waar snelle feedback van gebruikers belangrijk is.

Het is niet altijd geschikt voor sterk gereguleerde omgevingen of systemen met formele goedkeuringsprocedures.

## 7. Samenvattend verschil

Continuous Delivery betekent dat het systeem altijd in een productieklare staat verkeert.  
Continuous Deployment betekent dat elke succesvolle wijziging automatisch productie bereikt.

Oftewel:

- Continuous Delivery: *We kunnen altijd releasen.*

- Continuous Deployment: *We releasen altijd.*
