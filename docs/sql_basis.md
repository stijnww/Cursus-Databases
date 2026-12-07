# SQL basis

## CREATE TABLE

Met `CREATE TABLE` maak je een nieuwe tabel aan. Je geeft de tabel een naam en bepaalt welke kolommen erin staan. Per kolom geef je een datatype op, bijvoorbeeld voor tekst, getallen of datums.

Voorbeeld:

```sql
CREATE TABLE klanten (
    klant_id INT PRIMARY KEY,
    naam VARCHAR(100),
    email VARCHAR(100),
    geboortedatum DATE
);
```

Dit maakt een tabel `klanten` met een kolom voor een getal, kolommen voor tekst en een kolom voor een datum. `klant_id` is de primaire sleutel: elke klant krijgt een unieke identificatie.

Een vreemde sleutel verwijst naar de primaire sleutel van een andere tabel. Zo kun je tabellen aan elkaar koppelen en voorkom je dat een bestelling verwijst naar een klant die niet bestaat:

```sql
CREATE TABLE bestellingen (
    bestel_id INT PRIMARY KEY,
    klant_id INT,
    totaal DECIMAL(10,2),
    FOREIGN KEY (klant_id) REFERENCES klanten(klant_id)
);
```

In dit voorbeeld is `bestel_id` de primaire sleutel van `bestellingen`. De vreemde sleutel `klant_id` verwijst naar `klant_id` in `klanten`.

## SELECT

`SELECT` wordt gebruikt om gegevens uit een database op te halen. Het is waarschijnlijk het meest gebruikte SQL-commando.

Basisvoorbeeld:

```sql
SELECT *
FROM klanten;
```

Deze query geeft alle kolommen en alle rijen uit de tabel `klanten` terug.

Als je alleen bepaalde kolommen wilt zien:

```sql
SELECT naam, email
FROM klanten;
```

Je kunt ook voorwaarden toevoegen met `WHERE`:

```sql
SELECT naam, email
FROM klanten
WHERE klant_id = 1;
```

Met `ORDER BY` kun je resultaten sorteren:

```sql
SELECT naam, email
FROM klanten
ORDER BY naam ASC;
```

## INSERT

`INSERT` wordt gebruikt om nieuwe records aan een tabel toe te voegen.

Basisvoorbeeld:

```sql
INSERT INTO klanten (klant_id, naam, email)
VALUES (1, 'Anna', 'anna@example.com');
```

Je kunt meerdere records tegelijk invoegen:

```sql
INSERT INTO klanten (klant_id, naam, email)
VALUES
    (2, 'Bob', 'bob@example.com'),
    (3, 'Celine', 'celine@example.com');
```

## UPDATE

`UPDATE` wordt gebruikt om bestaande gegevens te wijzigen.

Voorbeeld:

```sql
UPDATE klanten
SET email = 'nieuw@email.com'
WHERE klant_id = 1;
```

Hierbij wordt alleen de klant met `klant_id = 1` aangepast. Zonder `WHERE` zouden alle records worden gewijzigd.

## DELETE

`DELETE` wordt gebruikt om records uit een tabel te verwijderen.

Voorbeeld:

```sql
DELETE FROM klanten
WHERE klant_id = 1;
```

Let op: ook hier is `WHERE` belangrijk. Zonder `WHERE` zouden alle gegevens uit de tabel worden verwijderd.

## Samenvatting

Veelgebruikte SQL-commando's in dit hoofdstuk zijn:

- `CREATE TABLE`: een tabel aanmaken
- `SELECT`: gegevens lezen
- `INSERT`: gegevens toevoegen
- `UPDATE`: gegevens aanpassen
- `DELETE`: gegevens verwijderen

Met deze opdrachten kun je tabellen aanmaken en gegevens lezen en aanpassen.

## In één oogopslag

- `CREATE TABLE` = maak een tabel aan
- `SELECT` = lees gegevens
- `INSERT` = voeg gegevens toe
- `UPDATE` = wijzig gegevens
- `DELETE` = verwijder gegevens

## Snel overzicht

| Commando | Doel | Voorbeeld |
|---|---|---|
| `CREATE TABLE` | Een tabel aanmaken | `CREATE TABLE klanten (...);` |
| `SELECT` | Gegevens ophalen | `SELECT * FROM klanten;` |
| `INSERT` | Nieuwe gegevens toevoegen | `INSERT INTO klanten ...` |
| `UPDATE` | Bestaande gegevens aanpassen | `UPDATE klanten SET ...` |
| `DELETE` | Gegevens verwijderen | `DELETE FROM klanten WHERE ...` |

## Oefenopdrachten

1. Schrijf een query die van alle klanten alleen de naam en e-mailadres toont, gesorteerd op naam van A tot Z.
2. Voeg twee nieuwe klanten toe aan de tabel `klanten` en wijzig daarna het e-mailadres van één van die klanten. Verwijder daarna de klant die je als tweede hebt toegevoegd.
