# SPOTLY 2.0 — Registro sicurezza e protezioni

**Stato generale:** requisiti progettati/documentati; la maggior parte delle protezioni non è ancora implementata nel backend. La demo usa dati sintetici e non gestisce account, pagamenti o messaggi reali.

Legenda: 🟢 implementato e verificato; 🟡 deciso/documentato o simulato; 🔴 da implementare o collaudare. Nessuna protezione è 🟢 solo perché descritta in questo file.

## 1. Autenticazione, PIN e sessioni
- 🟡 Decisione: fino a 5 dispositivi collegati contemporaneamente per account; l'utente può visualizzarli e scollegarli singolarmente.
- 🟡 Il cliente sceglie un PIN personale di 5 cifre, lo conferma al primo inserimento e può salvare l'accesso sul dispositivo. PIN ovvi (12345, 00000, sequenze semplici) non ammessi.
- 🟡 Il PIN non basta da solo a identificare il cliente: è associato a un identificativo/prenotazione o dispositivo già verificato. Il QR porta al portale, ma non contiene PIN o dati personali e non aggira l'autenticazione.
- 🟡 Massimo 3 tentativi errati per accessi e operazioni di verifica protette. Blocco progressivo storico: 30 secondi, poi 2 minuti, 10 minuti e 30 minuti in caso di tentativi ripetuti.
- 🟡 Il controllo tentativi è globale e lato server, non soltanto sul dispositivo; limita attacchi automatici anche distribuiti. Non blocca un normale modulo per un errore di battitura in un campo non sensibile.
- 🟡 Password dimenticata e PIN dimenticato tramite email verificata: link personale, temporaneo e monouso; mai inviare PIN/password in chiaro; invalidare i vecchi codici, registrare il recupero e avvisare il proprietario.
- 🔴 MFA per Control Center, autenticazione effettiva, sessioni protette, revoca immediata lato server, rilevamento anomalie e avvisi.
- 🔴 Registro accessi recenti, gestione dispositivi smarriti, invalidazione server-side e protezione da sessioni simultanee sospette.
- 🔴 La procedura deve impedire enumerazione di codici, brute force, credential stuffing e aggiramento cambiando IP/dispositivo.

## 2. Collaboratori e autorizzazioni
- 🟡 Il proprietario autorizza il primo accesso del collaboratore dopo invito e verifica identità; se rifiuta, accesso bloccato.
- 🟡 Nuovo dispositivo o comportamento sospetto: verifica aggiuntiva/approvazione. Non richiedere approvazione del proprietario a ogni accesso ordinario.
- 🟡 Revoca o sospensione: accesso all'attività revocato subito, sessioni relative invalidate; possibile riattivazione soltanto dal proprietario. L'account globale del collaboratore resta valido se lavora per altre aziende.
- 🟡 Permessi granulari per ogni funzione e sede: visualizzazione, operatività e amministrazione. Collaboratore può essere assegnato a una o più sedi con permessi diversi.
- 🟡 Il proprietario riceve una notifica quando assegna, cambia o revoca permessi; il collaboratore vede soltanto i dettagli delle autorizzazioni che lo riguardano.
- 🔴 Autorizzazioni verificate lato server, non soltanto nascoste nell'interfaccia. Nessun collaboratore può modificare i propri permessi, accedere ai pagamenti Spotly o dati fiscali senza necessità, né leggere dati di altre aziende.
- 🔴 Ogni operazione importante richiede un livello di approvazione adeguato e registra responsabile, data/ora, esito e motivazione.

## 3. Isolamento aziende, sedi e database
- 🟡 Requisito approvato: separazione rigorosa tra aziende, agenzie White Label e clienti.
- 🟡 Le sedi della stessa azienda possono condividere il profilo cliente secondo le regole previste; i dati operativi, staff, configurazioni e QR restano distinti per sede. Attività indipendenti e agenzie non condividono dati.
- 🔴 Database con identificativi tenant/sede coerenti e RLS deny-by-default su tutte le tabelle; verifiche per ogni operazione e ruolo.
- 🔴 Nessuna policy permissiva generalizzata, nessuna lettura pubblica di dati privati, nessuna enumerazione dei codici cliente.
- 🔴 Operazioni sensibili tramite endpoint server/Edge Functions/RPC sicure; segreti e chiavi service-role solo lato server.
- 🔴 Test automatici anti-leak cross-tenant e cross-agency, inclusi tentativi con ID modificati e utenti sospesi.
- 🔴 Separazione logica tra dati pubblici (es. orari/listino) e dati riservati (clienti, appuntamenti, pagamenti, documenti).

