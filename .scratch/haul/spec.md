# Haul 1.0: la specifica

> **Che cos'è questo file.** La specifica da cui parte la costruzione di Haul 1.0, ricavata dalle
> risposte dei diciotto ticket della [mappa](map.md). Ogni sezione dice che cosa fa l'app e rimanda
> al ticket che ne tiene il dettaglio e le scelte di Rocco; una sigla come `Coda-01` è la risposta
> di Rocco in quel ticket (le sigle si leggono insieme al ticket, perché alcune si ripetono fra
> ticket diversi). Le decisioni difficili da rovesciare sono in `docs/adr/`, il vocabolario in
> `GLOSSARY.md`. Scritta e approvata da Rocco il 2026-11-30: la costruzione parte dalla prova
> tecnica (§ 17).

## 1. 🎯 Che cos'è

Haul è un'app per macOS che dà un'interfaccia nativa a gallery-dl: si incolla un indirizzo, Haul
scarica tutti i file che ne vengono in una cartella decisa da lui, li rinomina con criteri fissi e
tiene gallery-dl aggiornato. Serve chi non conosce gallery-dl e chi lo usa già (`Utente-03`).

- **Piattaforma**: macOS 27.2 o successivo, build `arm64`, interfaccia in SwiftUI e AppKit con
  Liquid Glass ([ADR 0002](../../docs/adr/0002-all-swift-macos-only.md)).
- **Lingue**: italiano e inglese, secondo la lingua del sistema, inglese per le altre (`Lingue-01`).
  I testi si scrivono con `/microcopy-it` e `/microcopy-en` e si approvano nel collaudo.
- **Aspetto**: tema chiaro e scuro dal sistema, senza interruttore (`Tema-01`); colore d'accento di
  sistema (`Accento-01`).
- **Distribuzione**: diretta, firmata con Developer ID e autenticata da Apple, gratuita, GPL-3.0
  ([ADR 0001](../../docs/adr/0001-direct-distribution-outside-app-store.md)).
- **Versione**: SemVer da 0.1.0, 1.0.0 alla prima versione pubblica, una fonte sola nel progetto
  Xcode letta anche dal nucleo, numero di build separato per gli aggiornamenti (`Versione-01`).

## 2. 🏛️ Architettura

Fonte: [I confini fra nucleo e interfaccia](issues/12-confini-del-nucleo.md).

- **`HaulCore`**, un pacchetto Swift a sé (`Codice-01`), decide tutto (`Nucleo-02`): impostazioni e
  `config.json` di Haul, coda delle raccolte, lancio di gallery-dl e lettura del suo avanzamento,
  aggiornamento di gallery-dl, regole di cartelle e rinomina, accessi, archivio con esporta e
  importa, riconoscimento degli errori.
- **L'app Xcode** mostra lo stato e raccoglie i comandi, senza regole sue. La separazione la
  garantisce il compilatore.
- **`HaulCore` compila anche con Swift per Linux** (`Dove-01`): le funzioni solo di macOS (il
  Portachiavi, la ricerca dei browser, le notifiche) vivono dietro interfacce che le prove
  sostituiscono.
- **Un'estensione a parte** mette Haul nel menu Condividi di sistema (`Ingresso`, ticket 05).

## 3. 🐍 gallery-dl e le sue dipendenze

Fonti: [I confini fra nucleo e interfaccia](issues/12-confini-del-nucleo.md),
[I video e ffmpeg](issues/16-video-e-ffmpeg.md),
[ADR 0003](../../docs/adr/0003-gallery-dl-on-the-macs-python.md).

- **Python del Mac** (`Fonte-05`, `Python-01`): Haul cerca i Python presenti (Homebrew, strumenti
  da riga di comando di Apple) e usa il più recente dalla 3.8 in su; si cambia nella sezione
  gallery-dl delle impostazioni. Senza un Python adatto la configurazione guidata spiega come
  installarlo con Homebrew, e senza non si va avanti.
- **Ambiente di Haul** in `Application Support`: gallery-dl nella variante `video` (con `yt-dlp`,
  `Ytdlp-01`) e `requests`, da PyPI; il Python del sistema non si tocca. Aggiornamento con
  `Controlla ora` e `Aggiorna da solo` (ticket 11).
- **`ffmpeg`** (`Ffmpeg-01`): Haul controlla se c'è; quando manca e serve, mostra il comando di
  Homebrew da copiare.
