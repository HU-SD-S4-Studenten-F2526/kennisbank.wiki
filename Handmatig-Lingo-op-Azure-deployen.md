# Opdracht: Lingo handmatig deployen in Azure

Disclaimer: de stappen zijn hoogover uitgeschreven. Hier en daar zul je wat impliciete stappen zelf ook moeten uitvoeren.

## Doel van deze opdracht

In deze opdracht doe je eerste ervaring op met handmatig deployen naar Azure.

Het doel is **niet** dat alles perfect werkt of dat Lingo applicatie al volledig werkt.
Het doel is dat je snapt:

- welke Azure resources je nodig hebt.
- welke stappen nodig zijn om iets live te krijgen.
- waar je in de praktijk tegenaan loopt.

## Leerdoelen

Na deze opdracht kun je:

1. Een Azure SQL-server en database aanmaken (free tier waar mogelijk).
2. Een backend `.jar` deployen naar een Azure App Service.
3. De Azure backend koppelen aan de Azure db.
4. Een container deployen naar een tweede Azure App Service.
5. Uitleggen welke keuzes/uitdagingen je tijdens deployen bent tegengekomen.

## Benodigdheden

- Azure-account met actieve subscription van je projectgroup.
- Java backend artifact: een gebouwde `.jar`. → `mvn clean package` van het lingo project

## Tips

- Gebruik duidelijke namen voor resources, bijvoorbeeld:
    - `rg-lingo-<team>`
    - `sql-lingo-<team>`
    - `sqldb-lingo-<team>`
    - `app-lingo-backend-<team>`
    - `app-lingo-frontend-<team>`
- Gebruik bij `Location`, een regio dicht bij Nederland (Bijv. `Europe Germany West`).
    - let op, sommige locations ondersteunen niet de sql server met de Azure for Students, west europe mag bijvoorbeeld dan weer niet. (Europe) Germany West Central werkt juist weer wel
- !!! Zet resources na afloop uit om kosten te beperken!!!

---

## Opdracht 1 - Maak een gratis Azure SQL Database

> Doel: je hebt een SQL server en een lege database in Azure.

1. Log in op de Azure Portal.
2. Maak een nieuwe **Resource Group** aan (of gebruik een bestaand).
3. Zoek op **Azure SQL Database** en klik op **Create** klik op **SQL Database (free offer)**."
4. Creëer een nieuwe database server
    - Kies een unieke servernaam (bijv. `sql-lingo-<team>-<user>`).
    - Kies voor `Use both SQL and Microsoft Entra authentication`
    - Kies een admin user en sterk wachtwoord, SLA DEZE OP!!! Je hebt deze nodig om verbinding te maken
5. Rond de wizard af en maak de resource aan.

### Checkpoint Opdracht 1

- Je ziet in Azure een SQL server en een SQL database met status `Online`.

## Opdracht 1 - Vervolg

> Doel: je kunt verbinding maken met de database en weet waar je de connection string vindt.

1. Open de SQL database resource en ga naar **Connection strings**.
2. Kopieer de JDBC connection string
3. Vervang `<username>` en `<password>` in de connection string door de admin credentials die je hebt ingesteld.
4. Test de verbinding vanuit een database client, bijvoorbeeld: `Intellij Database tool`.
5. Fix eventuele de connection errors
6. Test door lokaal de backend te draaien tegen de Azure db

## Opdracht 2 - Deploy backend `.jar` naar `Azure App Service`

> Doel: je backend is deployed als `Azure App Service`.

1. Compileer lokaal je Lingo backend als `.jar`.
2. In Azure Portal: maak een nieuwe **Web App** aan.
3. Kies:
    - runtime voor Java (versie passend bij jullie backend);
    - gebruik pricing plan F1 (gratis tier);
    - unieke appnaam (bijv. `app-lingo-backend-<username>`).
    - Skip database creation, we gebruiken de SQL database van opdracht 1.
    - Disable continuous deployment, we deployen handmatig.
    - Enable basic authentication
4. Open de nieuwe Web App en ga naar **Deployment Center**.
5. Kies een handmatige deploymethode om je `.jar` te uploaden.
7. Check de logs om te zien of de app succesvol is gestart. Gebruik hiervoor de `Log stream` in App Service.
8. Als de app niet start, check de error logs, probeer te begrijpen waarom dit fout gaat en hoe je dit kan oplossen.
9. Hoe ga je nu de azure backend testen? Denk hier over na, probeer te valideren dat je een actie op de backend kan uitvoeren die een resultaat uit de db teruggeeft. Hoe doe je dit?

## Afronding

- Stop de Azure services om kosten te beperken.

> Tip: Het is helemaal prima als niet alles werkt. Deze opdracht draait om ervaring opdoen met het deploymentproces.
