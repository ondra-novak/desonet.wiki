# Základní struktura

 * ID
 * Revize
 * Odesílatel
 * Příjemci
 * Veřejná část (public)
 * Neveřejná část  (private)
 * Lajky
 * Šifrovací klíče
 * Digitální podpis

## ID a Revize

 * ID: Globální identifikace příspěvku (může být GUID, nebo HASH obsahu). Slouží pouze k identifikaci
 * Revize: Pokud je příspěvek změněn, 

```
{
  "_id":"<identifakor>",
  "_rev":"<id revize>",
  ...
}
```

## Odesílatel

