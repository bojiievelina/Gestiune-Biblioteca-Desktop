# Specificația cazurilor de utilizare

![Diagrama cazurilor de utilizare](../diagrams/cazuri-utilizare.png)

## Actori

Bibliotecarul este singurul care lucrează direct în aplicație. El caută cărți, adaugă cărți noi în fond și înregistrează împrumuturile și retururile.

Cititorul nu folosește aplicația, dar participă la împrumut, retur și prelungire: vine la ghișeu cu permisul și cu cartea.

## Cazuri de utilizare pe pachete

Catalog
- Caută o carte (după titlu, autor sau ISBN)
- Filtrează și sortează rezultatele (gen, disponibilitate, limbă), extinde căutarea
- Vede detaliile cărții, extinde căutarea

Fond de carte
- Înregistrează o carte nouă, include validarea; încărcarea copertei este opțională (extend)
- Modifică datele unei cărți, include validarea
- Retrage cartea din fond (carte deteriorată sau pierdută)
- Validează ISBN-ul și câmpurile obligatorii

Circulație
- Înregistrează un cititor
- Înregistrează un împrumut, include verificarea permisului și a exemplarelor disponibile
- Înregistrează un retur; taxa de întârziere se calculează doar dacă termenul a fost depășit (extend)
- Prelungește termenul
- Vede istoricul cititorului

## Scenarii

### S1. Căutarea unei cărți

| | |
|---|---|
| Actor | Bibliotecar |
| Declanșator | un cititor întreabă de o carte |
| Pași | 1. Bibliotecarul scrie în bara de căutare un titlu, un autor sau un ISBN.<br>2. Aplicația afișează coperțile cărților găsite, cu numărul de exemplare disponibile.<br>3. Opțional, bibliotecarul restrânge lista cu filtrele Gen, Disponibilitate și Limbă, sau schimbă sortarea.<br>4. Click pe o copertă deschide detaliile cărții. |
| Excepții | Nu există rezultate: aplicația afișează „Nicio carte găsită” și butonul „Șterge filtrele”. |
| Rezultat | Bibliotecarul știe dacă are cartea și câte exemplare sunt libere. |

### S2. Înregistrarea unei cărți noi

| | |
|---|---|
| Actor | Bibliotecar |
| Declanșator | biblioteca a primit cărți noi |
| Pași | 1. Click pe „Înregistrarea unei cărți noi”; se deschide fereastra modală.<br>2. Completează titlul, autorul, editura, anul, ISBN-ul, genul și numărul de exemplare.<br>3. Opțional, adaugă coperta (JPG/PNG).<br>4. Click pe „Salvează cartea”.<br>5. Aplicația verifică datele și salvează cartea, iar fereastra se închide. |
| Excepții | Câmpuri obligatorii goale sau ISBN greșit: cartea nu se salvează, câmpurile cu probleme se colorează în roșu și apare mesajul de eroare.<br>ISBN deja existent: aplicația întreabă dacă se adaugă exemplare la cartea existentă. |
| Rezultat | Cartea apare în catalog. |

### S3. Înregistrarea unui împrumut

| | |
|---|---|
| Actori | Bibliotecar, Cititor |
| Declanșator | cititorul vrea să ia o carte acasă |
| Pași | 1. Din pagina principală, click pe „Înregistrarea unui împrumut/retur”; tab-ul Împrumut este activ.<br>2. Bibliotecarul caută cititorul după nume sau după numărul permisului.<br>3. Caută cartea; aplicația arată câte exemplare sunt disponibile.<br>4. Alege termenul (7, 14 sau 21 de zile); data returnării se calculează automat.<br>5. Verifică fișa împrumutului și apasă „Înregistrează împrumutul”. |
| Excepții | Permis expirat sau cititor cu întârzieri: împrumutul este blocat.<br>Niciun exemplar disponibil: butonul de înregistrare este inactiv. |
| Rezultat | Exemplarul este marcat ca împrumutat. |

### S4. Înregistrarea unui retur

| | |
|---|---|
| Actori | Bibliotecar, Cititor |
| Declanșator | cititorul aduce cartea înapoi |
| Pași | 1. Tab-ul Retur.<br>2. Bibliotecarul caută cititorul; apar cărțile pe care le are acasă.<br>3. Bifează cartea adusă.<br>4. Dacă termenul a trecut, aplicația calculează taxa (zile de întârziere × taxa pe zi).<br>5. Click pe „Înregistrează returul”. |
| Rezultat | Exemplarul redevine disponibil; taxa, dacă există, se trece în fișa cititorului. |