- **Come si guida** ([Le opzioni di gallery-dl](issues/03-opzioni-di-gallery-dl.md)):
  `gallery-dl --config-ignore -c <config di Haul> <indirizzo>`, cache spostata in Haul,
  `extractor.input: false`; uscita a righe con prefissi propri di Haul (`output.mode` come oggetto,
  `--Print` sugli eventi `after`, `skip`, `error`), righe senza buffer
  (`output.stdout.line_buffering`); codice d'uscita letto come somma di bit; anteprima con `-j`;
  campi per cartelle e rinomina verificati con `-K`; `Ferma` con `SIGINT`, ripresa dai `.part`.
- ⚠️ **Rischi noti**: la documentazione di gallery-dl non è un contratto e a volte non coincide col
  codice; `-u` e `-p` mostrano le password nella lista dei processi (Haul non li usa); le condizioni
  e i formati speciali di un `config.json` importato eseguono codice Python.

## 4. 🧭 La configurazione guidata

Fonte: [La configurazione guidata](issues/09-configurazione-guidata.md), con
[Le ultime decisioni](issues/18-ultime-decisioni.md) per i permessi.

- **Forma** (`Forma-02` del ticket 09): un assistente con la colonna dei passi a sinistra,
  `Indietro` e `Continua` in basso.
- **Due strade**, scelte nel primo passo (`Utente-03`):
  - **Parti da zero**: `Benvenuto`, `Dove salvare`, `Notifiche`, `Pronto`;
  - **Usa la tua configurazione**: `Benvenuto`, `La tua configurazione` (Haul cerca da solo il
    `config.json` di gallery-dl), `Che cosa ho trovato`, `Notifiche`, `Pronto`.
- **`Benvenuto`** controlla il Python; se manca, mostra la guida a Homebrew e ferma la strada.
- **gallery-dl si installa in sottofondo** dal primo passo, con l'avanzamento in fondo alla colonna.
- **`Dove salvare`** propone `~/Downloads/Haul` con `Cambia...` e l'anteprima dell'albero; **crea la
  radice**, con una riga che spiega che macOS chiederà il permesso e perché (`Permessi-01` del
  ticket 18).
- **`Che cosa ho trovato`**, il resoconto dell'importazione: radice tenuta; schema delle
  sottocartelle sostituito da quello di Haul (`Import-01`); accessi spostati nel Portachiavi, col
  consiglio di togliere le password dal file originale (`Import-02`); numero di opzioni importate;
  opzioni sconosciute che restano nella copia di Haul e gallery-dl usa (`Sconosciute-01`). Il file
  originale non si tocca.
- **`Notifiche`** si può saltare; l'avviso a fine raccolta è acceso di serie (`Notifiche-01`).
- **Niente passo degli accessi**: si chiedono al bisogno (`Quando-01` del ticket 08).
- **`Pronto`**: riepilogo e come si comincia; il pulsante finale è `Apri Haul`.
- **Si rifà** dal menu `Haul > Configurazione guidata...`, coi valori attuali (`Riapri-01`).

## 5. 📥 La raccolta, la coda e la finestra principale

Fonti: [Come si avvia e si segue un download](issues/05-come-si-scarica.md),
[La finestra principale](issues/13-finestra-principale.md).

- **Raccolta**: un indirizzo con tutti i file che ne vengono, in una cartella sola; è l'unità della
  coda (`GLOSSARY.md`).
- **Ingresso** (da `Ingresso-01` a `Ingresso-04`): il campo in cima alla finestra, dove `⌘V` incolla e avvia,
  anche più indirizzi uno per riga; il trascinamento di un link sulla finestra o sull'icona nel
  Dock; il menu Condividi; l'indirizzo negli appunti proposto al ritorno su Haul, se gallery-dl lo
  riconosce. Un indirizzo non supportato è rifiutato nel campo e non entra in coda
  (`Indirizzo-01`, ticket 15).
- **Coda** (`Coda-01`): al massimo due raccolte insieme, da 1 a 6 nelle impostazioni; dentro una
  raccolta un file alla volta.
- **Comandi** (`Controlli-01`): `Ferma`, `Riprendi`, `Annulla`, `Mostra nel Finder`,
  `Scarica di nuovo` (solo i file nuovi, `Rilancio-01`), `Mostra registro` (`Registro-01`).
- **Finestra** (`Forma-01`, `Schede-01` del ticket 13): una lista compatta, una colonna di raccolte
  col campo in alto; un selettore a due segmenti al centro della barra, `Download in corso` e
  `Raccolte scaricate`.
