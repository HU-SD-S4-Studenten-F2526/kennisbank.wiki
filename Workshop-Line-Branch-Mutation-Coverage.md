# Workshop – Coverage & Testkwaliteit met Lingo

#### Wat is het doel van deze workshop?

Aan het einde van deze workshop kunnen jullie:

- Line en branch coverage interpreteren

- Ontdekken waar paden niet getest zijn

- JaCoCo configureren in Maven

- Coverage-rapporten genereren

- Een minimum branch coverage afdwingen

- Mutation testing uitvoeren met PITest

- Coverage opnemen in een GitHub Actions pipeline

En belangrijker:

> Jullie begrijpen wanneer tests alleen “groen” zijn,  
> en wanneer ze daadwerkelijk voldoende dekking geven.

## Wat verwachten we uiteindelijk van jullie project?

Voor jullie eigen project verwachten we:

- 🎯 Minimaal **80% branch coverage**

- Coverage automatisch gecontroleerd in de pipeline

- Coverage-rapporten beschikbaar als artifact

- Mutation testing geconfigureerd

- Een expliciete teststrategie in jullie documentatie

Waarschijnlijk zijn jullie daar nog niet. Het toepassen van de coverage tools uit deze workshop helpt je een scherp beeld te krijgen van de plekken waar testen missen. Aan het einde van Quality Management werken we aan een plan om de coverage van je project omhoog te krijgen. Het is belangrijk dat jullie dit doel ook meenemen in de volgende sprintplanning(en).

## 1. Wat is code coverage?

Code coverage geeft aan hoeveel code geraakt wordt tijdens het uitvoeren van je tests.

Dit is een vorm van **dynamic analysis**:  
De analyse vindt plaats terwijl de tests daadwerkelijk draaien.

Coverage zegt:

> Welke regels en vertakkingen zijn uitgevoerd tijdens het testen?

Coverage zegt **niet**:

> Of de functionaliteit correct is geïmplementeerd.

Dat verschil is belangrijk.

Het tegenovergestelde van dynamic analysis is **static analysis**.  
Daarbij wordt code geanalyseerd zonder uitvoering (bijvoorbeeld via linters).

## 2. Statement & Branch Coverage in IntelliJ

Er bestaan verschillende soorten code coverage. De twee bekendste zijn:

- **Statement coverage**  
  → Is een regel code uitgevoerd?

- **Branch coverage**  
  → Zijn beide kanten van een beslissing uitgevoerd?

Branch coverage sluit direct aan op wat we eerder leerden over testpaden.

Wanneer je een `if`-statement hebt, moet je:

- de true-tak testen

- de false-tak testen

Wanneer je een enum hebt, moet je:

- alle enumwaarden testen

### Stap 1 – IntelliJ configureren

Ga naar:

`File → Settings → Build, Execution and Deployment → Coverage`

Zorg ervoor dat het vinkje "branch coverage" aan staat.

### Stap 2 – Draai alle tests met coverage

Rechtsklik op je testmap → Run with Coverage  
Of gebruik de coverage-knop bovenin IntelliJ.

Bekijk:

- Line coverage

- Branch coverage

### Stap 3 - Reflectie

Beantwoord voor jezelf de

volgende vragen:

·        Hoe staat het met de *line coverage* en *branch coverage*?

·        Zit er verschil tussen deze coverage? Hoe komt dat?

·        Hoe zou je deze coverage kunnen verhogen? Probeer dit eens uit!

## Coverage-rapport genereren met Maven & JaCoCo & Pitest

> **Gebruik je Lingo CI/CD project voor deze workshop.**
> 
> **De workshop gaat er vanuit dat je een werkende pipeline hebt voor Lingo. Heb je geen pipeline, vraag dan je docent voor de .yml file of gebruik de file van een van je teamgenoten.**

> **Je kun AI vragen om hulp bij errors maar let op: de agents komen structureel met verouderde versies van plugins. Raadpleeg dus altijd ook de originele documentatie.**

We kunnen met Maven rapportage-pagina’s genereren over ons project, bijvoorbeeld over de API-documentatie van onze klassen (bijvoorbeeld als we een library maken), maar ook over de code coverage informatie. Dit kunnen we in een pipeline
opnemen.

### Stap 1 – Voeg JaCoCo toe aan pom.xml

- Maak eerst een branch aan. Bijvoorbeeld: `workshop-coverage`

- Check of je GitHub actions file triggered op elke push van een feature branch:

```yml
on:
  push:
```

*De push is leeg in dit geval*

Je kunt JaCoCO toevoegen aan de pom van je backend project.

Onder `<plugins>` in `<build>` voeg je toe:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.14</version>

    <executions>
        <execution>
            <id>pre-unit-test</id>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>

        <execution>
            <id>post-unit-test</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
            <configuration>
                <excludes>
                    <exclude>**/LingoApplication.*</exclude>
                </excludes>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Stap 2 – Run verify

