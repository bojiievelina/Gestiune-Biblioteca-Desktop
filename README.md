# Gestiune-Biblioteca-Desktop

Proiect pentru disciplina PAD: o aplicație desktop pentru evidența cărților dintr-o bibliotecă și a împrumuturilor făcute de cititori.

## Ce face aplicația

- caută cărți după titlu, autor sau ISBN și filtrează rezultatele
- înregistrează cărți noi, cu validarea datelor
- înregistrează împrumuturi și retururi, cu calculul taxei de întârziere
- ține evidența cititorilor și a istoricului lor

## Prototip

Prototipul interfeței este făcut în Figma: **[deschide prototipul]([https://www.figma.com/proto/DE_COMPLETAT](https://www.figma.com/design/R73fZ6pZKvy5t8NWcOYBqC/Gestionarea-unei-biblioteci?m=auto&t=5UYko4ymTu3LNnrs-1))**

Ecranele principale sunt catalogul cu căutare și filtre, fereastra pentru o carte nouă și fereastra pentru împrumut/retur. Lista completă a paginilor și a legăturilor dintre ele este în [prototype/README.md](prototype/README.md), iar exporturile PNG/PDF sunt tot în folderul `prototype`.

## Diagrama cazurilor de utilizare

![Cazuri de utilizare](diagrams/cazuri-utilizare.png)

Descrierea actorilor și scenariile pas cu pas: [docs/specificatie-cazuri-utilizare.md](docs/specificatie-cazuri-utilizare.md)

## Arhitectura

Aplicația folosește modelul MVC, cu un nivel DAO pentru baza de date:

![Arhitectura](diagrams/arhitectura-mvc.png)

- interfața (JavaFX: ferestre FXML + controllere) nu lucrează direct cu baza de date
- logica (serviciile) conține regulile: validarea ISBN, verificarea exemplarelor disponibile, termenele, taxele
- datele se citesc și se scriu prin clasele DAO, într-o bază de date SQL

Detalii: [docs/arhitectura.md](docs/arhitectura.md)

## Conținutul repository-ului

| Folder | Ce conține |
|---|---|
| `docs/` | specificația cazurilor de utilizare, descrierea arhitecturii |
| `diagrams/` | diagramele (sursă Graphviz `.dot`, imagini PNG și PDF) |
| `prototype/` | descrierea prototipului Figma și exporturile lui |
