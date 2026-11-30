# Le prove e il collaudo

Type: grilling
Status: claimed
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
