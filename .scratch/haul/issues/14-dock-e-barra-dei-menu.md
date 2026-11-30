# Haul nel Dock e nella barra dei menu

Type: grilling
Status: resolved
Blocked by:

## Question

Quanto resta visibile Haul mentre lavora? Con la finestra principale decisa in
[La finestra principale](13-finestra-principale.md) e la notifica di fine raccolta decisa in
[Come si avvia e si segue un download](05-come-si-scarica.md), restano da decidere: se l'icona nel
Dock mostra l'avanzamento o il numero di raccolte in corso, se c'è un'icona nella barra dei menu e
che cosa contiene, che cosa succede chiudendo la finestra con la coda piena (Haul continua a
scaricare, chiede, si ferma), e se Haul si apre da sé all'accesso al Mac.

## Answer

Decisa da Rocco il 2026-11-30, in conversazione.

- **Il Dock** (`Dock-01`, `Conto-01`): l'icona mostra un pallino col numero delle raccolte che
  stanno scaricando o aspettano in coda; le ferme e quelle in errore non contano, e senza lavoro il
  pallino sparisce. Niente barra di avanzamento sull'icona, perché il totale spesso non è noto.
- **La barra dei menu** (`Menu-01`): Haul non ha un'icona lassù; vive nella finestra e nel Dock.
- **Chiusura e uscita** (`Chiusura-01`): chiudere la finestra non ferma niente, Haul resta nel Dock
  e scarica, e un clic sull'icona riapre la finestra. Uscire con le raccolte in coda chiede
  conferma; al prossimo avvio le raccolte riprendono da sole da dove erano.
- **Avvio all'accesso** (`Avvio-02`): mai. Haul si apre solo quando lo apre l'utente, e non ha un
  interruttore per l'avvio all'accesso.
- **Un errore a finestra chiusa** (`Avviso-01`): una notifica di macOS con la causa, come quella di
  fine raccolta, e l'icona del Dock rimbalza una volta; il clic sulla notifica apre la finestra
  sulla raccolta.
