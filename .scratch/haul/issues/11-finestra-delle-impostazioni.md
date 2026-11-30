# La finestra delle impostazioni

Type: prototype
Status: resolved
Blocked by: 03, 06, 07, 08

## Question

Come si presenta la finestra delle impostazioni, e quali voci sono curate a mano? Da mostrare a
Rocco in un prototipo: le schede (generali, cartelle, rinomina, accessi, gallery-dl, avanzate), le
voci principali curate con controlli nativi di macOS, e la sezione avanzata generata da
`configuration.rst` (ricerca, raggruppamento per sito, valori di serie, spiegazioni tradotte o in
inglese). Già decise in [Come si avvia e si segue un download](05-come-si-scarica.md) ed entrano
nella finestra: quante raccolte scaricano insieme (due di serie), quanto durano le raccolte
scaricate (da 1 a 30 giorni, 7 di serie), il suono a fine coda, e `Esporta` e `Importa` di
impostazioni e archivio.

## Answer

Deciso con Rocco il 2026-11-30 sul prototipo di tre varianti (le sigle sono le sue risposte).
Prototipo: `.scratch/haul/prototypes/impostazioni-prototype.html` sul branch usa e getta
`prototype/impostazioni`, mai su `main`, pubblicato anche come artefatto privato
([Haul, finestra delle impostazioni](https://claude.ai/code/artifact/cb67d067-389a-4d83-9db8-f5fb9ef11f28)).

- **Forma** (`Forma-03`): una finestra con la barra laterale, come Impostazioni di Sistema, e una
  ricerca in cima alla barra che trova anche le opzioni avanzate e porta alla sezione Avanzate col
  filtro già applicato. Scartate le schede in alto (A) e la pagina unica (C).
- **Sei sezioni** (`Schede-01`), nessuna per la rinomina, che ha criteri fissi
  ([La rinomina automatica](07-rinomina.md)):
  - **Generali**: raccolte scaricate insieme (2 di serie, da 1 a 6), quanto tenere le raccolte
    scaricate (7 giorni, da 1 a 30), l'indirizzo copiato proposto al ritorno su Haul, l'avviso a
    fine raccolta, il suono a fine coda (spento);
  - **Download**: la sola cartella principale con `Cambia...`, un pulsante che spiega come Haul
    ordina sottocartelle e nomi; che cosa scaricare: video, dati dei post accanto ai file
    (postprocessore `metadata`), data dei file come sul sito (`downloader.*.mtime`);
  - **Account**: un accesso per sito con lo stato (`Attivo`, `Scaduto`), `Esci` e
    `Accedi di nuovo`; i siti compaiono la prima volta che chiedono l'accesso
    ([L'accesso ai siti che lo chiedono](08-accesso-ai-siti.md));
  - **gallery-dl**: la versione, `Controlla ora`, `Aggiorna da solo`; il garbo verso i siti:
    pausa fra le richieste (`sleep-request`), tentativi (`retries`, 4 di serie), attesa massima
    (`timeout`, 30 s di serie) (`Garbo-01`);
  - **Archivio**: quanti file Haul ricorda, `Esporta...` e `Importa...` di impostazioni e archivio
    ([Come si avvia e si segue un download](05-come-si-scarica.md));
  - **Avanzate**: tutte le opzioni del catalogo generato da `configuration.rst`, con un filtro per
    sito, il valore di serie, il segno `Modificata` e il controllo scelto dal tipo
    ([Le opzioni di gallery-dl e il modo di guidarlo](03-opzioni-di-gallery-dl.md)).
- **Lingua delle Avanzate** (`Avanzate-01`): le descrizioni restano in inglese, com'è la
  documentazione; le voci curate hanno testi in italiano e inglese.
- **Resta alla costruzione**: i testi definitivi con `/microcopy-it` e `/microcopy-en`, i limiti
  delle regolazioni (per esempio la pausa massima), la resa in SwiftUI.
