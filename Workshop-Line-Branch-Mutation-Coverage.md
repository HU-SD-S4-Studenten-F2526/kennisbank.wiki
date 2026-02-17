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

·        Hoe staat het met je *line coverage* en *branch coverage*?

·        Zit er verschil tussen deze coverage? Hoe komt dat?

·        Hoe zou je deze coverage kunnen verhogen? Probeer dit eens uit!

## Coverage-rapport genereren met Maven & JaCoCo

We kunnen met Maven rapportage-pagina’s genereren over ons project, bijvoorbeeld over de API-documentatie van onze klassen (bijvoorbeeld als we een library maken), maar ook over de code coverage informatie. Dit kunnen we in een pipeline kunnen
opnemen.

### Stap 1 – Voeg JaCoCo toe aan pom.xml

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

Hoewel code coverage zoals gezegd een feilbaar gegeven is, is soms toch wenselijk om een minimum hoeveelheid coverage af te dwingen – naast een code review bijvoorbeeld. Dit zouden we in onze build pipeline kunnen afdwingen. Voorstellen voor wijzigingen (pull requests) of commits die de coverage te ver omlaag brengen worden dan automatisch geweigerd als niet aan het coverage vereiste is voldaan.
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
                        <minimum>0.80</minimum>
                    </limit>
                </limits>
            </rule>
        </rules>
    </configuration>
</execution>
```

Dit zorgt ervoor dat het hele project minstens een statement coverage van 85% moet hebben en minstens 8%5 van alle branches worden gecoverd. Ook mogen er geen classes zijn zonder tests. 
Probeer het wederom uit door verify phase (mvn verify) te draaien. JaCoCo voert 3 taken (executions) bij het draaien van de tests:

1. Code aanpassen zodat tijdens testen coverage-informatie verzameld kan worden
2. Rapportage maken op basis van de verzamelde coverage
3. Check uitvoeren op basis van de rapportage

Linux/macOS (GitHub Actions):**

`mvn -B verify -Dspring.profiles.active=ci`

**Windows (let op de quotes):**

`mvn -B verify "-Dspring.profiles.active=ci"`
