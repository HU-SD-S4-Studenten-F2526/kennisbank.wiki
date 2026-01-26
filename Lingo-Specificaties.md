

# Lingo!

We willen zoveel mogelijk stof van **Semester 4** toepassen en tegelijkertijd aansluiten bij wat je in **Semester 3** hebt geleerd. Daarom is gekozen voor een herkenbaar domein met bekende technologieën, een startproject en een vooropgezet plan.

In de introductieweek van Semester 4 checken we waar je staat ten opzichte van de in Semester 3 geleerde principes. Op basis daarvan bouwen we verder.

De **Lingo-codebase** gebruiken we gedurende **het hele semester** als voorbeeld- en oefenproject, zodat de focus kan blijven liggen op de leerdoelen en kwaliteitsprincipes van Semester 4.

---

## Gegeven

Er wordt een startproject gegeven. In het startproject zit al een *words component* opgenomen die gebruik maakt van een woordendatabase (bron: **OpenTaal**). Deze woorden worden automatisch geïmporteerd bij het opzetten van de database.

---

#### Opdrachtbeschrijving

Lingo is een woordspel, gebaseerd op galgje, mastermind en bingo, waarin een 5-, 6- of 7-letterwoord geraden moet worden in **5 beurten**.

We hebben de opdracht gekregen om een tool te maken om mensen voor te bereiden op hun deelname aan Lingo. Daarom willen we de speler de mogelijkheid geven om te oefenen met het raden van 5-, 6- of 7-letterwoorden.

Kenmerken van de trainer:

- Eén-spelervariant
- Het spel gaat door totdat een woord **niet** geraden wordt
- Geen tijdslimiet
- Meerdere spellen tegelijk mogelijk
- Score per spel

Het project wordt in het **Engels** geprogrammeerd.  
Omdat de front-end zowel web als mobile kan zijn, is gekozen voor een **HTTP-JSON API**.

Architecturale eisen:

- REST-stijl
- Juiste HTTP verbs
- Resource-oriented URLs
- Lagen architectuur zoals geleerd bij S3

---

## Het verloop van het spel

- Een speler kan op elk moment een spel starten
- Een speler kan meerdere spellen tegelijkertijd hebben
- De score per spel begint op **0**
- De speler ziet de eerste letter van het woord als hint
- Na elke raadpoging krijgt de speler feedback
- Na een goed geraden woord:
  - start de speler een nieuwe ronde **of**
  - gaat het spel automatisch door

### Volgorde van woordlengtes

- 5-letterwoord
- 6-letterwoord
- 7-letterwoord
- Daarna opnieuw een 5-letterwoord

Het spel eindigt wanneer een woord **niet** wordt geraden.

---

## Score

Wanneer een speler het woord raadt, worden punten toegekend volgens de formule: 

5 * (5 – aantal gedane pogingen binnen de ronde) + 5



Daarna start een nieuwe ronde.

---

## Opvragen van de speltoestand

Omdat er geen tijdslimiet is, moet een spel later voortgezet kunnen worden.  
De API moet daarom de volgende informatie kunnen teruggeven:

- Huidige score
- Verloop van de huidige ronde

---

## Het verloop van een ronde

- Voor de eerste raadbeurt wordt de **eerste letter** van het woord getoond. Dit noemen we de *hint*.
- Iederen keer als letter op de juiste plek staat, breid de hint zich uit (zie voorbeeld hieronder).
- De speler mag maximaal **5 pogingen** doen

### Geldigheid van een raadbeurt

Een raadbeurt is alleen geldig als:

- Het woord bestaat en correct gespeld is
- Het woord exact het juiste aantal letters bevat

Ongeldige raadbeurten:

- Geven feedback `INVALID`
- Tellen **wel** als een raadbeurt
- Feedback mag per letter of via exceptions worden afgehandeld

---

## Feedback per letter

Na een geldige poging krijgt de speler per letter feedback:

- `CORRECT` – juiste letter op juiste plek
- `PRESENT` – letter komt voor, maar op andere plek
- `ABSENT` – letter komt niet voor

> Let op: een letter mag **niet onterecht** als `PRESENT` worden aangegeven als deze al eerder als `PRESENT` of `CORRECT` is gemarkeerd.

---

## Voorbeeld van één spelronde

Te raden woord: **GROEP**

| Beurt | Poging  | Hint  | Feedback                                  |
| -----:| ------- | ----- | ----------------------------------------- |
| 1     | GEGROET | G.... | INVALID ×5                                |
| 2     | GERST   | G.... | CORRECT, PRESENT, PRESENT, ABSENT, ABSENT |
| 3     | GENEN   | G.... | CORRECT, ABSENT, ABSENT, CORRECT, ABSENT  |
| 4     | GEDOE   | G..E. | CORRECT, PRESENT, ABSENT, PRESENT, ABSENT |
| 5     | GROEP   | G..E. | CORRECT ×5                                |

Zie **Bijlage 1** voor een visuele weergave in Lingo-stijl.

---

