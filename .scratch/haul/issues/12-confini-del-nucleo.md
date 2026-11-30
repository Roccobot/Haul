# I confini fra nucleo e interfaccia

Type: grilling
Status: resolved
Blocked by: 01, 02, 03

## Question

Il nucleo resta in Rust? E che cosa vive nel nucleo e che cosa nell'interfaccia? La regola
inderogabile chiede le decisioni nel nucleo, con le prove, e l'interfaccia che le esegue. Da
decidere con Rocco, coi risultati delle tre ricerche: il linguaggio del nucleo (Rust come proposto,
o Swift se il ponte costa più di quanto rende); le responsabilità del nucleo (modello delle
impostazioni e generazione del `config.json`, coda dei download, gestione del processo di
gallery-dl e lettura del suo avanzamento, aggiornamento dell'eseguibile, regole di cartelle e
rinomina); dove vive il codice nel repo; come si prova il nucleo senza interfaccia. In più si
conferma la fonte di gallery-dl proposta dalla ricerca (`Fonte-03`: Python incluso e gallery-dl da
PyPI) e si decide se un primo prototipo tecnico (build UniFFI, Python incluso, firma e
notarizzazione vere) precede la specifica, visto che tre ricerche lo chiedono.

⚠️ **Aggiornata il 2026-11-30**: il linguaggio è deciso, tutto in Swift (`Linguaggio-01`, Rocco,
in `Rules.md` § '🗺️ Le scelte della mappa'), quindi la prima domanda e la build UniFFI cadono.
Restano: le responsabilità del nucleo, dove vive il codice nel repo (per esempio un pacchetto Swift
a sé), come si prova il nucleo senza interfaccia, la conferma di `Fonte-03` e se un primo
prototipo tecnico (Python incluso, firma e notarizzazione vere) precede la specifica.

## Answer

Deciso con Rocco il 2026-11-30 (tre giri a scelta multipla, le sigle sono le sue risposte).

- **Linguaggio**: tutto in Swift, solo macOS (`Linguaggio-01`, deciso prima di questo ticket).
- **Il nucleo decide tutto** (`Nucleo-02`): impostazioni e `config.json` di Haul, coda delle
  raccolte, lancio di gallery-dl e lettura del suo avanzamento, aggiornamento di gallery-dl,
  regole di cartelle e rinomina, accessi (OAuth, cookie del browser, Portachiavi), archivio con
  esporta e importa. L'interfaccia mostra lo stato e raccoglie i comandi, senza regole sue.
- **Dove vive il codice** (`Codice-01`): il nucleo è un pacchetto Swift a sé, `HaulCore`, che si
  compila e si prova senza l'app; l'app Xcode lo usa, e la separazione la garantisce il compilatore.
- **Prove** (`Prove-01`): ogni regola del nucleo ha prove automatiche; un gallery-dl finto stampa
  righe registrate, così le prove non toccano internet. Girano su GitHub Actions (repo pubblico) e
  sul Mac.
- **Da dove arriva gallery-dl** (`Fonte-05`, `Python-01`), al posto della proposta `Fonte-03`
  (Python incluso nell'app): **Haul usa il Python del Mac**. Cerca i Python presenti (Homebrew,
  strumenti da riga di comando di Apple), prende il più recente dalla 3.8 in su, il minimo che
  gallery-dl 1.32.21 dichiara (`python_requires=">=3.8"` nel suo `setup.py`), e lo mostra nella
  sezione gallery-dl delle impostazioni, dove si può cambiare. gallery-dl, `requests` e `yt-dlp`
  si installano da PyPI in un ambiente di Haul in `Application Support`, che non tocca il Python
  del sistema. **Se non c'è nessun Python adatto**, la configurazione guidata spiega come
  installarlo con Homebrew, e senza non si va avanti. Gli eseguibili ufficiali di gallery-dl non
  servono: le stabili ne hanno solo per Windows e Linux, e per macOS c'è soltanto la build
  giornaliera di sviluppo, senza firma vera ([fonte-di-gallery-dl.md](../research/fonte-di-gallery-dl.md)).
- **La prova tecnica è la prima tappa della costruzione** (`Tecnico-02`): una piccola app usa e
  getta che lancia gallery-dl col Python del Mac, legge il suo avanzamento e passa firma e
  autenticazione Apple. Rocco ha già un account Apple Developer attivo, con due app pubblicate.
  Se una scelta non regge, si torna sulla mappa.

## Comments

- 2026-11-30, primo giro con Rocco: `Codice-01` il nucleo è un pacchetto Swift a sé (`HaulCore`), che
  l'app usa; `Prove-01` prove automatiche del nucleo con un gallery-dl finto, su Actions e sul Mac.
  `Fonte-04`: Rocco preferisce il Python del Mac, con una guida a Homebrew se manca, e chiede se
  gallery-dl pubblichi eseguibili (da chiarire nel giro dopo). `Nucleo-01`: chiede che cosa cambia.
- Secondo e terzo giro: `Fonte-05` solo il Python del Mac; `Nucleo-02` tutto nel nucleo, accessi
  compresi; `Python-01` il più recente dalla 3.8 in su, cambiabile; `Tecnico-02` la prova tecnica
  è la prima tappa della costruzione. Ticket chiuso.
