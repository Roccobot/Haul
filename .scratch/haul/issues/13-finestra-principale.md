# La finestra principale

Type: prototype
Status: resolved
Blocked by:

## Question

Com'è fatta la finestra principale di Haul? Il comportamento è deciso in
[Come si avvia e si segue un download](05-come-si-scarica.md): il campo per gli indirizzi, le due
schede `Download in corso` e `Raccolte scaricate`, la riga di una raccolta con annidato il file in
corso, i contatori, i comandi `Ferma`, `Riprendi`, `Annulla`, `Mostra nel Finder` e `Scarica di
nuovo`. Da decidere con Rocco su un prototipo: la disposizione, le miniature degli ultimi file
arrivati (se ci sono e dove), come si vedono una raccolta ferma, una in errore e la coda vuota, e
dove compaiono le due schede nella barra della finestra in Liquid Glass.

## Answer

Decisa da Rocco il 2026-11-30 sul prototipo usa e getta (branch `prototype/finestra-principale`,
`.scratch/haul/prototypes/finestra-principale-prototype.html`), variante A.

- **Disposizione** (`Forma-01`): una lista compatta, una colonna di raccolte con il campo per gli
  indirizzi in alto; niente barra laterale.
- **Le due schede** (`Schede-01`): un selettore a due segmenti, `Download in corso` e `Raccolte
  scaricate`, al centro della barra della finestra in Liquid Glass, come in Calendario.
- **Le miniature** (`Miniature-01`): una piccola striscia degli ultimi file arrivati, solo dentro la
  riga della raccolta che sta scaricando; le altre righe non ne hanno.
- **Gli stati** (`Stati-01`), come nel prototipo:
  - **ferma**: la riga è grigia, con i file arrivati e `Riprendi`;
  - **in errore**: un segno rosso, la causa in una riga e il comando che la risolve (per l'accesso
    scaduto `Accedi di nuovo`, deciso in [L'accesso ai siti che lo chiedono](08-accesso-ai-siti.md));
    la raccolta resta al suo posto nella lista;
  - **coda vuota**: il campo e una frase che invita a incollare un indirizzo.
- I testi esatti si scrivono con `/microcopy-it` e `/microcopy-en` durante la costruzione e si
  validano nel collaudo.
