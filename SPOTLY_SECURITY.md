# SPOTLY 2.0 — Sicurezza e protezioni

## Scopo e criterio
Questo documento raccoglie le principali protezioni emerse dal progetto. I requisiti devono essere confrontati con le fonti storiche prima di essere dichiarati definitivi. Una protezione descritta o mostrata nell'interfaccia non è automaticamente implementata.

Legenda:
- 🟢 presente e verificata: solo con prova tecnica adeguata.
- 🟡 progettata/documentata o parzialmente simulata.
- 🔴 da implementare o verificare.

## 1. Account e accessi
- 🔴 Account individuali, autenticazione robusta e recupero identità.
- 🔴 MFA per Control Center e verifica rafforzata per operazioni sensibili.
- 🔴 Gestione dispositivi e limite storico indicato di 5 dispositivi per account: da confermare sulla fonte e formalizzare.
- 🔴 Revoca immediata delle sessioni lato server.
- 🔴 Rilevamento accessi anomali e notifiche.
- 🔴 Protezione dai tentativi ripetuti: soglie e pause progressive da ricontrollare nel testo storico.
- 🔴 Permessi granulari verificati lato server; nessuna credenziale condivisa.

## 2. Isolamento e dati
- 🔴 Isolamento multi-tenant effettivo e test contro accessi incrociati.
- 🔴 RLS e controlli server-side su ogni risorsa.
- 🔴 Separazione tra attività, sedi, ruoli e clienti.
- 🔴 Controllo degli accessi amministrativi e tecnici con motivazione e audit.
- 🔴 Cifratura in transito e a riposo, gestione e rotazione delle chiavi.
- 🔴 Retention per categoria di dato, esportazione e cancellazione verificabile.

## 3. Appuntamenti e concorrenza
- 🟡 La demo controlla localmente alcune sovrapposizioni; non è una garanzia server-side.
- 🔴 Prenotazioni simultanee atomiche e prevenzione doppie prenotazioni.
- 🔴 Idempotenza e gestione degli esiti incerti; non ripetere operazioni alla cieca.
- 🔴 Gestione completa di durate, pause, risorse, assenze e fusi orari.
- 🔴 Regole speciali vicino all'appuntamento, incluse le modifiche negli ultimi 15 minuti: ricostruire condizioni ed eccezioni esatte dalle fonti originali.
- 🔴 Audit delle modifiche e notifiche coerenti.

## 4. QR, posizione e Radar Live
- 🔴 QR senza password, PIN o dati personali incorporati.
- 🔴 Token temporanei, nonce, firma e protezione dal replay.
- 🔴 QR non sufficiente da solo per autenticare un account.
- 🔴 Modalità GPS, QR firmato e ibrida, con minimizzazione della posizione.
- 🔴 Verifica dei nuovi dispositivi e possibilità di revoca da remoto.
- 🔴 Controlli server-side contro accessi a dati di altri clienti tramite modifica degli identificativi.

## 5. SPOT AI e automazioni
- 🟡 Il repository contiene un contratto comportamentale AI; non equivale a un'integrazione funzionante.
- 🔴 Il modello propone; il backend autorizza e valida; le azioni sensibili richiedono conferma.
- 🔴 Nessun aggiramento dei permessi tramite chat, voce o automazioni.
- 🔴 Chiavi API solo lato server, mai nel browser o nel repository.
- 🔴 Limiti di spesa e monitoraggio dei consumi per attività/piano.
- 🔴 Protezione da prompt injection e validazione degli input/output.
- 🔴 Escalation umana nei casi incerti o controversi.
- 🔴 Memoria e preferenze controllabili dall'utente; minimizzazione dei dati inviati ai provider.
- 🔴 Il core deve continuare a funzionare anche senza AI.

