# Wanneer test je genoeg?

We kunnen nooit alles testen. Voor bijna elke functie zijn er oneindig veel mogelijke invoerwaarden. Toch verwachten we dat software betrouwbaar werkt. Hoe lossen we dat op?

In de wereld van softwaretesten zijn testpaden, equivalentieklassen en grenswaarden technieken die precies daarvoor zijn ontwikkeld: maximale foutdetectie met een minimaal aantal tests. **We zullen deze technieken hieronder uitleggen en verwachten dat je ze gebruikt bij het testen van je project.**

> Onder de uitleg vind je oefeningen. Maak deze als voorbereiding voor de les.

## Testpaden

Een testpad is een unieke route door de logica van je programma. Elke `if`, elke `else`, elke `switch` of uitzondering creëert een splitsing. Vanaf dat moment bestaan er meerdere mogelijke paden door de code. 

Neem een eenvoudige validatie:

```java
if (age < 18) {
    return INVALID;
}
if (age > 65) {
    return INVALID;
}
return VALID;
```

In deze korte methode zitten drie unieke paden. Als de leeftijd kleiner is dan 18, wordt het eerste pad genomen. Als de leeftijd groter is dan 65, het tweede pad. En als geen van beide condities waar is, volgt het derde pad.

Wanneer je voldoende wilt testen, moet elk van deze routes minimaal één keer worden doorlopen. Anders weet je niet of alle logische vertakkingen correct functioneren.

Er zijn drie soorten testpaden: 

Het eerste is het **happy path**: de route waarbij alles werkt zoals bedoeld. Dit is meestal de eerste test die je schrijft. Daarna volgen **alternatieve paden**, waarbij variaties in invoer tot nog steeds geldige uitkomsten leiden, maar via andere routes door de code. Ten slotte zijn er de **foutpaden**: routes die specifiek bedoeld zijn om uitzonderingen of foutcondities af te handelen.

Voor volledige testdekking moet elk van deze soorten paden expliciet getest worden. Vooral foutpaden zijn gevaarlijk om te negeren, omdat ze vaak pas in productie worden geraakt. Daarom gebruik je soms testdoubles om bewust een fout te forceren en zo het foutpad af te dwingen. 

## 

## Equivalentieklassen

Een equivalentieklasse is een groep invoerwaarden waarvan je verwacht dat de software ze op exact dezelfde manier behandelt.

De onderliggende aanname is:

> Als één waarde uit een groep correct wordt verwerkt, dan zullen alle andere waarden uit die groep waarschijnlijk ook correct worden verwerkt.

Laten we teruggaan naar het leeftijdsvoorbeeld (18 t/m 65).

Als we naar de logica kijken, zien we drie duidelijk verschillende gedragingen:

1. Leeftijd lager dan 18 → ongeldig

2. Leeftijd tussen 18 en 65 → geldig

3. Leeftijd hoger dan 65 → ongeldig

Dit zijn drie equivalentieklassen.

We hoeven nu niet elke waarde tussen 18 en 65 te testen. Als 25 correct wordt geaccepteerd, is de kans groot dat 30 en 42 ook correct worden geaccepteerd, want ze volgen hetzelfde pad door de code. Elke equivalentieklasse correspondeert vaak met een uniek pad door de code.

## Grenswaarden

Een grenswaarde is de invoer waarbij de software van het ene pad naar het andere overschakelt. In het leeftijdsvoorbeeld zijn dat 17 en 18, en 65 en 66. Dat zijn de punten waar het gedrag omslaat.

Waarom zijn juist deze waarden zo belangrijk? Omdat fouten meestal niet midden in een equivalentieklasse optreden, maar op de overgang tussen klassen. Een programmeur kan per ongeluk `<` gebruiken in plaats van `<=`, of `>` in plaats van `>=`. Dat veroorzaakt een klassieke “off-by-one” fout. Het gevolg is dat precies op de grens het verkeerde pad wordt gekozen.

Grenswaarden testen betekent dus controleren of de software exact bij de juiste invoer van route wisselt. Het is een verificatie van de beslispunten in de code.

Dit zijn de stappen die je volgt om grenswaarden te bepalen:

Stap 1: Identificeer de equivalentieklassen.  
Stap 2: Zoek de overgangspunten tussen die klassen.  
Stap 3: Test waarden net binnen én net buiten de grens.

Voorbeeld:  getallen tussen 1 en 10 zijn  toegestaan.

Je krijgt nu:

Equivalentieklassen:

- x < 1

- 1 ≤ x ≤ 10

- x > 10

Grenswaarden:

- 0 (net onder)

- 1 (eerste geldige)

- 10 (laatste geldige)

- 11 (net boven)

Dit levert vaak een testset op zoals:

| Waarde | Verwacht |
| ------ | -------- |
| 0      | ongeldig |
| 1      | geldig   |
| 10     | geldig   |
| 11     | ongeldig |

Merk op dat 5 hier niet nodig is om de grenzen te testen. 5 zit midden in de klasse. Die waarde is minder risicovol.