## 4. Agenda, risorse e concorrenza
- 🟡 La demo effettua controlli locali di sovrapposizione e disponibilità, ma non garantisce la correttezza sotto concorrenza.
- 🟡 La regola di disponibilità considera preparazione, servizio, pulizia/riordino, pause e intervallo totale occupato.
- 🟡 Risorse obbligatorie: collaboratori, stanze, spazi, macchinari e attrezzature. Se manca una risorsa necessaria, la prenotazione non è confermabile.
- 🟡 Server time e blocco atomico: due richieste simultanee per la stessa risorsa/slot non devono entrambe essere confermate.
- 🔴 Transazioni DB, vincoli, controlli concorrenza e idempotenza; protezione anche per prenotazioni manuali, lista d'attesa, acconti e modifiche concorrenti.
- 🔴 Se il database non risponde, non confermare prenotazione, pagamento o modifica; se l'esito è incerto, verificare lo stato prima di ripetere l'operazione.
- 🟡 Cambio giorno/orario richiede accettazione cliente; cambio servizio richiede accettazione se cambiano prezzo/durata/condizioni; il silenzio non equivale a consenso.
- 🟡 Ultimi 15 minuti: cambio collaboratore ammesso con disponibilità e notifica; cambio giorno/orario/servizio bloccato salvo eccezione autorizzata dal proprietario, motivata, registrata e comunicata.
- 🟡 Emergenze: collaboratore delegato deve descrivere un motivo specifico; avviso immediato a cliente e proprietario; possibile proposta di sostituto, ma il proprietario decide e il cliente accetta. Nessuna cancellazione o riassegnazione automatica.
- 🟡 Control Center può intervenire in emergenza solo tramite amministratori espressamente autorizzati, con accesso limitato, motivazione e audit; non può cambiare arbitrariamente prezzo, servizio o orario.

## 5. Lista d'attesa
- 🟡 Distinguere due timer: 10 minuti per completare una prenotazione temporaneamente riservata; 30 minuti standard configurabili per rispondere a una proposta, ridotti quando lo slot è imminente.
- 🟡 Gli altri vedono “posto temporaneamente riservato”, senza nome o recapiti di chi ha acquisito la precedenza.
- 🟡 Scaduto il tempo, il link diventa inutilizzabile, Spotly ricontrolla lo slot e passa al cliente successivo solo se ancora disponibile.
- 🟡 Richiesta con scadenza scelta dal cliente, massimo storico 30 giorni; promemoria 24 ore prima o un'ora prima se più vicino; possibilità di uscire in qualsiasi momento.
- 🔴 Blocco effettivo server-side, token monouso, scadenze e processi concorrenti sicuri; notifiche tracciate. Nessun dato personale esposto agli altri clienti.

## 6. Accesso QR e Radar Live
- 🟡 QR Customer apre il portale ma non incorpora PIN, credenziali o dati personali; richiede autenticazione salvo sessione già verificata e valida.
- 🟡 Radar Live: tre modalità progettate — GPS, QR firmato per tavolo e ibrida. Raggio GPS di riferimento 80 metri; GPS non è l'unico sistema di autorizzazione.
- 🔴 QR firmati e specifici per risorsa/tavolo, token temporanei, nonce, scadenza, revoca e difesa dal replay/fotografia/riuso.
- 🔴 GPS richiesto solo quando necessario, verifica server-side, anti-spam e rate limiting; alternativa QR se GPS impreciso, negato o non disponibile.
- 🔴 Test che dimostrino che il QR non concede accesso ai dati di altri tavoli, clienti o attività.