- **La riga della raccolta**: sito, proprietario, nome; il file in corso annidato con la sua
  percentuale; i file finiti contati man mano; 'N di M' e la percentuale solo quando il totale è
  noto (`Totale-01`); una striscia di miniature degli ultimi file solo nella raccolta che sta
  scaricando (`Miniature-01`).
- **Stati** (`Stati-01`): ferma in grigio con `Riprendi`; in errore con un segno rosso, la causa e
  il comando che la risolve; coda vuota col campo e una frase d'invito.
- **Raccolte scaricate**: indirizzo, data, numero di file, cartella, esito; restano 7 giorni, da 1
  a 30 (`Durata-01`). Una raccolta con file mancanti va qui, con l'etichetta arancione e
  `Riprova i mancanti` (`Parziale-01`, ticket 15).
- **Fine di una raccolta** (`Fine-01`, `Fine-02`): una notifica col numero dei file, solo se Haul
  non è in primo piano, che apre la cartella; un suono a fine coda, spento di serie.

## 6. 🗂️ Cartelle

Fonte: [Cartelle e sottocartelle dei download](issues/06-cartelle.md),
[ADR 0004](../../docs/adr/0004-fixed-folder-tree.md).

- **Radice** `~/Downloads/Haul` (`Radice-01`), l'unica cosa che si cambia (`Cambio-01`).
- **Albero fisso** `Radice/Sito/Proprietario/Raccolta` (`Schema-01`), con dentro la raccolta
  l'albero che il sito prevede. Haul scrive per ogni sito la sua lista `directory`.
- **Proprietario** (`Proprietario-01`): autore o utente; altrimenti chi ospita la raccolta; senza
  nessuno il livello si toglie.
- **Nome della raccolta**: quello del sito; per un profilo intero la sezione col nome inglese del
  sito (`Profilo-01`); un post singolo va nella sezione del suo profilo (`Singolo-01`).
- **Doppioni** (`Doppioni-01`): si saltano, e a fine raccolta Haul dice quanti c'erano già.
- **Caratteri**: i vietati da Windows si cancellano, `|` diventa `-` (`Vietati-01`); nomi di
  cartella tagliati a 80 caratteri (`Lunghezza-01`).
- **Disco assente** (`Disco-01` del ticket 06): la coda si ferma e riparte quando torna.

## 7. ✏️ Rinomina

Fonte: [La rinomina automatica](issues/07-rinomina.md). Criteri fissi, senza impostazioni
(`Regole-01`), solo per i file nuovi (`Esistenti-01`). In sintesi: `Titolo NN.ext`; senza titolo
l'inizio del testo del post, poi `nomeCartella ###.ext`; un nome in un alfabeto non latino diventa
`nomeCartella ###.ext`; pulizia di flair, emoji, tag, sigle, conteggi; tipografia uniforme e
caratteri vietati cancellati; titoli tagliati a 120 caratteri all'ultima parola intera;
identificativo del post in fondo agli omonimi; schema proprio per NSFWAlbum; estensioni uniformi e
nomi incollati separati. Il dettaglio di ogni regola è nel ticket.

## 8. 🔑 Accessi