Linux/macOS (GitHub Actions):**

`mvn -B verify -Dspring.profiles.active=ci`

**Windows (let op de quotes):**

`mvn -B verify "-Dspring.profiles.active=ci"`

Dit zorgt ervoor dat JaCoCo vóór het draaien van de tests de gecompileerde bytecode voorziet van markeringen die in elke klasse, methode en branch aangeven dat ze aangeroepen worden tijdens de unit test. Daarna genereert JaCoCo op basis van de gedraaide tests en verzamelde gegevens een bestand onder target/jacoco.exec. Dat wordt vervolgens na de unit tests gebruikt om HTML te genereren onder target/site/index.html. Dit kan je openen in je browser om een visuele representatie van de coverage in te zien. Ook worden er een jacoco.csv en een jacoco.xml gegenereerd om de coverage-informatie te kunnen inladen in andere tools.  

**Merk op dat we de LingoApplication uitsluiten van coverage.** 

Als je deze plugin toepast op je project en je configureert hem niet goed, dan krijg je vervuilde coveragedata.

### Stap 3 - Open de resultaten

Open:

`target/site/jacoco/index.html`

Ook hier zie je weer class, method, statement en branch coverage. En daarnaast een “Ctxy” waarde. Deze waarde ziet op McGabe’s cyclomatische complexiteit: hoe complex is de code, gelet op het aantal methodes en vertakkingen?  Dit is hoeveel executiepaden je code heeft, dus hoeveel branches je kan bedekken. Interessant genoeg beschouwd JaCoCo code zonder vertakkingen niet als 1 branch, maar als n/a. In de specialisatie *Advanced Coding* gaan we verder in op de cyclomatische complexiteit.

### Stap 5 - Minimum coverage afdwingen

Hoewel code coverage zoals gezegd een feilbaar gegeven is, is soms toch wenselijk om een minimum hoeveelheid coverage af te dwingen – naast een code review bijvoorbeeld. Dit zouden we in onze build pipeline kunnen afdwingen. Voorstellen voor wijzigingen (pull requests) of commits die de coverage te ver omlaag brengen worden dan automatisch geweigerd als niet aan de coverage vereiste is voldaan.
JaCoCo is in de pom.xml te configureren om de build te falen. Voeg aan de bovenstaande plugin-configuratie om uit te voeren het volgende toe in <executions>

```xml
<execution>
    <id>jacoco-check</id>
    <goals>
        <goal>check</goal>
    </goals>
    <configuration>
        <rules>
            <rule>
                <element>BUNDLE</element>
                <limits>
                    <limit>
                        <counter>BRANCH</counter>
                        <value>COVEREDRATIO</value>
                        <minimum>0.90</minimum>
                    </limit>
                </limits>
            </rule>
        </rules>
    </configuration>
</execution>
```

Dit zorgt ervoor dat het hele project minstens een statement coverage van 90% moet hebben en minstens 80% van alle branches worden gecoverd. Ook mogen er geen classes zijn zonder tests. 
Probeer het wederom uit door verify phase (mvn verify) te draaien. JaCoCo voert 3 taken (executions) bij het draaien van de tests:

1. Code aanpassen zodat tijdens testen coverage-informatie verzameld kan worden
2. Rapportage maken op basis van de verzamelde coverage
3. Check uitvoeren op basis van de rapportage

Linux/macOS (GitHub Actions):**

`mvn -B verify -Dspring.profiles.active=ci`

**Windows (let op de quotes):**

`mvn -B verify "-Dspring.profiles.active=ci"`

De build zal nu moeten falen want er is niet genoeg coverage. Zet vervolgens de coverage threshold wat lager zodat je wel een acceptabel minimum afdekt, maar niet dat je eerst nog meer testen zou moeten introduceren

## 

## 3. Mutation-test-coverage met PiTest

Hoewel branch coverage een duidelijker overzicht geeft dan statement coverage, is code coverage op zichzelf niet een betrouwbaar gegeven om te zien of code goed getest is. Er is altijd een beoordeling door een mens vereist. Of code wordt bedekt, is namelijk heel wat anders dan of het werkt volgens specificatie. Daarvoor zijn goede assertions vereist. En daar zegt code coverage niks over. 

Dat is waar mutation tests van pas komen. Mutation tests wijzigen je implementatiecode (in de JVM) zodat er mutanten ontstaan. Dit zijn klassen met kleine wijzigingen ten aanzien van hun werking, welke een foutieve implementatie vertegenwoordigen. In een mutation test kan je bijvoorbeeld denken aan het veranderen van een + naar een – of een “groter dan”, naar een “kleiner of gelijk aan”. Ook het veranderen van een reguliere return type naar null is een typische mutatie. In dat soort gevallen zou er steeds een bepaalde test moeten falen die eerst succesvol was! Als dat zo is, spreken we van een gekillde mutant. Mutation tests kan je dus alleen draaien als je begint vanuit een scenario met slagende tests! 

