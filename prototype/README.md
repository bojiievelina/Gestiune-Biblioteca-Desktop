# Prototipul în Figma

Link: https://www.figma.com/design/R73fZ6pZKvy5t8NWcOYBqC/Gestionarea-unei-biblioteci?m=auto&t=5UYko4ymTu3LNnrs-1

## Pagini

1. Pagina principală: antetul cu titlul și meniul, imaginea cu cărți, bara de căutare, cărțile din catalog (copertă + titlu) și cele două butoane mari, „Înregistrarea unei cărți noi” și „Înregistrarea unui împrumut/retur”.
2. Căutare: rezultatele pentru textul scris, cu filtrele Gen, Disponibilitate, Limbă și Sortare și cu numărul de exemplare disponibile sub fiecare carte.
3. Carte nouă: fereastra modală pentru înregistrarea unei cărți (copertă, titlu, autor, editură, an, ISBN, gen, număr de exemplare).
4. Carte nouă - eroare: aceeași fereastră, cu câmpurile greșite marcate cu roșu.
5. Împrumut: alegerea cititorului și a cărții, data și termenul, fișa împrumutului.
6. Retur: cărțile cititorului, cartea returnată și calculul taxei de întârziere.

## Interacțiuni (modul Prototype)

- Pagina principală, click în bara de căutare → Căutare
- Pagina principală / Căutare, „Înregistrarea unei cărți noi” → se deschide fereastra Carte nouă peste pagină (Open overlay)
- Carte nouă, „Salvează cartea” → Carte nouă - eroare (Swap overlay, ca exemplu de validare)
- Carte nouă / Carte nouă - eroare, „Anulează” sau X → se închide fereastra (Close overlay)
- Pagina principală / Căutare, „Înregistrarea unui împrumut/retur” → Împrumut
- Împrumut, tab „Retur” → Retur; Retur, tab „Împrumut” → Împrumut
- Împrumut / Retur, butoanele de înregistrare, „Anulează” și titlul din antet → Pagina principală

Fluxul pornește din Pagina principală.

## Export

Paginile exportate din Figma (PNG):

| Fișier | Pagina |
|---|---|
| [Catalog.png](<Catalog.png>) | Căutare cu filtre |
| [Carte noua.png](<Carte noua.png>) | Carte nouă |
| [Carte noua eroare.png](<Carte noua eroare.png>) | Carte nouă - eroare |
| [Imprumut.png](<Imprumut.png>) | Împrumut |
| [Retur.png](<Retur.png>) | Retur |