## 6. Pagamenti e Acconto Protetto
- 🔴 Provider esterno; Spotly non custodisce fondi né dati completi delle carte.
- 🔴 Verifica crittografica dei webhook e idempotenza.
- 🔴 Nessun doppio addebito in caso di timeout o esito incerto.
- 🔴 Nessun accredito/rimborso considerato riuscito senza conferma verificata.
- 🔴 Nessuna operazione senza autorizzazione valida.
- 🔴 Disattivazione della funzione se il provider non soddisfa i requisiti.

## 7. Segnalazioni e prove
- 🟡 Sono documentati principi di storico, accesso pertinente e nessun verdetto automatico dell'AI.
- 🔴 Link personali temporanei e monouso, con procedura sicura per accessi successivi.
- 🔴 Integrità e tracciabilità delle prove; nessuna modifica arbitraria per occultare una controversia.
- 🔴 Verifica dell'identità prima di consegnare documenti.
- 🔴 Il silenzio del cliente non equivale ad accettazione o chiusura automatica.
- 🔴 Escalation umana e conservazione secondo regole definite.

## 8. Privacy
- 🟡 È presente una bozza informativa per la demo; non è una validazione legale né un Privacy Center operativo.
- 🔴 Consensi separati, facoltativi quando richiesto, revocabili e registrati.
- 🔴 Minimizzazione, finalità e tempi di conservazione definiti.
- 🔴 Cancellazioni propagate secondo procedure documentate, anche dopo ripristino backup.
- 🔴 Contratti e verifica dei fornitori/sub-responsabili.
- 🔴 Procedure per diritti degli interessati e incidenti.
- 🔴 Dati personali non usati automaticamente per addestrare modelli AI.
- 🔴 DPIA e revisione legale ove necessarie.

## 9. Backup e continuità
- 🔴 Backup cifrati, separati e con accessi limitati.
- 🔴 Test periodici di ripristino e verifica dell'integrità.
- 🔴 Ripristino che rispetti cancellazioni e revoche già registrate.
- 🔴 Procedure per interruzioni, operazioni sospese e ripresa controllata.
- 🟡 Obiettivi storici indicati: RPO 15 minuti e RTO 4 ore; da confermare come target approvati e poi dimostrare con test.

## 10. Control Center e incidenti
- 🔴 MFA e account individuali.
- 🔴 Accesso amministrativo motivato, limitato e registrato.
- 🔴 Audit append-only o con protezioni contro alterazioni, con verifica indipendente.
- 🔴 Monitoraggio anomalie, allarmi e procedure di risposta agli incidenti.
- 🔴 Interruttori di emergenza per sospendere funzioni rischiose.
- 🟡 Guardian AI è un concetto di monitoraggio: non sostituisce controlli tecnici e revisione umana.

## Valutazione preliminare su 1.000
La valutazione seguente è una stima documentale prudenziale, non un audit, penetration test o certificazione. Deve essere ricalcolata quando si verificano codice, backend, configurazioni e prove.

| Area | Punti |
|---|---:|
| Autenticazione e sessioni | 0/150 |
| Isolamento tenant e autorizzazioni | 0/180 |
| Privacy e protezione dati | 25/150 |
| Integrità delle operazioni | 20/150 |
| Segreti, pagamenti e AI | 35/100 |
| Backup e ripristino | 0/100 |
| Audit e incident response | 10/80 |
| Test e verifiche | 25/90 |
| **Totale preliminare** | **115/1.000** |

**Interpretazione:** il punteggio misura la preparazione alla gestione di dati reali. La demo riduce l'esposizione perché usa dati sintetici e non effettua pagamenti o invii reali; questo non rende Spotly pronto per la produzione.

## Regola per aumentare il punteggio
Attribuire punti soltanto quando esistono:
1. requisito approvato e criterio di accettazione;
2. implementazione nel punto corretto (in particolare lato server);
3. test positivo e negativo;
4. prova registrata e ripetibile;
5. verifica di regressione e, per le aree critiche, revisione indipendente.

Nessuna protezione deve essere dichiarata attiva se è soltanto descritta, simulata o presente in una schermata.
