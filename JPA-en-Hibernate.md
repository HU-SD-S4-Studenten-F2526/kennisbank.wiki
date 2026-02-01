# JPA en Spring Data JPA (werken met `JpaRepository`)

## Persistentie in backend-applicaties

Objecten in een Java-applicatie bestaan zolang de applicatie draait.  
Zodra de applicatie stopt, is alles in het geheugen weg.

**Persistentie** gaat over het duurzaam opslaan van deze data, meestal in een **relationele database** (zoals PostgreSQL).

In Spring-backendprojecten gebruiken we hiervoor:

- **JPA (Java Persistence API)** – de standaard

- **Hibernate** – de implementatie

- **Spring Data JPA** – de Spring-integratie met repositories

---

## Van SQL-denken naar object-denken

Relationele databases werken met:

- tabellen

- kolommen

- rijen

- primary & foreign keys

Java-applicaties werken met:

- objecten

- toestand (velden)

- gedrag (methodes)

Deze modellen passen niet 1-op-1 op elkaar. Dit noemen we de  
**object–relational impedance mismatch**.

JPA lost dit op door:

- Java-objecten automatisch te vertalen naar tabellen

- relaties tussen objecten te mappen naar foreign keys

- wijzigingen in objecten te vertalen naar SQL

---

## Entities: Java-klassen als database-entiteiten

Een **entity** is een Java-klasse die door JPA wordt opgeslagen in de database.

```java
@Entity
public class Chips {

    @Id
    @GeneratedValue
    private Long id;

    private Long amount;

    protected Chips() {}
}
```

Wat hier gebeurt:

- `@Entity` → deze klasse wordt een tabel

- `@Id` → primary key

- `@GeneratedValue` → id wordt automatisch gegenereerd

- velden worden automatisch kolommen

- een lege constructor is verplicht voor Hibernate

---

## Relaties tussen entities

JPA ondersteunt relaties tussen entiteiten.

### Many-to-One

```java
@Entity
public class User {

    @Id
    private String username;

    @ManyToOne
    private Subscription subscription;
}
```

### One-to-Many

```java
@Entity
public class Game {

    @OneToMany
    private List<Round> rounds = new ArrayList<>();
}

```

### Many-to-Many

```java
@Entity
public class Transfer {

    @ManyToMany
    private List<Category> categories;
}

```

Let op:

- `ManyToOne` is standaard **eager**

- `OneToMany` en `ManyToMany` zijn standaard **lazy**

---

## Spring Data JPA en `JpaRepository`

In plaats van zelf databasecode te schrijven, werken we met **repositories**.

```java
public interface ChipsRepository
        extends JpaRepository<Chips, Long> {
}

```

Spring genereert automatisch methodes zoals:

- `findById`

- `findAll`

- `save`

- `delete`

Je hoeft **geen SQL** te schrijven voor standaardgebruik.

---

## Nieuwe objecten opslaan (`save`)

Voor **nieuwe entities** gebruik je altijd `save()`.

```java
Chips chips = new Chips(100);
chipsRepository.save(chips);

```

Wat hier gebeurt:

- het object krijgt een database-id

- er wordt een `INSERT` uitgevoerd

- het object wordt persistent

---

## Bestaande objecten wijzigen: waarom `save()` vaak NIET nodig is

### De kernregel

> **Als je een entity via een `JpaRepository` ophaalt binnen een transactie en daarna wijzigt, hoef je géén `save()` aan te roepen.**

Dit heet **dirty checking**.

---

### Stap voor stap

#### 1. Entity ophalen

```java
Chips chips = chipsRepository.findById(id)
        .orElseThrow();

```

- Dit object wordt nu door JPA **gevolgd**

- De oorspronkelijke toestand wordt onthouden

---

#### 2. Object aanpassen

`chips.deposit(50);`

- Je roept een **domeinmethode** aan

- Er gebeurt nog geen SQL

- Je werkt puur object-georiënteerd

---

#### 3. Transactie eindigt

```java
@Transactional
public void deposit(Long id, Long amount) {
    Chips chips = chipsRepository.findById(id).orElseThrow();
    chips.deposit(amount);
}

```

Bij het einde van de transactie:

- JPA vergelijkt oude en nieuwe toestand

- Ziet dat `amount` is veranderd

- Voert automatisch een `UPDATE` uit

👉 Daarom is `save()` hier **overbodig**

---

## Wanneer gebruik je `save()` wél bij updates?

### ✔ Bij nieuwe objecten

`chipsRepository.save(new Chips(100));`

### ✔ Bij detached objecten (bijv. vanuit een DTO)

`chipsRepository.save(chips);`