- Lees de korte uitleg van Pitest zelf: [Basic concepts](https://pitest.org/quickstart/basic_concepts/)

- Bekijk de quickstart: [Quickstart for maven users](https://pitest.org/quickstart/maven/)

!**De quikstart werkt niet out of the box. Dit heeft de volgende redenen:**

1. We werken met JUnit 5. Deze is niet out of the box supported.

2. We moeten Pitest configureren in de parent- en de childpom.

3. We moeten zorgen dat Pitest onze ci configuratie gebruikt.

**Stappen:**

1. **Zoek uit hoe je pitest kan configureren voor JUnit 5 & Configureer in de parent en childpom:**

Als we de FAQ lezen ([FAQ](https://pitest.org/faq/)) dan staat daar:

*JUnit 4.6 or above is supported (note JUnit 3 tests can be run using JUnit 4 so JUnit 3 tests are supported). JUnit 5 is not supported out of the box, but a plugin can be found [here](https://github.com/pitest/pitest-junit5-plugin)*

:arrow_right: Copy/paste de dependency daar naar de *child-pom*. Haal de `<version>` tag hier weg.

:arrow_right: Voeg alleen de pitest dependency (dus zonder de junit5 plugin) toe aan de *parent-pom* onde `pluginsManagement` -> `plugin`. Zorg dat hier de correcte versie terecht komt.

2. **Voeg jvm configuratie toe zodat pitest het correcte profile gebruikt:**

:arrow_right: Configureer de pitest dependency in de *child-pom* zodat deze onze ci-confirguratie oppakt:

```xml
<configuration>
    <jvmArgs>
         <jvmArg>-Dspring.profiles.active=ci</jvmArg>
     </jvmArgs>
</configuration>
```

:arrow_right: Draai pitest: `mvn pitest:mutationCoverage`

**Resultaten:**

- Open de door pi-test gegenereerde html in je browser.

- klik op `n.hu.s4.project.lingo.domain` en dan op `Feedback.java`

**Vragen:**

1. Welke mutaties heeft pitest toegepast? Heeft hij de unittests of de productie code aangepast?

2. Hoeveel mutaties zijn er gekilled? 

3. Wat betekent het als er een mutatie is gekilled?

4. Hoeveel zijn er NO_COVERAGE?
- Ga naar de file `nl/hu/s4/project/lingo/domain/FeedbackTest.java`

- Comment de test assertions op deze manier `// assertTrue(result);`

- Draai de mutation tests nog een keer.
5. Wat is er veranderd?

6. Wat is het verschil tussen "No coverage" en "Survived"

Het valt op dat mutation tests tamelijk langzaam zijn! Dat komt omdat de implementatiecode wordt aangepast op verschillende manieren (mutators). Daarom zou je niet elke keer mutation tests draaien. Om de tests sneller te maken, kan je ervoor kiezen om een history bij te houden tussen elke run. Daarvoor kan telkens het volgende commando gebruiken: 

`mvnw -DwithHistory org.pitest:pitest-maven:mutationCoverage`.

In je build zou je dit misschien kunnen cachen. 

Ook hier kunnen we de build laten falen als bepaalde doelen niet worden gehaald. 

Voeg bijvoorbeeld het volgende toe:

```xml
<configuration>
    <mutationThreshold>85</mutationThreshold>
    <timestampedReports>false</timestampedReports>
</configuration>
```

### 4. Coverage tools draaien in GitHub Action

Tot nu toe heb je:

- JaCoCo lokaal laten draaien

- Een minimum branch coverage afgedwongen

- Mutation testing met PIT lokaal uitgevoerd

Nu gaan we dit integreren in GitHub Actions voor het Lingo-project.

We maken hier bewust twee aparte runs:

1. Een snelle build + unit test run

2. Een aparte mutation testing run

Waarom?

Omdat mutation testing aanzienlijk trager is dan unit testing.

In jullie eigen project mogen jullie straks zelf bepalen hoe jullie dit willen organiseren.

#### 4.1 Snelle build-run (unit tests + JaCoCo)

**Stap 1:**

De eerste workflow is jullie “normale” CI-run.

Deze moet:

- `mvn verify` draaien

- de build laten falen bij onvoldoende branch coverage

**Vraag 1:**

Moet je hiervoor iets veranderen aan de workflow  `.yml` die je al gemaakt had?

Waarom niet?

**Vraag 2:**

Wat gebeurt er als je branch coverage onder de ingestelde minimum waarde komt?

**Vraag 3:**

Op welk moment in de pipeline wordt de build rood?

**Stap 2: raporten opnemen in GitHub actions:**

In onze continuous integration pipeline (‘CI’) draaien we steeds tests om te bepalen in hoeverre de functionaliteit overeenkomt met de specificatie. Daarnaast kunnen we een minimumpercentage aan line, branch en mutation coverage afdwingen. 
Om echter een goed beeld te geven van hoeveel code (en welke code) gedekt wordt door tests, is het zinvol om deze coverage-informatie op te nemen als rapportage tijdens elke CI-run. 

Er is een standaard GitHub Action om bepaalde artifacts (resultaten van een CI-run) te bewaren. Deze heet: actions/upload-artifact. Deze artefacten worden standaard voor 90 dagen bewaard.

:arrow_right: Bekijk de documentatie: [GitHub - actions/upload-artifact](https://github.com/actions/upload-artifact)

:arrow_right: Gebruik de documentatie om een "Upload JaCoCo report" stap toe te voegen

:arrow_right: commit en push je wijzigingen.

**Vraag 4:**

Waar kun je het JaCoCo HTML-rapport terugvinden in GitHub?

**Vraag 5:**

Waarom is het waardevol dat deze run snel blijft?

#### 4.2 Mutation testing toevoegen aan GitHub Action voor Lingo

Nu maken we een tweede workflow.

Maak:

`.github/workflows/pitest.yml`

##### Eisen aan de trigger

Je workflow moet:

- draaien bij **pull requests naar `main`**

- óók handmatig te starten zijn via GitHub (hint: “run workflow”)

> Let op: dit is bewust anders dan build.yml, want mutation testing is zwaar.

##### Stap 2 — Configureer de job

In de job moet je minimaal het volgende doen:

1. **Checkout** van de repository

2. **JDK 21** installeren (Temurin) + Maven caching aanzetten

3. Het PITest-commando uitvoeren vanuit de juiste map:
   
   - jullie backend staat in de map `backend/`

4. Zorgen dat Spring het **ci-profile** gebruikt tijdens de run

##### Welke Maven stap moet je draaien?

Gebruik het Maven-commando uit de PITest quickstart (Maven variant):

- draai `test-compile` met het ci profile: `"-Dspring.profiles.active=ci"`

- en roep daarna `pitest:mutationCoverage` aan

> Gebruik NIET alleen `mvn verify`, want dan draait PIT niet automatisch.

:arrow_right: Maak een Pull Request aan.

Bij je PR zie je nu dat je pipelines draaien of het resultaat van hun run:

![Workshop-Line-Branch-Mutation-Coverage-resultaat-run.png](C:\Users\annet.boog\semester4\kennisbank.wiki\Workshop-Line-Branch-Mutation-Coverage-resultaat-run.png)

##### Stap 3 — Upload het PIT report als artifact

Na de PIT-run moeten jullie het rapport uploaden als artifact.

Eisen:

- artifact naam is duidelijk (bijv. `pit-reports`)

- upload het hele PIT output folder uit `backend/target/…`

Controle:

- ga naar GitHub Actions → open de run → download het artifact → open de `index.html` van het rapport

#### 4.3 (Optioneel) PIT sneller maken met history

PIT ondersteunt incremental analysis.

Lokaal kan je draaien:

`mvn pitest:mutationCoverage`

Maar in CI is de runner “clean”.  
Dus zonder caching heeft `withHistory` weinig effect.

Wil je history gebruiken, dan moet je het history-bestand cachen.

Voeg vóór “Run PIT” toe:

```yml
  - name: Cache PIT history  
    uses: actions/cache@v4  
    with:  
      path: .pitest/pitHistory.txt  
      key: pitest-history-${{ github.repository }}-${{ github.ref_name }}  
      restore-keys: |  
        pitest-history-${{ github.repository }}-
```

En pas de run aan:

```yml
  - name: Run PIT (with history)  
    working-directory: backend  
    run: >  
      mvn -B test-compile pitest:mutationCoverage  
      -Dspring.profiles.active=ci  
      -DhistoryInputFile=../.pitest/pitHistory.txt  
      -DhistoryOutputFile=../.pitest/pitHistory.txt
```

Dit is een bonusstap.

## Pas deze kennis met je team toe op je project

[Line Branch en Mutation Coverage in je project ](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/Line-Branch-en-Mutation-Coverage-in-je-project)

En werk daarmee aan dit portfolio item: 

[S4-Portfolio CI/CD  Coveragetool met ingestelde thresholds](https://github.com/HU-SD-S4-Studenten-F2526/kennisbank/wiki/S4-Portfolio-CI-CD#portfolio-item--coveragetool-met-ingestelde-thresholds)
