# Instructie: BigO complexity hands-on opdrachten

## Wat ga je vandaag doen?

Je gaat oefenen met het analyseren van de tijd- en ruimtecomplexiteit van algoritmes. Je werkt in drie stappen:

1. **Introductie:** korte vragen met multiple choice over Big-O
2. **Toepassen:** LeetCode-oefeningen op verschillende niveaus
3. **Moeilijk:** een grotere puzzel in Advent of Code-stijl waarbij je niet alleen een werkende oplossing nodig hebt,
   maar ook slim moet omgaan met performance en geheugen

Deze vaardigheid is essentieel voor het schrijven van efficiënte code en het begrijpen van de prestaties van je
algoritmes.

## Nog meer Theorie

https://leetcode.com/discuss/post/5750835/understanding-time-complexity-a-guide-fo-aqci/

## Deel 1 — Introductie Big-O

Beantwoord eerst de onderstaande multiplechoicevragen. Bespreek daarna je antwoorden kort met een medestudent.
De antwoorden vind je helemaal onderaan dit document.

### Vraag 1

Wat betekent Big-O-notatie het beste?

A. Hoeveel regels code een algoritme heeft  
B. Hoe de uitvoeringstijd of het geheugengebruik groeit als de input groter wordt  
C. Hoe snel een computerprocessor is  
D. Of code objectgeoriënteerd geschreven is

### Vraag 2

Welke tijdscomplexiteit hoort meestal bij een algoritme dat één keer door een lijst loopt?

A. `O(1)`  
B. `O(log n)`  
C. `O(n)`  
D. `O(n²)`

### Vraag 3

Je hebt twee geneste lussen die allebei over dezelfde lijst van grootte `n` lopen. Wat is meestal de tijdscomplexiteit?

A. `O(n)`  
B. `O(log n)`  
C. `O(n log n)`  
D. `O(n²)`

### Vraag 4

Welke complexiteit is meestal beter schaalbaar bij grote invoer?

A. `O(n²)`  
B. `O(n log n)`  
C. `O(2^n)`  
D. `O(n!)`

### Vraag 5

Wat is meestal de tijdscomplexiteit van zoeken in een **gesorteerde** lijst met binary search?

A. `O(1)`  
B. `O(log n)`  
C. `O(n)`  
D. `O(n²)`

### Vraag 6

Wat betekent ruimtecomplexiteit?

A. Hoeveel extra geheugen een algoritme gebruikt  
B. Hoeveel schermruimte je programma nodig heeft  
C. Hoe groot de broncode is  
D. Hoeveel functies een programma bevat

### Vraag 7

Welke oplossing heeft meestal **meer kans op OOM-errors** bij grote input?

A. Een algoritme dat alleen een paar tellers gebruikt  
B. Een algoritme dat alle tussenresultaten in een grote lijst bewaart  
C. Een algoritme met een enkele loop  
D. Een algoritme dat direct output streamt zonder alles op te slaan

### Vraag 8

Stel: een oplossing werkt prima voor 100 items, maar wordt extreem traag voor 1.000.000 items. Wat zegt dit
waarschijnlijk?

A. De code compileert verkeerd  
B. De gebruikte datastructuur of complexiteit schaalt slecht  
C. De variabelen hebben verkeerde namen  
D. Big-O is alleen relevant voor databases

### Vraag 9

Welke uitspraak is het meest juist?

A. Een algoritme met `O(n²)` is altijd fout  
B. Een algoritme met `O(n)` is altijd de beste keuze  
C. Big-O helpt je redeneren over schaalbaarheid, maar context en constant factors tellen ook mee  
D. Big-O zegt precies hoe lang code in milliseconden draait

### Vraag 10

Wat is vaak een betere aanpak dan een dubbele loop over alle elementen als je snel wilt opzoeken of iets al eerder
gezien is?

A. Recursie zonder stopconditie  
B. Een `Set` of `Map` gebruiken  
C. Alles sorteren met bubble sort  
D. Nog een extra geneste loop toevoegen

## Deel 2 — Toepassen op LeetCode

### Toelichting LeetCode

1. Ga naar [LeetCode](https://leetcode.com/)
2. Maak een account aan als je dat nog niet hebt (je kunt ook inloggen met Google of GitHub)
3. Zoek de opdrachten op en probeer ze op te lossen in de taal (Java of Javascript zijn passend) van jouw keuze
4. Je hoeft de opdrachten niet per se helemaal op te lossen, maar probeer in ieder geval een begin te maken en de
   complexiteit van je oplossing te analyseren (dit zie je terug na een submission)
5. Schrijf **bij iedere opdracht** op:
    - wat je eerste idee was;
    - wat de tijdscomplexiteit is;
    - of je oplossing schaalbaar genoeg is voor grote input.

### Easy

#### 1. Two Sum

Denk na over:

- brute force met dubbele loop;
- oplossing met een `Map` / hash table;
- verschil tussen `O(n²)` en `O(n)`.

#### 2. Valid Parentheses

Denk na over:

- waarom een stack hier logisch is;
- wat de tijdscomplexiteit is;
- hoeveel extra geheugen nodig is in het slechtste geval.

### Medium

#### 3. Longest Substring Without Repeating Characters

Denk na over:

- sliding window;
- wanneer je een karakter uit je window moet verwijderen;
- waarom dit beter is dan alle substrings brute forcen.

#### 4. 3Sum

Denk na over:

- waarom brute force hier `O(n³)` is;
- hoe sorteren + two pointers helpt;
- wat het effect is van duplicates overslaan.

#### 5. Merge Intervals

Denk na over:

- waarom sorteren hier bijna altijd de sleutel is;
- waar de `O(n log n)` vandaan komt;
- of je dit zonder sorteren efficiënt kunt oplossen.

### Hard

#### 6. Largest Rectangle in Histogram

Denk na over:

- waarom brute force te langzaam wordt;
- hoe een monotonic stack werkt;
- wat de winst in complexiteit is.

#### 7. Merge k Sorted Lists

Denk na over:

- herhaald lineair zoeken versus een priority queue / heap;
- hoe `k` en het totale aantal elementen samen de performance bepalen.

## Extra uitdaging: Advent of Code

Elk jaar in december organiseert Eric Wastl de Advent of Code, een serie van een aantal programmeerpuzzels die elke dag
een
beetje moeilijker worden. Deze puzzels helpen je skills te versterken. Bijv. door uit een verhaal een algoritme op te
maken en je Big-O-vaardigheden te oefenen in een realistische context. Dit zijn zulke mooie puzzels dat het risico op
OOM-errors en timeouts bij grote input reëel is. Je zult dus slim moeten nadenken over je aanpak.

### Toelichting Advent of Code

1. Ga naar [Advent of Code](https://adventofcode.com/)
2. Log in of maak een account aan (je kunt ook inloggen met Google of GitHub)
3. Open de opdracht van vorig jaar: [Advent of Code 2025 - Day 10](https://adventofcode.com/2025/day/10)
4. Lees de opdracht en probeer een werkende oplossing te maken voor het voorbeeld dat gegeven is
5. Analyseer de tijds- en ruimtecomplexiteit van je oplossing
6. Probeer vervolgens een oplossing te maken die ook werkt voor de echte input (die veel groter is dan het voorbeeld)

<blockquote>
Let op: dit zijn de antwoorden voor de multiple choice vragen in Deel 1. Probeer eerst zelf tot een antwoord te
komen voordat je deze bekijkt!    

## Antwoorden Deel 1 — Introductie Big-O

1. B
2. C
3. D
4. B
5. B
6. A
7. B
8. B
9. C
10. B

</blockquote>