## 7. No-show, segnalazioni e prove
- 🟡 Soglia predefinita 3 no-show verificati negli ultimi 6 mesi, modificabile dal proprietario; cancellazioni e imprevisti comunicati non contano.
- 🟡 Al raggiungimento: avviso al proprietario e storico; nessuna penalità, blocco o acconto automatico.
- 🟡 Se il proprietario attiva acconto per no-show ripetuti: percentuale unica per tutti, predefinita 20%, minimo 5%, massimo 30%, soltanto per prenotazioni future.
- 🟡 Una segnalazione attiva per appuntamento; dopo la chiusura periodo di attesa 30 giorni per duplicati, senza limitare diritti legali o casi urgenti.
- 🟡 Link iniziale personale e monouso; link successivi temporanei separati. Scanner email non devono consumare il link prima dell'uso reale.
- 🟡 Prove accessibili soltanto a proprietario e ruoli autorizzati, con accesso registrato. AI può segnalare incongruenze ma non certifica autenticità e non decide chi ha ragione.
- 🟡 Una sola notifica di richiamo dopo 24 ore per pratica ancora da gestire; nessuna chiusura automatica. Il silenzio del cliente non è accettazione.
- 🔴 Archivio protetto, collegamenti download temporanei, audit degli accessi e procedura di revisione umana/escalation.

## 8. Pagamenti, acconti e rischio di duplicazione
- 🟡 Acconti ordinari: minimo 5 €, massimo 50% del prezzo del servizio; importo fisso o percentuale, visibile e accettato prima del pagamento.
- 🟡 Acconto per no-show ripetuti ha regola distinta: 5–30%, predefinito 20%, decisione esplicita del proprietario.
- 🟡 Pagamenti/rimborsi tramite provider esterni. Spotly non custodisce fondi né conserva numero completo carta, CVV, PIN o credenziali bancarie.
- 🔴 Verifica server-side dei webhook, firma, idempotency key, riconciliazione e registro stati. Conservare solo importo, valuta, data, stato, ID transazione provider e rimborsi.
- 🔴 Se l'esito è incerto, non ripetere il pagamento, non accreditare ricariche e non avviare un secondo provider finché il primo non è verificato.
- 🔴 Se il provider non può essere interrogato, mantenere stato “in verifica” e bloccare l'azione duplicante.
- 🟡 Acconto Protetto disattivato se nessun provider supera le verifiche legali/tecniche; MangoPay candidato storico, Adyen alternativa; Stripe Connect candidato storico per pagamenti ordinari. Nessuna integrazione è attiva.
- 🔴 Gestione contestazioni e fascicolo documentale collegato a prenotazione, pagamento, comunicazioni e prove.
- 🟡 I riepiloghi amministrativi Spotly non sono fatture fiscali. Nessuna emissione di fatture elettroniche nella prima versione.

## 9. FairTime
- 🟡 Formula matematica identica in Standard e AI: C = P × Q × min(R,D) / D.
- 🟡 La soglia configurata è un interruttore; superata, si conta tutto il ritardo imputabile, non solo i minuti oltre soglia. Il conteggio parte dall'arrivo effettivo del cliente se tardivo e termina all'inizio effettivo del servizio.
- 🟡 Ritardo conteggiato massimo pari alla durata prevista; arrotondamento uniforme ai centesimi.
- 🟡 AI spiega il calcolo e segnala circostanze/incongruenze, ma non altera l'importo, non giudica automaticamente e non rimborsa.
- 🟡 Cliente vede orari, ritardo, prezzo, importo e motivazione; può contestare.
- 🔴 Parametri Q e limiti commerciali finali da definire/validare; percentuale del 50% negli esempi è illustrativa, non tariffa approvata.
- 🔴 Test della formula, arrotondamenti, casi limite, ritardi imputabili/non imputabili, cliente in ritardo, contestazioni e approvazioni.