## Architectuur trainer

De opdracht ziet vooral op het **(geautomatiseerd) analyzeren, bewaken en verbeteren van externe kwaliteitsaspecten, in het bijzonderde de functionaliteit.** We willen eenheden in isolatie kunnen testen en testen op verschillende niveaus. Hiervoor is een goede structuur van belang. 
Daarom is gekozen voor een vergelijkbare structuur als in eerdere projecten, waarin middels laging  duidelijk onderscheid wordt gemaakt op basis van abstractieniveau en verantwoordelijkheid en middels dependency injection een flexibele compositie van services wordt geboden.

Belangrijke uitgangspunten:

- Testen in isolatie
- Testen op verschillende niveaus
- Duidelijke laging
- Dependency Injection

[Hier kun je vinden hoe dependency injection werkt  in Spring Boot.]([Spring Beans and Dependency Injection :: Spring Boot](https://docs.spring.io/spring-boot/reference/using/spring-beans-and-dependency-injection.html#using.spring-beans-and-dependency-injection))

### Lagen

| Package      | Verantwoordelijkheid                |
| ------------ | ----------------------------------- |
| Presentation | Controllers, infrastructuur, HTTP   |
| Application  | Use cases, application services     |
| Domain       | Kernlogica, domeinobjecten          |
| Data         | Repositories, persistence, gateways |

`Game` is het centrale domeinobject dat verantwoordelijk is voor het spelverloop.

Voor dit project:

- Spring wordt volledig gebruikt
- `Game` mag direct een Hibernate entity zijn
- Spring repositories mogen direct worden gebruikt



![Lingo-Specificaties-lagen.png](Lingo-Specificaties-lagen.png)



### Interactie tussen lagen

De flow binnen bovenstaande architectuur lijkt sterk op eerdere projecten. Dit kan schematisch worden weergeven in onderstaand sequence diagram. In dit geval betreft het het aanmaken van een nieuw spel. Voor het opstarten van een nieuwe ronde, het opvragen van het huidige spel en doen van een raadbeurt werkt de flow natuurlijk wat anders. <br>
Merk op dat het gedrag plaatsvindt in Game. Daarvoor gebruikt Game natuurlijk een aantal objecten om de verantwoordelijkheden te verdelen. Deze zijn niet afgebeeld. Uit het diagram wordt duidelijk: in het domain zit het kerngedrag, terwijl de application layer de facade bevat waarvandaan use cases kunnen worden uitgevoerd. De application layer bevat samen met het domain de (stabiele) business logic. In de presentation- en datalagen zijn de varieerbare implementatiedetails van de infrastructuur opgenomen. <br>
In de trainer-component **kunnen we volstaan met 1 service** (bijvoorbeeld TrainerService) en **1 repository **(bijvoorbeeld GameRepository). Hibernate (ORM) kan ons hoofddomeinobject tegelijkertijd als entiteit opslaan met onze overige domeinobjecten. Hiervoor moeten we deze entiteiten wel correct annoteren.

![Lingo-Specificaties-sequence.png](Lingo-Specificaties-sequence.png)



---

## Gebruikte technologieën

### Basis

- Java (JDK 21+)
- PostgreSQL (16+)
- Maven
- Git & GitHub
- Docker
- GitHub Actions

### Java & testing

- Spring Boot
- Spring Web
- Spring Validation
- Spring Data JPA
- H2 (tests)
- JUnit 5
- Mockito
- PITest

---

## Bijlage 1: spelverloop Lingo-ronde

Te raden woord: **GROEP**



Nieuwe ronde  

![Lingo-Specificaties-ronde-0.png](C:\Users\annet.boog\WebstormProjects\semester4\kennisbank.wiki\Lingo-Specificaties-ronde-0.png)



Poging 1: `GEGROET`  

![Lingo-Specificaties-ronde-1.png](C:\Users\annet.boog\WebstormProjects\semester4\kennisbank.wiki\Lingo-Specificaties-ronde-1.png)



Poging 2: `GERST`

![Lingo-Specificaties-ronde-2.png](C:\Users\annet.boog\WebstormProjects\semester4\kennisbank.wiki\Lingo-Specificaties-ronde-2.png)

 

Poging 3: `GENEN`  

<img src="file:///C:/Users/annet.boog/WebstormProjects/semester4/kennisbank.wiki/Lingo-Specificaties-ronde-3.png" title="" alt="Lingo-Specificaties-ronde-3.png" width="224">



Poging 4: `GEDOE`  

<img src="file:///C:/Users/annet.boog/WebstormProjects/semester4/kennisbank.wiki/Lingo-Specificaties-ronde-4.png" title="" alt="Lingo-Specificaties-ronde-4.png" width="226">



Poging 5: `GROEP` 

![Lingo-Specificaties-ronde-5.png](C:\Users\annet.boog\WebstormProjects\semester4\kennisbank.wiki\Lingo-Specificaties-ronde-5.png)

 

Daarna start een nieuwe ronde met een **6-letterwoord**.