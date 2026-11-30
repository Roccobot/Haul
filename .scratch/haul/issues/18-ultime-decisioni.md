# Le ultime decisioni: permessi, accessibilità, README

Type: grilling
Status: resolved
Blocked by:

## Question

Tre temi piccoli, riuniti in un ticket per scelta di Rocco (`Giro-01`, 2026-11-30):

- **I permessi delle cartelle**: macOS chiede il consenso per scrivere in certe cartelle
  (`Download`, `Documenti`, dischi esterni), e a scrivere è gallery-dl, lanciato da Haul. Da
  decidere come regola: quando e come Haul spiega la richiesta prima che compaia, che cosa fa se
  il consenso è negato, e che cosa si verifica nella prova tecnica.
- **L'accessibilità**: quale livello promette la 1.0 per VoiceOver, l'uso con la sola tastiera,
  il contrasto aumentato, il movimento ridotto e il testo più grande, e come si prova.
- **Il `README.md` bilingue e la pagina di download**: dove vive la pagina (una cartella `Haul/`
  nell'hub come `Difform/`, o le sole release di GitHub), che cosa contengono pagina e `README.md`,
  e da quale versione esistono.

## Answer

Decisa da Rocco il 2026-11-30, in conversazione.

- **Permessi delle cartelle** (`Permessi-01`): la configurazione guidata crea la radice, con una
  riga che spiega che macOS chiederà il permesso e perché, così la richiesta arriva lì e non a metà
  di un download. Se il permesso è negato, la coda si ferma come per il disco mancante
  ([Cartelle e sottocartelle dei download](06-cartelle.md)), con un avviso e un pulsante che apre
  Impostazioni di Sistema alla voce giusta. Che la richiesta di macOS nomini Haul anche quando a
  scrivere è gallery-dl, lanciato da Haul, si verifica nella prova tecnica.
- **Accessibilità** (`Accessibile-02`): la 1.0 dà quello che i controlli di sistema di SwiftUI e
  AppKit danno da sé, senza lavoro né prove dedicate. ⚠️ Gli elementi disegnati da Haul (la riga
  della raccolta con le miniature, i contatori) non sono coperti da questa scelta: quello che
  VoiceOver ne legge si vede nel collaudo.
- **Pagina di download** (`Pagina-01`): su GitHub Pages del repo di Haul, `roccobot.github.io/Haul/`,
  accanto all'elenco degli aggiornamenti di Sparkle previsto in
  [Firma, autenticazione e aggiornamenti di Haul](04-firma-e-aggiornamenti.md); entra nella mappa
  del sito (`sitemap.xml`, `llms.txt` dell'hub) e nella scheda di Haul in RoccoHub.
- **Quando** (`Quando-01`): il `README.md` bilingue (inglese, poi italiano) si scrive subito, perché
  il repo è già pubblico: che cos'è Haul, a che punto è, la licenza; si aggiorna a ogni tappa. La
  pagina di download nasce con la 1.0.