## 10. SPOT AI e protezione AI
- 🟡 Regola fondamentale: modello interpreta, analizza e propone; il backend Spotly verifica identità, permessi, regole e dati; l'utente conferma azioni sensibili; solo il motore autorizzato esegue.
- 🟡 Il core deve funzionare anche senza AI. Le istruzioni AI nel repository demo sono documentazione e non un'integrazione attiva.
- 🔴 API key solo in backend/secret manager; mai browser, GitHub o chat.
- 🟡 Dati minimizzati: per impostazione predefinita l'AI riceve dati aziendali aggregati/pseudonimi, non nomi, email, telefoni o identificativi dei clienti.
- 🟡 Prima di ogni richiesta AI: verifica tenant, permessi, finalità e base giuridica; minimizza; se non autorizzato blocca; verifica la risposta prima di restituirla.
- 🟡 Nessuna memoria generale condivisa tra aziende. Dati, documenti, conversazioni e contesti sempre separati per tenant.
- 🟡 Conversazioni non salvate per default; utente decide; secondo avviso per conversazioni importanti ma senza costringerlo. Raccolte private, aziendali o amministrative con visibilità esplicita.
- 🟡 Nessun addestramento automatico sui dati personali o conversazioni.
- 🔴 Budget AI, limiti di spesa, soglie/alert e interruttore di sospensione; nessuna spesa automatica oltre credito/autorizzazione.
- 🔴 Protezione prompt injection, validazione input/output, audit delle azioni e test di isolamento AI.
- 🟡 Credito AI storico: 5 € mensili inclusi, accumulo massimo 15 €, credito extra non scadente, prima consumo credito incluso; ricariche senza rinnovo automatico. Importi/commissioni/condizioni vanno rivisti prima del listino.

## 11. Guardian AI e Risk First
- 🟡 Guardian AI è approvato come componente interno centrale, deve monitorare anche Spotly, non soltanto le attività.
- 🟡 Aree: accessi sospetti, database/integrità, moduli, pagamenti, AI/costi, multi-sede, privacy, notifiche, backup e prestazioni.
- 🟡 Usa dati tecnici minimizzati e identificativi interni; nessun accesso indiscriminato a dati personali.
- 🟡 Lavora con controlli tecnici deterministici, controlli programmati/manuali e analisi AI; controlli fondamentali non disattivabili.
- 🟡 Può segnalare, classificare, avvisare e seguire correzioni; AI non modifica autonomamente database, codice, permessi o pagamenti. Controlli fondamentali funzionano anche senza AI.
- 🔴 Implementazione, monitoraggio, dashboard, alert, evidenze, procedure e test indipendenti.
- 🟡 Risk First: ogni modulo valuta utilità, rischio tecnico, legale, economico, responsabilità Spotly/attività, misure, assicurazioni e parere professionale. Se il rischio residuo è troppo alto, funzione limitata o non lanciata.
- 🟡 Nessun prodotto può garantire responsabilità zero. Valutare struttura societaria, contratti, assicurazione cyber/RC, consulenza legale/fiscale, audit e riserva economica; SRL e polizze non azzerano ogni responsabilità.

## 12. Privacy, conservazione e fornitori
- 🟡 Privacy notice distinta dai consensi. Consensi specifici, facoltativi e revocabili quando richiesti; non imporre consenso generico per trattamenti necessari.
- 🟡 Cookie tecnici descritti; analytics/profilazione/ads non necessari bloccati fino al consenso. Rifiuta e personalizza semplici quanto Accetta; cookie facoltativi non bloccano l'accesso.
- 🔴 Privacy Center, registro consensi, gestione diritti, esportazione, cancellazione e revoca effettivi.
- 🟡 Minimizzazione e separazione per tipo di dato: clienti, business, staff, fiscale, pagamenti, log, notifiche, documenti, conversazioni.
- 🟡 No CVV, numero completo carta, password bancarie, PIN o credenziali conto; dati fiscali separati e accesso limitato.
- 🟡 Tempi di retention non fissati in modo uniforme: creare una matrice per finalità e obbligo; non inventare scadenze identiche per dati diversi.
- 🟡 Account inattivi: avviso prima della sospensione; nessuna cancellazione automatica se dati soggetti a obbligo o controversia.
- 🟡 Cancellazione propagata ai sistemi attivi e ai backup secondo ciclo documentato; al restore riapplicare le richieste di cancellazione.
- 🟡 Log essenziali protetti da modifiche: autore, data/ora, operazione, oggetto, esito, eventuale approvazione. Durata diversa per categoria e per incidenti.
- 🟡 Notifiche: registrare tipo, destinatario necessario, data/ora, provider, stato e ID tecnico; non archiviare indefinitamente ogni contenuto.
- 🟡 Documenti: archivio protetto, accesso per tenant/ruolo, link temporanei e accessi importanti registrati.
- 🟡 Preferenza infrastrutture/fornitori SEE. Nessun trasferimento extra-SEE senza valutazione giuridica preventiva e specifica approvazione. Verificare anche supporto, subfornitori e telemetria.
- 🟡 Ruoli privacy da determinare per ogni trattamento: attività normalmente titolare dei dati dei clienti; Spotly normalmente responsabile su istruzioni, e titolare autonomo per propri account/fatture/sicurezza. Da formalizzare in contratti e parere legale.
- 🔴 DPIA non ancora completata; svolgerla quando obbligatoria e valutare prima del lancio funzioni AI, localizzazione, profilazione e trattamenti ad alto rischio.
- 🔴 Verifica contratti, DPA, sub-responsabili, fornitori, informative e procedure di incidente.

