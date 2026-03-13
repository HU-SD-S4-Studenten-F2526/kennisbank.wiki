# Workshop: backend automatisch deployen naar Azure met GitHub Actions

## Doel van deze workshop

In deze workshop automatiseer je de backend-deploy van Lingo naar Azure App Service.

Jullie hebben in de voorbereiding de backend al **handmatig** gedeployed. Tijdens deze workshop vervang je die handmatige stap door een **GitHub Actions workflow**.

Doelen zijn dat je ervaart:

- welke extra stappen nodig zijn om van handmatig deployen naar CD te gaan;
- hoe GitHub Actions en Azure App Service aan elkaar gekoppeld worden;
- waar deployment pipelines in de praktijk stuk kunnen lopen.

## Leerdoelen

Na deze workshop kun je:

1. Uitleggen welke informatie GitHub nodig heeft om naar Azure App Service te deployen.
2. Een eenvoudige GitHub Actions workflow instellen voor een Java backend.
3. Een deployment run starten en de logs interpreteren.

## Uitgangssituatie

Deze workshop bouwt voort op de voorbereiding:

- de backend van Lingo is al een keer **handmatig** gedeployed naar een Azure App Service;
- jullie hebben toegang tot de Azure subscription en de bestaande App Service.

> Heb je de handmatige deploy nog niet gedaan? Rond dan eerst de stappen uit `Workshop-CD-Handmatig-Azure.md` af.

## Benodigdheden

- GitHub repository van je Lingo-project
- Azure Portal met toegang tot de bestaande backend App Service
- Gebouwde Java backend (`.jar`), bijvoorbeeld via `mvn clean package`

## Stappen

1. Bepaal op welke events de CD workflow moet worden uitgevoerd.
2. Volg https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=applevel%2Cjava#manually-set-up-a-github-actions-workflow
   * Pas de voorbeeldworkflow aan je situatie aan. Gebruik de bestaande App Service en de juiste artifact naam.
   * Zorg dat de workflow alleen op de door jou gekozen events wordt uitgevoerd
3. Voer de workflow uit en bekijk de logs. Probeer te begrijpen wat er gebeurt in elke stap.

## Afronding

- Verwijder eventuele lokale kopieën van gevoelige Azure secrets.
- Zet Azure resources uit als je klaar bent om kosten te beperken.