### ❌ Niet nodig bij:

- entities die je net via de repository hebt opgehaald

- wijzigingen binnen één transactie

---

## Waarom werkt dit zo?

JPA is **toestandsgericht**, niet actiegericht.

Je beschrijft niet:

> “Doe een update”

Maar:

> “Dit object verandert van toestand”

JPA vertaalt die toestandsverandering automatisch naar SQL.

Dit sluit goed aan bij:

- domeingedreven ontwerpen

- rijke domeinmodellen

- business-logica in objecten

---

## AttributeConverter: complexe attributen opslaan met JPA

Soms wil je in je domeinmodel werken met **rijke types**, maar deze **niet als aparte entity** opslaan in de database.

Voor dit soort situaties biedt JPA de **`jakarta.persistence.AttributeConverter`**.

---

## Het probleem dat een AttributeConverter oplost

JPA kan standaard omgaan met:

- primitives (`int`, `long`, `boolean`)

- `String`

- `Enum`

- relaties naar andere entities

Maar **niet** met bijvoorbeeld:

- `List<Enum>`

- value objects

- samengestelde types die je als *één kolom* wilt opslaan

Voorbeeld (dit werkt **niet** automatisch):

`@Entity public class Feedback {    private List<Mark> marks; }`

Hibernate weet hier niet:

- hoe dit in SQL moet worden opgeslagen

- in hoeveel kolommen

- in welk formaat

---

## Oplossing 1 (context): @ElementCollection

Een bekende oplossing is:

`@ElementCollection private List<Mark> marks;`

➡️ Dit resulteert in:

- een **extra tabel**

- extra **JOINs**

- genormaliseerde opslag

Dit is correct, maar **niet altijd wenselijk**.

---

## Oplossing 2: AttributeConverter

Met een **AttributeConverter** bepaal je zelf:

- hoe een Java-type wordt omgezet naar een database-type

- en hoe het weer terug wordt geconverteerd

Typisch:

- Java → `String`

- Database → `String`

---

## Voorbeeld: List<Mark> opslaan als één String

### 1. De converter

```java
@Converter
public class MarksConverter
        implements AttributeConverter<List<Mark>, String> {

    @Override
    public String convertToDatabaseColumn(List<Mark> marks) {
        return marks.stream()
                .map(Mark::name)
                .collect(Collectors.joining(","));
    }

    @Override
    public List<Mark> convertToEntityAttribute(String dbValue) {
        return Arrays.stream(dbValue.split(","))
                .map(Mark::valueOf)
                .toList();
    }
}

```

Wat hier gebeurt:

- Java: `List<Mark>`

- Database: `"CORRECT,ABSENT,PRESENT"`

- Volledig onder jouw controle

---

### 2. Converter toepassen op een entity

```java
@Entity
public class Feedback {

    @Id
    @GeneratedValue
    private Long id;

    private String attempt;

    @Convert(converter = MarksConverter.class)
    private List<Mark> marks;

    protected Feedback() {}
}

```

➡️ Resultaat:

- **één kolom**

- **geen extra tabel**

- **geen joins**

---

## Wanneer gebruik je een AttributeConverter?

### ✔ Wel gebruiken bij:

- value objects zonder eigen identiteit

- kleine collecties (bijv. enums)

- data die logisch **bij elkaar hoort**

- performance-gevoelige read-modellen

### ❌ Niet gebruiken bij:

- echte entiteiten met een eigen lifecycle

- data waarop je wilt **query’en in SQL**

- complexe relaties

- data die je afzonderlijk wilt aanpassen

---

## Belangrijke trade-off (expliciet maken voor studenten)

Een AttributeConverter is een **bewuste denormalisatie**.

Voordelen:

- minder tabellen

- minder joins

- eenvoudiger datamodel

Nadelen:

- database “begrijpt” de structuur niet

- lastiger te query’en

- minder flexibel bij toekomstige wijzigingen

Dit is geen “trucje”, maar een **ontwerpbeslissing**.

---

## AttributeConverter vs JpaRepository

Belangrijk om te benadrukken:

- De converter werkt **volledig transparant**

- `JpaRepository` blijft hetzelfde werken

- `save()`, `findById()`, dirty checking → allemaal onveranderd

Voor studenten voelt dit dus als:

> “Ik werk met mijn domeinmodel, JPA regelt de rest”

---

## Samenvatting

- Gebruik `AttributeConverter` als JPA een type niet automatisch kan opslaan

- Je bepaalt zelf de mapping Java ↔ database

- Ideaal voor value objects en compacte opslag

- Wees bewust van de denormalisatie

- Past perfect bij werken met `JpaRepository`
