# Haul

**English** · [Italiano](#italiano)

A native macOS app for [gallery-dl](https://github.com/mikf/gallery-dl), the command-line tool
that downloads images and galleries from hundreds of websites.

## Status

Haul is being designed: there is no app to download yet. The design decisions live in
[`.scratch/haul/map.md`](.scratch/haul/map.md), and the build starts once the specification for
version 1.0 is complete.

## What Haul will do

- A guided setup on first launch, starting from scratch or from an existing gallery-dl
  `config.json`.
- Settings in a window instead of a JSON file, with every gallery-dl option available in an
  advanced section.
- Folders decided by the app: each download goes under a single root folder, sorted by site and
  owner.
- Automatic renaming of the downloaded files, with fixed rules.
- gallery-dl installed and kept up to date by the app, using the Python already on your Mac.
- A native macOS 27.2 interface, in English and Italian, following the system theme and accent
  colour.

## Requirements

macOS 27.2 or later.

## Licence

Haul will be released as free software under the GNU General Public License v3.0.

---

## Italiano

[English](#haul) · **Italiano**

Un'app nativa per macOS per [gallery-dl](https://github.com/mikf/gallery-dl), il programma a riga
di comando che scarica immagini e gallerie da centinaia di siti.

### A che punto è

Haul è in fase di progetto: non c'è ancora un'app da scaricare. Le decisioni di progetto sono in
[`.scratch/haul/map.md`](.scratch/haul/map.md), e la costruzione comincia quando la specifica della
versione 1.0 è completa.

### Che cosa farà

- Una configurazione guidata al primo avvio, da zero o partendo da un `config.json` di gallery-dl
  che hai già.
- Le impostazioni in una finestra al posto di un file JSON, con tutte le opzioni di gallery-dl in
  una sezione avanzata.
- Cartelle decise dall'app: ogni download va sotto un'unica cartella principale, divisa per sito e
  proprietario.
- La rinomina automatica dei file scaricati, con regole fisse.
- gallery-dl installato e aggiornato dall'app, con il Python che c'è già sul tuo Mac.
- Un'interfaccia nativa di macOS 27.2, in italiano e in inglese, che segue tema e colore d'accento
  del sistema.

### Requisiti

macOS 27.2 o successivo.

### Licenza

Haul sarà software libero, con licenza GNU General Public License v3.0.