## 

## Samenvattend: wanneer test je genoeg?

Je test genoeg wanneer:

- Elk uniek pad door de code minimaal één test heeft.

- Elke overgang tussen paden expliciet is gecontroleerd via grenswaarden.

- Zowel succes- als alternatieve en foutpaden zijn afgedekt.

Je test dus niet alle mogelijke invoerwaarden. Je test alle unieke gedragingen van het systeem en dat is het verschil tussen veel testen en genoeg testen.

--- 

# Test jezelf:

## Oefeningen Testpaden, Equivalentieklassen & Grenswaarden (van makkelijk naar moeilijk).

### Oefening 1 – Leeftijdsvalidatie (instapniveau)

Gegeven de volgende methode:

```java
public String validateAge(int age) {
    if (age < 18) {
        return "Too young";
    }
    if (age > 65) {
        return "Too old";
    }
    return "Allowed";
}
```

#### Deel A – Testpaden

1. Hoeveel unieke testpaden zitten er in deze methode?

2. Beschrijf elk pad in woorden.

3. Welk pad is het happy path?

---

#### Deel B – Equivalentieklassen

4. Identificeer de equivalentieklassen.

5. Welke invoerwaarden horen bij elke klasse?

6. Welke klasse correspondeert met welk testpad?

---

#### Deel C – Grenswaarden

7. Wat zijn de grenswaarden?

8. Welke waarden test je “net binnen” en “net buiten” de geldige klasse?

9. Stel een minimale testset samen die alle paden én grenzen dekt.

---

### Oefening 2 – Kortingsregeling (middelmatig)

Gegeven:

```java
public double applyDiscount(double amount) {
    if (amount < 50) {
        return amount;
    }
    if (amount <= 100) {
        return amount * 0.95;
    }
    return amount * 0.90;
}
```

---

#### Deel A – Testpaden

1. Hoeveel unieke testpaden zijn er?

2. Welke bedragen activeren elk pad?

3. Wat is hier het happy path?

---

#### Deel B – Equivalentieklassen

4. Bepaal de equivalentieklassen.

5. Welke bedragen horen in elke klasse?

6. Welke klasse wordt het vaakst gebruikt in productie (denk realistisch)?

---

#### Deel C – Grenswaarden

7. Wat zijn de kritieke overgangspunten?

8. Welke “off-by-one” fout zou hier kunnen optreden?

9. Maak een tabel met:

| Bedrag | Verwacht gedrag | Pad |
| ------ | --------------- | --- |

---

### Oefening 3 – Combinaties (complexer)

Gegeven:

```java
public boolean canAccess(boolean isLoggedIn, boolean isAdmin) {
    if (!isLoggedIn) {
        return false;
    }
    if (isAdmin) {
        return true;
    }
    return false;
}
```

#### Deel A – Testpaden

1. Hoeveel unieke testpaden zijn er?

2. Teken een beslisboom.

3. Welke combinatie van inputs leidt tot het happy path?

---

#### Deel B – Equivalentieklassen

4. Welke combinaties van (isLoggedIn, isAdmin) vormen aparte klassen?

5. Kun je sommige combinaties samenvoegen tot één equivalentieklasse? Waarom wel/niet?

---

#### Deel C – Minimale testset

6. Wat is het minimale aantal tests dat alle paden afdekt?

7. Is hier sprake van grenswaarden? Waarom wel of niet?

---

### Oefening 4 – Gewicht & Verzendkosten (realistisch scenario)

```java
public int calculateShipping(int weight) {
    if (weight <= 0) {
        throw new IllegalArgumentException();
    }
    if (weight <= 5) {
        return 5;
    }
    if (weight <= 20) {
        return 10;
    }
    return 20;
}
```

---

#### Deel A – Testpaden

1. Hoeveel testpaden zijn er?

2. Welke is het foutpad?

3. Welke zijn alternatieve paden?

---

#### Deel B – Equivalentieklassen

4. Bepaal alle equivalentieklassen.

5. Welke klasse hoort bij de exception?

6. Welke klassen leiden tot hetzelfde bedrag?

---

#### Deel C – Grenswaarden

7. Wat zijn alle grenswaarden?

8. Welke waarden test je net binnen en net buiten elke grens?

9. Maak een volledige testmatrix.

---

### Oefening 5 – Foutpaden & Saboteur (denkniveau hoog)

Stel je voor dat deze methode een externe service gebruikt:

```java
public String processPayment(PaymentService service) {
    try {
        service.charge();
        return "Success";
    } catch (PaymentException e) {
        return "Failed";
    }
}
```

---

#### Deel A – Testpaden

1. Hoeveel testpaden zijn er?

2. Wat is het happy path?

3. Wat is het foutpad?

---

#### Deel B – Teststrategie

4. Waarom kun je het foutpad niet betrouwbaar testen met de echte service?

5. Hoe zou een “saboteur” testdouble eruitzien?

6. Hoe ziet een Expected Exception Test er hier uit?

---
