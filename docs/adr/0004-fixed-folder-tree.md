# Albero delle cartelle fisso

Haul salva ogni raccolta in `Radice/Sito/Proprietario/Raccolta`, sempre uguale, e l'unica cosa che
si cambia è la radice (scelte `Schema-01` e `Cambio-01`, 2026-11-21); `base-directory` e
`directory` di gallery-dl restano fuori anche dalle impostazioni avanzate. gallery-dl permette
modelli liberi per cartelle e nomi, e un lettore della sua documentazione si aspetterebbe di
trovarli; Haul li toglie perché la richiesta di partenza è che sia l'app a decidere le cartelle,
perché gli schemi di serie di gallery-dl cambiano da sito a sito, e perché l'archivio dei file già
scaricati e il salto dei doppioni contano su percorsi stabili. Per la stessa ragione la rinomina ha
criteri fissi, senza impostazioni (`Regole-01`).

## Considered Options

- **Modelli di cartelle scelti da un elenco o scrivibili**: più libertà, ma percorsi che cambiano
  fra una raccolta e l'altra e un `config.json` che Haul non controlla più; scartato.
