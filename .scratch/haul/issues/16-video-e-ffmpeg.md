# I video e ffmpeg

Type: grilling
Status: resolved
Blocked by:

## Question

Come tratta Haul i video? `yt-dlp` arriva da PyPI insieme a gallery-dl, mentre `ffmpeg`, che serve a
unire audio e video separati e a convertire alcuni formati (per esempio i GIF animati di certi
siti), non ha un eseguibile ufficiale per macOS. Da decidere: se Haul installa `yt-dlp` di serie;
come procura `ffmpeg` (guida a Homebrew come per Python, deciso in
[I confini fra nucleo e interfaccia](12-confini-del-nucleo.md), oppure un'altra fonte, oppure
niente); che cosa succede a una raccolta che chiede `ffmpeg` quando manca (file mancanti, errore, o
avviso prima di cominciare); e se le impostazioni hanno una voce per i video (qualità, formato).

## Answer

Decisa da Rocco il 2026-11-30, in conversazione. Fatti letti in gallery-dl 1.32.21: `yt-dlp` è la
dipendenza facoltativa `video` di `setup.py`; `ffmpeg` serve a convertire le animazioni di Pixiv
(`ugoira`), a convertire alcuni audio (per esempio `extractor.webtoons.bgm`) e, tramite `yt-dlp`, a
unire audio e video separati; senza conversione un'`ugoira` arriva comunque come `.zip` di
fotogrammi JPEG (`extractor.pixiv.ugoira`, `docs/configuration.rst`).

- **`yt-dlp`** (`Ytdlp-01`): installato di serie con gallery-dl, nella variante `video`, e aggiornato
  insieme a lui.
- **`ffmpeg`** (`Ffmpeg-01`): Haul non lo scarica. Controlla se c'è, e quando manca e serve mostra
  la guida a Homebrew col comando da copiare, come per Python
  ([I confini fra nucleo e interfaccia](12-confini-del-nucleo.md)); non è un passo della
  configurazione guidata.
- **Senza `ffmpeg`** (`Senza-01`): la raccolta scarica tutto quello che può; un file che non si può
  avere senza `ffmpeg` diventa un file mancante con la nota che serve `ffmpeg` e la guida, poi
  `Riprova i mancanti` ([Gli errori e il registro](15-errori-e-registro.md)).
- **Animazioni di Pixiv** (`Ugoira-01`): con `ffmpeg` diventano video MP4 e lo zip si toglie; senza,
  resta lo zip, che non conta come file mancante, e Haul dice una volta sola che con `ffmpeg`
  diventerebbero video.
- **Impostazioni** (`Video-01`): nessuna voce curata per i video; Haul scarica la qualità migliore
  disponibile, e le opzioni di `yt-dlp` restano nelle Impostazioni avanzate.