Fonte: [L'accesso ai siti che lo chiedono](issues/08-accesso-ai-siti.md).

- **Un `Accedi` per sito** (`Modo-01`), col modo scelto da Haul: OAuth dove gallery-dl lo prevede,
  poi cookie del browser, poi nome utente e password; il successivo come piano B (`PianoB-01`).
- **Al bisogno e nella sezione `Account`** (`Quando-01` del ticket 08), un account per sito
  (`Account-01`); tutti i browser che gallery-dl legge (`Browser-01`).
- **Custodia** (`Custodia-01`): password e token nel Portachiavi, passati a gallery-dl in un file
  temporaneo leggibile solo dall'utente e cancellato dopo; i cookie del browser non si copiano.
- **Permessi di macOS** (`Permessi-01` del ticket 08): una schermata spiega la richiesta prima che
  arrivi, e apre la pagina giusta delle Impostazioni di Sistema.
- **Accesso scaduto** (`Scaduto-01`): pausa con `Accedi di nuovo a <sito>`, poi ripresa.

## 9. ⚠️ Errori e registro

Fonte: [Gli errori e il registro](issues/15-errori-e-registro.md). Il tipo di errore viene dal
codice d'uscita di gallery-dl; il sito cambiato è dedotto.

- **File mancanti** (`Parziale-01`): raccolta finita con 'N file non scaricati' e
  `Riprova i mancanti`.
- **Limite di richieste e verifica anti-robot** (`Attesa-01`, `Tentativi-01`): tentativi automatici
  dopo 1, 5 e 15 minuti, poi errore con `Riprova`; le altre raccolte continuano.
- **Sito cambiato** (`Sito-01`): Haul cerca un gallery-dl nuovo, lo installa e riprova se
  `Aggiorna da solo` è acceso, altrimenti propone `Aggiorna e riprova`.
- **Disco pieno, cartella non scrivibile, permesso negato** (`Disco-01` del ticket 15,
  `Permessi-01` del ticket 18): si ferma tutta la coda, con un avviso in cima alla finestra e
  `Riprendi tutto`, più una notifica; per il permesso, un pulsante che apre Impostazioni di Sistema.
- **Errore generico**: la causa in una riga, `Riprova`, `Mostra registro`.
- **Registro** (`Registro-01`): per raccolta, con `Copia`; dura quanto la raccolta fra le scaricate.

## 10. 🎬 Video e animazioni

Fonte: [I video e ffmpeg](issues/16-video-e-ffmpeg.md). Senza `ffmpeg` la raccolta scarica tutto
quello che può, e i file che lo chiedono diventano file mancanti con la guida (`Senza-01`). Le
animazioni di Pixiv diventano MP4 se c'è `ffmpeg`, altrimenti resta lo zip dei fotogrammi
(`Ugoira-01`). Nessuna voce curata per la qualità dei video (`Video-01`).

## 11. 🖥️ Dock, barra dei menu, avvio e chiusura

Fonte: [Haul nel Dock e nella barra dei menu](issues/14-dock-e-barra-dei-menu.md).

- Sull'icona del Dock il numero delle raccolte in corso e in coda (`Dock-01`, `Conto-01`).
- Nessuna icona nella barra dei menu (`Menu-01`).
- Chiudere la finestra non ferma niente; uscire con raccolte in coda chiede conferma, e al prossimo
  avvio le raccolte riprendono da sole (`Chiusura-01` del ticket 14).
- Haul non si apre mai da solo all'accesso al Mac (`Avvio-02`).
- Un errore a finestra chiusa dà una notifica con la causa e un rimbalzo nel Dock (`Avviso-01`).

## 12. ⚙️ Impostazioni

Fonte: [La finestra delle impostazioni](issues/11-finestra-delle-impostazioni.md). Barra laterale
con ricerca, come Impostazioni di Sistema (`Forma-03` del ticket 11); sei sezioni (`Schede-01` del
ticket 11):

- **Generali**: raccolte insieme, durata delle raccolte scaricate, indirizzo copiato proposto,
  avviso a fine raccolta, suono a fine coda;
- **Download**: la cartella principale, la spiegazione dell'ordine di cartelle e nomi, che cosa
  scaricare (video, dati dei post, data dei file come sul sito);
- **Account**: un accesso per sito con lo stato, `Esci`, `Accedi di nuovo`;
- **gallery-dl**: versione, Python in uso, `Controlla ora`, `Aggiorna da solo`, il garbo verso i
  siti (`Garbo-01`);
- **Archivio**: quanti file Haul ricorda, `Esporta...`, `Importa...` (`Archivio-01`);
- **Avanzate**: il catalogo generato da `configuration.rst`, con filtro per sito, valore di serie e
  segno `Modificata`; descrizioni in inglese (`Avanzate-01`); fuori `base-directory` e `directory`.

## 13. 🗄️ Archivio

L'archivio SQLite di gallery-dl, sul Mac (`Archivio-01`, ticket 05): Haul non tiene una cronologia
propria dei file. `Esporta` salva impostazioni e archivio in un file; `Importa` su un altro Mac
unisce gli archivi senza perdere voci.

## 14. 🎨 Icona

Fonte: [I bozzetti dell'icona](issues/10-icona.md). Un gancio da carico infilato nel buco di
un'immagine sollevata, su piastrella indaco, in livelli per Icon Composer. Il disegno finale è di
Rocco, e i suoi file entrano così come sono; alle misure piccole il segno va semplificato.

## 15. 🚀 Firma, aggiornamenti, pagina

Fonti: [Firma, autenticazione e aggiornamenti di Haul](issues/04-firma-e-aggiornamenti.md),
[Le ultime decisioni](issues/18-ultime-decisioni.md).

- **Rilascio**: un tag avvia su GitHub Actions build, firma Developer ID con Hardened Runtime, DMG
  firmato, notarizzazione, `stapler`, appcast di Sparkle 2 firmato EdDSA; pubblica solo con le prove
  verdi e dopo l'approvazione di Rocco (environment protetto). Nessuna sandbox né eccezione.
- **Solo Rocco**: certificato Developer ID come `.p12`, chiave API Team, chiave EdDSA con copie di
  sicurezza, segreti del repo, attivazione di Pages (l'account Apple Developer c'è già).
- **Pagina di download** (`Pagina-01`, `Quando-01` del ticket 18): GitHub Pages del repo di Haul,
  `roccobot.github.io/Haul/`, accanto all'appcast, dalla 1.0; entra nella mappa del sito dell'hub e
  in RoccoHub. Il `README.md` bilingue c'è già e si aggiorna a ogni tappa.

## 16. 🧪 Prove, collaudo, accessibilità

Fonte: [Le prove e il collaudo](issues/17-prove-e-collaudo.md),
[Le ultime decisioni](issues/18-ultime-decisioni.md).

- **Prove del nucleo** (`Prove-01`): ogni regola ha prove automatiche, con un gallery-dl finto che
  stampa righe registrate; girano nella sessione a ogni modifica.
- **Prove dell'interfaccia** (`ProveUI-01`): i percorsi chiave (incolla, scarica, finisci; ferma,
  riprendi, annulla; errore e riprova), col gallery-dl finto.
- **GitHub Actions** (`Dove-01`): un flusso su un Mac compila e prova tutto a ogni push che tocca il
  codice, mai per il solo testo; Rocco lo approva quando nasce.
- **Nessuna prova sui siti veri** (`Siti-01`).
- **Documento di feedback** (`DF-01`): dalla 0.1.0, con lo stesso codice degli altri DF, in
  RoccoHub lo stesso giorno.
- **Accessibilità** (`Accessibile-02`): quello che danno i controlli di sistema. ⚠️ La riga della
  raccolta e le miniature sono disegnate da Haul: quello che VoiceOver ne legge si guarda nel
  collaudo.

## 17. 🛠️ Ordine della costruzione

1. **Prova tecnica** (`Tecnico-02`): una piccola app usa e getta che trova il Python del Mac,
   installa gallery-dl nell'ambiente di Haul, scarica una raccolta leggendo l'avanzamento, e passa
   firma e autenticazione Apple. Verifica anche: che la richiesta di macOS per le cartelle nomini
   Haul quando scrive gallery-dl; che il processo esterno non firmato da Haul non dia problemi con
   Hardened Runtime; i tempi del flusso di rilascio su Actions. Se una scelta non regge, si torna
   sulla mappa.
2. **`HaulCore`** con le sue prove: configurazione e `config.json`, coda, processo e avanzamento,
   cartelle, rinomina, errori, archivio, accessi.
3. **L'app**: configurazione guidata, finestra principale, impostazioni, Dock e notifiche,
   estensione Condividi.
4. **0.1.0**: prima release installabile e primo documento di feedback; poi le versioni di collaudo
   fino alla **1.0.0**, con la pagina di download.

## 18. 🔍 Da verificare durante la costruzione

Lasciati aperti dai ticket perché si misurano solo sul codice vero:

- la tabella dei campi per sito (proprietario, raccolta, sezioni) per i siti di riferimento, con
  `gallery-dl -K` su un indirizzo vero di ciascuno (ticket 06);
- l'ordine di applicazione delle regole di rinomina, i campi di testo e di flair per sito, una prova
  per ogni regola con titoli veri (ticket 07);
- il permesso che macOS chiede per i cookie di Safari, e il modo d'accesso migliore per ogni sito di
  riferimento (ticket 08);
- come combinare più eventi di `--Print` in un flusso solo distinguibile (ricerca del ticket 03);
- i limiti delle regolazioni delle impostazioni, per esempio la pausa massima (ticket 11);
- i testi definitivi, con `/microcopy-it` e `/microcopy-en`, e la resa in SwiftUI col Liquid Glass.

**Siti di riferimento** (ticket 05): Bunkr, Pixiv, DeviantArt, Reddit, Tumblr, NSFWAlbum, ExHentai,
Coomer, Kemono, Patreon, RedGifs, Boosty, Facebook, Newgrounds, Instagram, X.

## 19. 🚫 Fuori dalla 1.0

Mac App Store, pagamenti, altre piattaforme, un motore di download proprio (sezione `Out of scope`
della [mappa](map.md)); modelli di cartelle e regole di rinomina scelte dall'utente
([ADR 0004](../../docs/adr/0004-fixed-folder-tree.md)); icona nella barra dei menu; avvio
all'accesso; prove sui siti veri; accessibilità oltre i controlli di sistema.
