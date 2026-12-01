# SPOTLY 2.0 — Documento master

## Scopo
Questo file è l'indice centrale del progetto Spotly 2.0. Le fonti storiche originali restano conservate integralmente e non devono essere modificate durante il consolidamento.

## Fonti originali
1. [chat-t.txt](./chat-t.txt) — documento storico principale.
2. [chat-t.txt 1](./chat-t.txt%201) — documento storico complementare.

Le fonti originali prevalgono in caso di dubbio. Le sintesi non devono cancellare dettagli, condizioni, eccezioni o decisioni più recenti presenti nelle conversazioni.

## Documenti operativi
- [Stato dell'applicazione](./SPOTLY_APP_STATUS.md): funzioni presenti nella demo, funzioni mancanti, test e prossime attività.
- [Sicurezza e protezioni](./SPOTLY_SECURITY.md): requisiti di protezione, stato di implementazione, verifiche e valutazione preliminare.

## Come leggere le informazioni
Ogni requisito deve essere classificato in modo esplicito:
- **APPROVATO**: decisione concordata.
- **PROPOSTA**: idea da valutare, non ancora approvata.
- **DA DEFINIRE**: mancano dettagli o una decisione finale.
- **IMPLEMENTATO**: presente nel codice.
- **TESTATO**: verificato con test adeguati.
- **NON IMPLEMENTATO**: requisito ancora da realizzare.

Approvato non significa implementato; implementato non significa testato.

## Principi di consolidamento
1. Non eliminare requisiti presenti nelle fonti originali.
2. In caso di conflitto, ricostruire la sequenza temporale e identificare la decisione più recente effettivamente approvata.
3. Non trasformare ipotesi o proposte in decisioni.
4. Registrare eccezioni, limiti, condizioni e responsabilità.
5. Collegare ogni requisito a file, test e prova verificabile.
6. La demo resta separata dalla produzione e utilizza esclusivamente dati sintetici.

## Stato del consolidamento
Questo documento è un indice organizzativo, non una trascrizione integrale né una certificazione che ogni singolo requisito dei file storici sia già stato estratto. La matrice completa di tracciabilità va costruita confrontando sistematicamente le due fonti originali.
