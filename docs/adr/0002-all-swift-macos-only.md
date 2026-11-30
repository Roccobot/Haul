# Tutto in Swift, solo macOS

Haul è scritto tutto in Swift: il nucleo è il pacchetto `HaulCore`, l'interfaccia è in SwiftUI e
AppKit (scelta `Linguaggio-01`, 2026-11-30). La proposta di partenza era un nucleo in Rust, legato
all'interfaccia con UniFFI, per poterlo riusare su altre piattaforme; Rocco prova solo sul Mac e
Haul resta un'app per macOS, quindi il ponte fra due linguaggi era un costo senza un ritorno. La
separazione fra nucleo e interfaccia resta, garantita dal compilatore: l'app usa `HaulCore`, che si
compila e si prova senza di lei.

## Considered Options

- **Nucleo in Rust con UniFFI**: riusabile fuori da macOS, ma con un XCFramework da costruire, due
  catene di strumenti e un ponte da provare; scartato.

## Consequences

- `HaulCore` compila anche con Swift per Linux, così le sue prove girano nella sessione cloud
  (`Dove-01`, ticket 'Le prove e il collaudo'): le funzioni che esistono solo su macOS, come il
  Portachiavi, vivono dietro un'interfaccia che le prove sostituiscono.
