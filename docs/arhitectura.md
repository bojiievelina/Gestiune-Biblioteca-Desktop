# Arhitectura aplicației

Aplicația este gândită ca un proiect Java cu interfața în JavaFX și datele într-o bază de date relațională (SQL). Codul este împărțit după modelul MVC, cu un nivel DAO separat pentru accesul la baza de date.

![Arhitectura MVC](../diagrams/arhitectura-mvc.png)

## Cele trei părți

1. Interfața grafică (`view` + `controller`)
   - `view` conține ferestrele descrise în fișiere FXML: catalogul, fereastra pentru cartea nouă și fereastra de împrumut/retur. Acestea corespund ecranelor din prototipul Figma.
   - `controller` primește evenimentele (click pe buton, text scris în căutare) și apelează serviciile. Un controller nu scrie SQL și nu deschide conexiuni.

2. Logica aplicației (`service` + `model`)
   - `CarteService`: căutare și filtrare, validarea ISBN-ului (13 cifre și cifra de control), adăugarea și modificarea cărților.
   - `ImprumutService`: verifică permisul și exemplarele disponibile, calculează data returnării și taxa de întârziere.
   - `CititorService`: înregistrarea cititorilor și istoricul lor.
   - `model`: clasele simple `Carte`, `Exemplar`, `Cititor`, `Imprumut`, `Gen`.

3. Accesul la date (`dao` + `db`)
   - Pentru fiecare entitate există o interfață DAO (`CarteDAO`, `ImprumutDAO`, `CititorDAO`) și o implementare cu JDBC.
   - `ConexiuneDB` gestionează conexiunile la baza de date SQL.
   - Serviciile lucrează doar cu interfețele DAO. Astfel, baza de date poate fi schimbată, sau înlocuită în teste cu date fictive, fără modificări în servicii.

Regula de bază: fiecare nivel vorbește doar cu nivelul de sub el (controller → service → dao → bază de date).

## Organizarea codului (propusă)

```
src/main/java/biblioteca/
    controller/
    service/
    dao/
    dao/jdbc/
    model/
    db/
src/main/resources/biblioteca/view/    (fișierele .fxml și imaginile)
```

## Tabele în baza de date

| Tabel | Coloane |
|---|---|
| `carte` | id, titlu, autor, editura, an, isbn (unic), gen_id, coperta |
| `gen` | id, denumire |
| `exemplar` | id, carte_id, nr_inventar, stare (disponibil / împrumutat / retras) |
| `cititor` | id, nume, prenume, nr_permis (unic), telefon, permis_valabil_pana |
| `imprumut` | id, exemplar_id, cititor_id, data_imprumut, termen, data_retur, taxa |

## Tehnologii

- Java 21, JavaFX 21
- bază de date relațională SQL, accesată prin JDBC
- Maven pentru build