## 13. Notifiche, report e controlli operativi
- 🟡 Decisione più recente: notifiche interne Spotly sempre disponibili; email predefinita per prenotazioni, conferme, promemoria, modifiche/cancellazioni e lista d'attesa; SMS e WhatsApp opzionali e autorizzati.
- 🟡 Messaggi operativi distinti dal marketing. Un consenso ai promemoria non autorizza marketing.
- 🟡 Stato invio distinto: creato, accettato dal provider, consegnato solo se verificato, fallito. Nessun fallback automatico a canali più costosi senza autorizzazione.
- 🟡 Promemoria appuntamento di riferimento 24 ore e 20 minuti prima; intervalli personalizzabili e non duplicati. Lista d'attesa 24 ore/1 ora prima della scadenza.
- 🟡 Livelli notifica coerenti: blu normale, arancione importante, rosso urgente; titoli chiari e suoni distinguibili/configurabili.
- 🟡 Report giornaliero in dashboard; proprietario sceglie collaboratori e campi visibili. Control Center può esportare PDF su richiesta autorizzata e registrare consultazione/invio.
- 🔴 Controlli di accesso/report, storico invii, notifiche effettive e test di consegna.

## 14. Backup e continuità
- 🟡 Obiettivi progettuali: RPO massimo 15 minuti e RTO massimo 4 ore.
- 🟡 Copie automatiche del database, copia indipendente cifrata, PITR ove disponibile e backup separati di documenti/media.
- 🟡 Test di ripristino almeno trimestrali.
- 🔴 Configurare backup in infrastruttura reale, gestione chiavi, monitoraggio, restore test e prova degli obiettivi.
- 🔴 In guasto: fail closed sulle operazioni rischiose; funzioni non coinvolte possono continuare in modalità sicura/degradata. Nessuna falsa conferma e nessuna scrittura su database alternativo non sincronizzato.
- 🔴 Interruttori di emergenza per sospendere funzioni rischiose e rollback verificato.

## 15. Punteggio preliminare su 1.000

**115/1.000 — stima prudenziale della preparazione alla produzione, non audit o certificazione.** Tiene conto soprattutto del fatto che nella demo mancano autenticazione, backend, isolamento tenant, backup e audit reale. I punti attribuiti a privacy, integrità, contratti AI e test riflettono soprattutto documentazione e simulazioni, non controlli di produzione.

| Area | Punteggio attuale | Massimo |
|---|---:|---:|
| Autenticazione e sessioni | 0 | 150 |
| Isolamento tenant e autorizzazioni | 0 | 180 |
| Privacy e protezione dati | 25 | 150 |
| Integrità delle operazioni | 20 | 150 |
| Segreti, pagamenti e AI | 35 | 100 |
| Backup e ripristino | 0 | 100 |
| Audit e incident response | 10 | 80 |
| Test e verifiche | 25 | 90 |
| **Totale** | **115** | **1.000** |

Il punteggio non significa che le protezioni descritte siano attive. Va aggiornato soltanto dopo implementazione, test positivi e negativi, prove ripetibili e verifica indipendente delle aree critiche.

## 16. Criterio per dichiarare una protezione completata
Per ogni protezione servono:
1. requisito approvato e criterio di accettazione;
2. implementazione nel livello corretto, soprattutto lato server;
3. test positivo, negativo e di abuso/concorrenza, dove pertinenti;
4. prova registrata e ripetibile;
5. verifica regressione e revisione indipendente per gli elementi critici.

Una schermata, un prompt AI o una descrizione nel documento non sono una protezione tecnica.
