# Gli errori e il registro

Type: grilling
Status: resolved
Blocked by:

## Question

Come mostra Haul a chi non conosce gallery-dl gli errori diversi dall'accesso scaduto, già deciso
in [L'accesso ai siti che lo chiedono](08-accesso-ai-siti.md)? La resa di una raccolta in errore
nella finestra è decisa in [La finestra principale](13-finestra-principale.md), e la notifica a
finestra chiusa in [Haul nel Dock e nella barra dei menu](14-dock-e-barra-dei-menu.md). Restano da
decidere: quali famiglie di errore Haul distingue (indirizzo non supportato, sito cambiato e
gallery-dl da aggiornare, limite di richieste del sito, singoli file non scaricabili dentro una
raccolta riuscita, disco pieno o cartella non scrivibile), con quale frase e quale comando ciascuna;
se Haul riprova da sé dopo un limite di richieste e dopo quanto; se un aggiornamento di gallery-dl
parte da solo quando un sito risulta cambiato; e se e dove si legge il registro tecnico di
gallery-dl (per chi lo conosce, e da allegare a una segnalazione).

## Answer

Decisa da Rocco il 2026-11-30, in conversazione. Haul riconosce il tipo di errore dal codice
d'uscita di gallery-dl, che somma un bit per tipo (indirizzo non supportato, accesso, verifica
anti-robot, file non scaricati, rete o disco, generico: tabella in
[le opzioni di gallery-dl](../research/opzioni-di-gallery-dl.md), § 'I codici d'uscita'). Il sito
cambiato non ha un bit suo: Haul lo deduce da un'estrazione che non riesce più su un sito
supportato.

- **File mancanti** (`Parziale-01`): una raccolta finita con alcuni file non scaricati va fra le
  `Raccolte scaricate` con un'etichetta arancione 'N file non scaricati' e il comando `Riprova i
  mancanti`; non è in errore.
- **Limite di richieste e verifica anti-robot** (`Attesa-01`, `Tentativi-01`): la raccolta si ferma
  dicendo che il sito chiede una pausa e fra quanto riprova; tre tentativi automatici dopo 1, 5 e
  15 minuti, poi errore con `Riprova`. Le altre raccolte continuano.
- **Sito cambiato** (`Sito-01`): Haul controlla se c'è un gallery-dl nuovo; con `Aggiorna da solo`
  acceso lo installa e riprova la raccolta, spento propone `Aggiorna e riprova`. Senza una versione
  nuova, dice che il sito è cambiato e gallery-dl non lo legge ancora.
- **Disco pieno o cartella non scrivibile** (`Disco-01`): si ferma tutta la coda, con un avviso in
  cima alla finestra, la causa e `Riprendi tutto`, più una notifica; come per il disco che manca,
  deciso in [Cartelle e sottocartelle dei download](06-cartelle.md).
- **Indirizzo non supportato** (`Indirizzo-01`): Haul lo controlla prima della coda; il campo dice
  che gallery-dl non supporta il sito, e la raccolta non entra in coda.
- **Errore generico**: la causa in una riga, `Riprova` e `Mostra registro`.
- **Il registro** (`Registro-01`): `Mostra registro` nel menu di ogni raccolta apre il testo di
  gallery-dl di quella raccolta, col tasto `Copia` per una segnalazione; il registro dura quanto la
  raccolta fra le scaricate (7 giorni di serie). Non c'è una finestra di registro unica.
- I testi esatti si scrivono con `/microcopy-it` e `/microcopy-en` durante la costruzione.
