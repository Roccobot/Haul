# Le prove e il collaudo

Type: grilling
Status: resolved
Blocked by:

## Question

Come si prova Haul prima di ogni versione? Le prove automatiche del nucleo sono decise in
[I confini fra nucleo e interfaccia](12-confini-del-nucleo.md) (pacchetto `HaulCore` con un
gallery-dl finto). Restano da decidere: se l'interfaccia ha prove automatiche proprie (prove di
interfaccia di Xcode, istantanee delle schermate) o si affida al collaudo; dove girano le prove (sul
Mac di Rocco, su GitHub Actions con macOS, gratuito perché il repo è pubblico) e quando (a ogni push,
solo prima di un rilascio); se c'è una prova periodica contro i siti veri, che si accorga di un sito
cambiato; e com'è fatto il documento di feedback del collaudo di Haul (dove vive, che cosa chiede a
ogni versione, come entra in RoccoHub).

## Answer

Decisa da Rocco il 2026-11-30, in conversazione.

- **Prove dell'interfaccia** (`ProveUI-01`): poche prove automatiche sui percorsi chiave, con lo
  stesso gallery-dl finto del nucleo: un indirizzo incollato entra in coda, scarica e finisce;
  `Ferma`, `Riprendi`, `Annulla`; un errore e `Riprova`. Niente confronto automatico delle
  schermate: l'aspetto si giudica nel collaudo.
- **Dove girano** (`Dove-01`): le prove di `HaulCore` girano nella sessione, a ogni modifica, quindi
  il nucleo compila anche con Swift per Linux e tiene da parte le poche funzioni che esistono solo
  su macOS (il Portachiavi, per esempio) dietro un'interfaccia che le prove sostituiscono. Su GitHub
  Actions, con un Mac, compilazione e tutte le prove a ogni push che tocca il codice, mai per le
  modifiche di solo testo; il repo è pubblico, e Rocco approva il flusso una volta, quando nasce.
  Il flusso di rilascio ([Firma, autenticazione e aggiornamenti di Haul](04-firma-e-aggiornamenti.md))
  pubblica solo con le prove verdi.
- **Siti veri** (`Siti-01`): nessuna prova periodica contro i siti veri; i siti li segue gallery-dl,
  e Haul reagisce a un sito cambiato come deciso in [Gli errori e il registro](15-errori-e-registro.md).
- **Documento di feedback** (`DF-01`): nasce con la prima release installabile, la 0.1.0 dopo la
  prova tecnica, con lo stesso codice degli altri DF (`rules/Roccobot.md` § '🔁 Il giro del
  collaudo'), ed entra nella scheda di Haul in RoccoHub lo stesso giorno.
