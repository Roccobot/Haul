# gallery-dl col Python del Mac

Haul non include un Python: usa quello già presente sul Mac, il più recente dalla 3.8 in su, e
installa gallery-dl, `requests` e `yt-dlp` da PyPI in un ambiente suo in `Application Support`
(scelte `Fonte-05` e `Python-01`, 2026-11-30). Se non c'è un Python adatto, la configurazione
guidata spiega come installarlo con Homebrew, e senza non si va avanti. Rocco l'ha preferito alla
proposta della ricerca, un Python firmato e incluso nell'app, sapendo che chi non conosce il
terminale incontra un passo in più; `ffmpeg` segue la stessa strada (`Ffmpeg-01`).

## Considered Options

- **Python incluso e firmato con l'app** (`Fonte-03`): nessun passo per l'utente, ma un'app più
  pesante, un Python da aggiornare a ogni rilascio e da firmare in ogni sua parte; scartato.
- **Eseguibile ufficiale di gallery-dl**: per macOS c'è solo la build giornaliera di sviluppo,
  senza firma vera; scartato.

## Consequences

- La prova tecnica (`Tecnico-02`) verifica il lancio di gallery-dl da un Python di Homebrew e la
  firma dell'app con un processo esterno non firmato da Haul.
