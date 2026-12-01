# SPOTLY 2.0 — Documento master consolidato

**Scopo:** raccogliere in un'unica struttura ordinata le specifiche e le decisioni emerse nei due documenti storici, senza confondere progettazione, approvazione e implementazione.

## 1. Fonti e regole di lettura

Fonti originali, conservate senza modifiche:
- [chat-t.txt](./chat-t.txt) — conversazioni successive, chat 13–38.
- [chat-t.txt 1](./chat-t.txt%201) — conversazioni precedenti, chat 3–9.

La sintesi qui sotto non sostituisce le fonti integrali. In caso di differenze, si segue la decisione più recente esplicitamente approvata. Una proposta non confermata resta una proposta.

**Stati da usare in tutto il progetto**
- **APPROVATO**: requisito o regola confermata.
- **PROPOSTA**: idea da valutare, non approvata.
- **DA DEFINIRE**: manca una scelta o un parametro.
- **IN DEMO**: simulato o implementato nella demo con dati fittizi.
- **IMPLEMENTATO**: presente nell'applicazione prevista.
- **TESTATO**: verificato con test adeguati.
- **NON IMPLEMENTATO**: ancora da realizzare.

Approvato non significa implementato. Implementato non significa testato. Una schermata non dimostra che la funzione sia sicura o pronta per produzione.

## 2. Visione e architettura del prodotto

Spotly deve essere **un'unica piattaforma con un motore condiviso**, non applicazioni separate:
1. **Business** — gestione dell'attività, personale, clienti, sedi e moduli.
2. **Customer** — portale unico del cliente, accessibile dal browser e adattato all'attività.
3. **Control Center** — amministrazione della piattaforma, attività, abbonamenti, supporto, sicurezza e incidenti.

La piattaforma è progettata come PWA mobile-first, leggera, adatta anche a dispositivi poco potenti. Deve caricare soltanto i moduli attivi, ottimizzare immagini e risorse e limitare consumo di RAM, batteria e processi in background. Gli obiettivi storici di circa 2 secondi per la schermata principale e 200 ms per la risposta dei comandi sono **target da misurare**, non prestazioni già dimostrate.

### Settori e adattamento
Settori discussi: parrucchieri/barbieri, centri estetici, ristoranti, pizzerie e bar, negozi, palestre/centri sportivi, studi professionali e altre attività di servizi. Non significa che tutti debbano essere attivi al primo rilascio.

Ogni attività può attivare/disattivare moduli e funzioni, usare preset per settore e personalizzarli. Il Customer mostra soltanto le funzioni effettivamente abilitate. Disattivare un modulo **non deve cancellare automaticamente i suoi dati**. La scelta degli otto moduli iniziali resta da definire.

## 3. Catalogo funzionale da preservare

L'inventario storico comprende, tra gli altri:
- Agenda, appuntamenti, prenotazioni, disponibilità e lista d'attesa.
- Clienti, profili, storico, preferenze e CRM.
- Punti, timbri, premi e carte fedeltà.
- Gift Card, compleanni, referral, ruota della fortuna e sondaggi.
- Promozioni, offerte lampo, campagne e recupero clienti inattivi.
- Menu digitale, prenotazioni tavoli, comande, chiamata cameriere, richiesta conto, asporto e ordini WhatsApp.
- QR, widget incorporabili e Radar Live.
- Preventivi/Smart Quote, recensioni e feedback privati.
- Team, ruoli, sedi, statistiche e report.
- Spot/assistente AI, Guardian AI, Control Center, abbonamenti, agenzie e White Label.

Le nuove idee di Business Intelligence, fidelizzazione intelligente, recupero clienti e controllo multi-sede sono da conservare nel catalogo; la loro priorità e distribuzione nei piani va definita. Non eliminare funzioni storiche prima di averle inventariate e valutate.

### Recensioni: regola corretta
Nessun review gating: tutti ricevono una richiesta neutrale e hanno libero accesso alla recensione pubblica, qualunque sia il voto. Il feedback privato è separato e facoltativo; non sostituisce né blocca la recensione pubblica. L'AI può preparare risposte senza inventare fatti. La pubblicazione automatica richiede autorizzazione esplicita del proprietario e deve essere consentita dalla piattaforma esterna; reclami gravi, minacce e questioni legali passano al proprietario.

## 4. Attività, registrazione e sedi

La prima versione è orientata alle attività italiane. La registrazione Business prevede, quando applicabile, Partita IVA, codice fiscale, denominazione, forma giuridica, titolare, sede legale e operativa, ATECO, PEC, SDI e recapiti. Spotly può recuperare automaticamente dati disponibili da fonti ufficiali o servizi autorizzati; il titolare li controlla e conferma. I dati non reperibili si completano manualmente. Sono previsti casi in cui la Partita IVA non è applicabile e controlli anti-duplicato. La compilazione di un modulo da sola non rende verificata un'attività.

Un titolare gestisce più sedi dallo stesso account. Le sedi hanno dati operativi, configurazioni, QR, moduli, personale, orari e risorse propri; il titolare può vedere il quadro complessivo. I collaboratori ricevono permessi per una o più sedi, definiti separatamente. Le attività indipendenti e le agenzie White Label devono restare isolate tra loro.

I prezzi e le condizioni commerciali presenti nei testi sono **parametri storici di progettazione**, non un listino corrente da pubblicare senza revisione. Tra i valori discussi: Standard 14,90 €/mese, AI 29,90 €/mese, White Label 79 €/mese e sede aggiuntiva Standard 7,90 €/mese. I prezzi effettivi, i limiti e la composizione dei piani vanno confermati.

## 5. Agenda, collaboratori e risorse

La disponibilità deve considerare l'intero intervallo impegnato: preparazione, servizio, pulizia/riordino e pause. Non basta confrontare gli orari di inizio. Le risorse possono comprendere collaboratori, stanze, spazi, macchinari e attrezzature. Se una risorsa obbligatoria non è disponibile, la prenotazione non può essere confermata. Il proprietario configura le risorse richieste per ogni servizio.

Le operazioni definitive devono essere controllate dal server con transazioni, vincoli e blocchi atomici. Due richieste simultanee per lo stesso slot non possono entrambe vincere. Se il database non risponde o l'esito è incerto, non mostrare una conferma; verificare lo stato prima di riprovare e impedire duplicazioni.

### Modifiche e cancellazioni
- Ogni cambiamento rilevante ha autore, data, ora, motivazione, stato precedente e nuovo stato.
- Cambio collaboratore: può essere immediato se consentito e il cliente è informato.
- Cambio di giorno/orario: richiede accettazione esplicita del cliente.
- Cambio servizio: richiede accettazione quando cambia prezzo, durata o condizioni.
- Se il cliente non risponde o rifiuta, la modifica proposta scade e l'appuntamento originale resta confermato.
- Cancellazioni: motivi pertinenti alla parte che cancella; “Altro” richiede spiegazione. La motivazione resta nello storico.
- Gli appuntamenti confermati non vengono spostati automaticamente.

### Regola degli ultimi 15 minuti
Negli ultimi 15 minuti prima dell'appuntamento, l'unica modifica ordinaria consentita è il cambio collaboratore, se il sostituto è disponibile e il cliente viene informato. Cambio di orario, giorno o servizio è bloccato. Il proprietario può autorizzare un'eccezione con motivazione, registrazione e notifica al cliente.

### Emergenze
Il proprietario e i collaboratori autorizzati individualmente possono avviare una cancellazione eccezionale negli ultimi 15 minuti, indicando un motivo valido e specifico. L'evento è registrato e il cliente viene informato immediatamente; il proprietario riceve notifica. Il collaboratore non può inventare una motivazione né la piattaforma può dichiararla falsa senza elementi sufficienti.

Se un collaboratore segnala un'emergenza, Spotly avvisa subito proprietario e cliente senza cancellare o cambiare automaticamente la prenotazione. Può proporre un sostituto; il proprietario decide se proporlo e il cliente deve accettare il cambio. L'appuntamento resta visibile come emergenza/intervento necessario finché non viene gestito. Se il proprietario non è raggiungibile, possono intervenire solo amministratori del Control Center espressamente autorizzati, limitandosi alle informazioni e operazioni necessarie; ogni intervento è motivato e registrato. Non possono modificare arbitrariamente prezzo, servizio o orario.

### No-show
La regola predefinita è 3 no-show verificati negli ultimi 6 mesi, soglia modificabile dal proprietario. Non si conteggiano cancellazioni o imprevisti comunicati. Al raggiungimento, Spotly avvisa il proprietario e mostra lo storico; non applica penali, blocchi o acconti automaticamente.

Il proprietario può decidere di attivare per le future prenotazioni una percentuale unica per tutti i clienti che hanno raggiunto la soglia: predefinita 20%, minimo 5%, massimo 30%. La nuova percentuale vale solo per prenotazioni future, mai per appuntamenti già confermati.

## 6. Lista d'attesa: tempi distinti

Le fonti definiscono due finestre che non vanno confuse:
- **Blocco temporaneo dello slot:** quando un cliente acquisisce la precedenza, gli altri vedono “posto temporaneamente riservato” ma non il nome o i recapiti. Il primo cliente ha 10 minuti per completare la prenotazione; in caso contrario lo slot si libera e passa al cliente successivo.
- **Risposta a una proposta di posto libero:** tempo standard 30 minuti, configurabile dal proprietario e riducibile quando l'appuntamento è vicino. Alla scadenza, il link scade, Spotly ricontrolla lo slot e può contattare il successivo se è ancora libero.

Il cliente sceglie data/periodo, fascia oraria e preferenze; la richiesta ha una scadenza, con limite storico massimo di 30 giorni e promemoria 24 ore prima oppure un'ora prima se manca meno di un giorno. Il cliente può uscire in qualsiasi momento. Nessuno spostamento o conferma senza consenso esplicito.

## 7. Portale Customer e accesso

È previsto un portale Spotly unico per tutti i clienti, accessibile dal browser senza obbligare a installare un'app, con identità grafica dell'attività quando il cliente entra nella sua area. Comprende appuntamenti, modifiche, cancellazioni, promemoria, pagamenti/acconti, segnalazioni, FairTime, preferenze e dati personali.

Il cliente sceglie un PIN di 5 cifre e lo conferma; PIN ovvi (ad esempio 12345 o cifre tutte uguali) non sono ammessi. Il PIN non identifica da solo il cliente: è associato all'identificativo/prenotazione o a un dispositivo già verificato. Il cliente può salvare l'accesso sul dispositivo; se non lo salva, inserisce anche i dati identificativi richiesti. Il QR porta al portale ma non contiene PIN o dati personali e non bypassa l'autenticazione. Può essere revocato/rigenerato.

Il recupero di PIN e password passa da email verificata con collegamento personale, temporaneo e monouso. Le credenziali non vengono inviate in chiaro; dopo il recupero i vecchi codici sono invalidati. L'accesso cliente senza account resta possibile per i flussi semplici, con identificazione sicura e dati minimi.

## 8. Pagamenti, acconti e amministrazione

I pagamenti sono gestiti da provider esterni. Spotly non custodisce denaro, non archivia numeri completi delle carte, CVV, PIN o credenziali bancarie. Conserva solo dati operativi necessari: importo, valuta, data, stato, identificativo del provider, rimborsi e riconciliazione. Webhook e stati devono essere verificati lato server; operazioni idempotenti.

**Acconto ordinario:** minimo 5 €, massimo 50% del prezzo del servizio; il proprietario sceglie importo fisso o percentuale nei limiti. Il cliente vede l'importo e acconsente prima del pagamento. Se la prenotazione resta in attesa di acconto, lo slot è riservato per 10 minuti; se il pagamento non si completa, il blocco scade. Le condizioni di rimborso sono mostrate prima della prenotazione e rispettano la legge.

**Esito incerto:** nessun addebito o ricarica duplicata. Prima di ritentare si verifica lo stato presso il provider. Se non è possibile verificarlo, l'operazione resta in verifica e le azioni potenzialmente duplicanti sono sospese. Non si passa automaticamente a un altro provider senza avere confermato il mancato addebito.

**Acconto Protetto:** deve funzionare solo se provider, flusso di trasferimento differito, sospensione e rimborsi sono approvati tecnicamente, contrattualmente e legalmente. Candidatura storica: MangoPay; Adyen alternativa. Per i pagamenti ordinari, Stripe Connect era il candidato iniziale. Nessuno di questi è da considerare integrato o definitivamente selezionato. Se non c'è provider idoneo, Acconto Protetto resta disattivato; i pagamenti ordinari possono continuare. Non chiamare il flusso “deposito in garanzia” senza approvazione esplicita del provider e legale.

Spotly può registrare acconti, rimborsi, ricevute provider, fascicoli di contestazione e riepiloghi amministrativi. Questo non è fatturazione fiscale ufficiale e non sostituisce fatture elettroniche, IVA o conservazione a norma. Il modulo fiscale è un'eventualità futura e separata.

### FairTime
FairTime considera prezzo, durata prevista e ritardo effettivo imputabile all'attività. La formula matematica è la stessa per Standard e AI:

**C = P × Q × min(R, D) / D**

P = prezzo del servizio; Q = percentuale di compensazione; R = minuti di ritardo effettivo imputabili all'attività; D = durata prevista; C = compensazione. La soglia configurata (ad esempio 10 minuti) è un interruttore: sotto soglia non scatta; superata, si conteggia l'intero ritardo verificato, non solo l'eccedenza. Il ritardo parte dall'arrivo effettivo del cliente se è arrivato tardi e termina all'inizio effettivo del servizio. Il ritardo conteggiato non supera D; arrotondamento uniforme ai centesimi. Q e i parametri commerciali non sono ancora una tariffa definitiva: la percentuale del 50% citata negli esempi è illustrativa.

Il titolare può modificare i parametri soltanto entro limiti fissati da Spotly. L'AI può spiegare la formula, analizzare circostanze e indicare incongruenze, ma non cambiare il risultato, decidere chi ha ragione o effettuare rimborsi. Cliente e attività vedono dati e motivazione; il cliente può contestare. Le contestazioni richiedono gestione umana, non verdetti automatici.

## 9. Segnalazioni, prove e controversie

Per ogni appuntamento è ammessa una sola segnalazione attiva. Dopo la chiusura decorrono 30 giorni prima di una nuova segnalazione per lo stesso appuntamento; tutte le precedenti restano nello storico. Questo limite evita duplicazioni, ma non può bloccare diritti legali o segnalazioni urgenti.

Il link iniziale è personale e monouso; gli accessi successivi usano nuovi collegamenti temporanei. Gli scanner automatici delle email non devono consumare il link prima del vero utilizzo. Cliente e attività possono aggiungere informazioni alla pratica esistente.

WhatsApp è stato scelto come canale di comunicazione tra cliente e attività, ma Spotly non deve fingere di conservare una conversazione WhatsApp che non gestisce. L'attività può caricare prove pertinenti; archivio protetto, accessi limitati e tracciati. L'AI può analizzare immagini e segnalare incongruenze, ma non certifica autenticità e non stabilisce chi ha ragione. Se non può valutare in modo affidabile, la pratica passa a revisione umana. L'attività riceve un avviso immediato e un solo richiamo dopo 24 ore se ancora da gestire; nessuna chiusura automatica. Il cliente può confermare o contestare la risoluzione; il silenzio non equivale ad accettazione.

## 10. Notifiche, report e statistiche

Le decisioni sulle notifiche sono state riviste nel tempo: la scelta più recente (versione 2.6 nel testo storico) supera la precedente decisione “solo Spotly”.
- Notifiche interne Spotly sempre disponibili.
- Email canale predefinito per prenotazioni ricevute/confermate, promemoria, modifiche, cancellazioni e lista d'attesa.
- FairTime: Spotly ed email secondo preferenze.
- Avvisi urgenti di sicurezza: Spotly e canale operativo disponibile.
- SMS e WhatsApp opzionali, autorizzati e con costi comunicati.
- Messaggi di servizio distinti da marketing; il consenso ai promemoria non autorizza marketing.
- Nessun passaggio automatico a un canale più costoso se l'email fallisce, salvo autorizzazione/configurazione.

Ogni invio distingue: creato, accettato dal provider, consegnato (solo se verificabile), fallito. Non mostrare “consegnato” solo perché il provider ha accettato la richiesta. Promemoria appuntamenti: 24 ore e 20 minuti prima come configurazione di riferimento; intervalli personalizzabili e nessun duplicato. Promemoria lista d'attesa: 24 ore prima della scadenza o un'ora prima se manca meno di un giorno.

Le notifiche hanno livelli coerenti: normale blu, importante arancione, urgente rosso, con titoli chiari e suoni distinguibili/configurabili. Nessun contenuto sensibile esposto inutilmente sullo schermo bloccato.

Riepilogo giornaliero nella dashboard: appuntamenti completati, nuove prenotazioni, cancellazioni, no-show, ore, segnalazioni aperte e attività da gestire. Il proprietario sceglie quali collaboratori lo vedono e quali dati possono vedere. Nessuna email automatica per questi report. L'archivio è disponibile nel Control Center per richieste autorizzate; esportazione PDF, con periodo selezionabile, consultazione preventiva e invio manuale registrato. Il piano AI aggiunge analisi giornaliere, settimanali e mensili, tendenze e suggerimenti; non modifica autonomamente l'agenda. I 12 mesi erano una proposta/indicazione storica di conservazione da riconciliare con la matrice privacy e gli obblighi applicabili.

## 11. SPOT AI, memoria e Guardian AI

SPOT assiste Business, Customer e Control Center secondo permessi. Può spiegare, cercare, analizzare, preparare bozze e proporre azioni. Il motore Spotly controlla identità, autorizzazioni, regole e dati; le azioni sensibili mostrano una conferma; solo il backend autorizzato esegue. L'AI non ha scrittura autonoma sui dati né può inviare pagamenti o comunicazioni senza autorizzazione. Il core deve funzionare anche con AI offline.

Gemini è un possibile provider iniziale, ma non è integrato nella demo. Chiavi API solo lato server, mai frontend, repo o chat. Il provider deve essere sostituibile. Budget e limiti di costo centralizzati; nessuna spesa automatica oltre il credito/autorizzazione. Parametri economici storici AI: 5 € mensili inclusi, accumulo fino a 15 €, credito extra non scadente, consumo prima del credito mensile, ricariche senza rinnovo automatico e soglia minima storica di 10 €; commissioni/IVA e condizioni devono essere riviste prima del listino. Esaurito il credito, si può valutare un modello alternativo per un massimo storico di 7 giorni solo se autorizzato e sufficientemente affidabile; altrimenti si sospendono funzioni AI non essenziali, senza interrompere le funzioni normali.

L'AI riceve per impostazione predefinita dati aziendali aggregati o privati degli identificativi. Il server identifica il tenant, verifica il permesso, la finalità e la base giuridica, minimizza i dati, invia solo ciò che è autorizzato e controlla la risposta. Se manca una base giuridica, blocca l'operazione. Memoria separata per attività, nessun accesso o apprendimento incrociato tra aziende. Le conversazioni non si salvano automaticamente: l'utente decide se salvarle; se importanti SPOT può avvisare una seconda volta, ma non obbligare. Conversazioni personali private per impostazione iniziale; condivisione aziendale esplicita; area amministrativa solo per ruoli autorizzati. Nessun uso automatico per addestramento.

**Guardian AI** è approvato come componente interno di controllo della piattaforma, non come unico presidio di sicurezza e non semplicemente come modulo commerciale. Controlla sicurezza, database, moduli, pagamenti, AI, multi-sede, privacy, notifiche, backup e prestazioni, incluso Spotly stesso. Usa identificativi interni e dati tecnici minimizzati. I controlli deterministici funzionano sempre; l'AI analizza anomalie, suggerisce, avvisa e segue la correzione, ma non modifica autonomamente codice, permessi, dati o pagamenti. Controlli critici non disattivabili; controlli pianificati e manuali. È progettato, non implementato.

## 12. Privacy, dati e responsabilità

- Raccogliere soltanto dati necessari e separare dati personali, operativi, fiscali, pagamenti e registri.
- Informativa privacy distinta dal consenso: non richiedere un consenso generico per trattamenti necessari basati su altre basi giuridiche.
- Consensi specifici, separati, facoltativi e revocabili quando richiesti (es. marketing o funzioni facoltative).
- Cookie tecnici necessari descritti; cookie/analytics non necessari, pubblicità e profilazione bloccati fino al consenso. Rifiuta e personalizza semplici quanto accetta. Non subordinare l'accesso al consenso per cookie facoltativi.
- Portale privacy per consultare/modificare/revocare consensi e richieste.
- Dati fiscali separati e accesso ristretto. Una fattura elettronica richiede conservazione a norma, non basta conservare un PDF.
- Retention distinta per categoria; i tempi numerici non sono ancora tutti definiti.
- Cancellazione account: revoca accessi e sessioni, esportazione quando prevista, cancellazione/anonimizzazione dei dati non più necessari e conservazione limitata di ciò che la legge impone. Account inattivi: avviso prima della sospensione; non cancellare automaticamente dati soggetti a obblighi o controversie.
- Backup: ciclo documentato di propagazione delle cancellazioni; al ripristino riapplicare le richieste già registrate.
- Collaboratore rimosso: revoca immediata dell'accesso a quella specifica attività e invalidazione delle sessioni; lo storico lavorativo necessario resta con accessi limitati. Non cancellare l'identità globale se il collaboratore lavora per altre aziende.
- Ruoli privacy da definire per ogni trattamento: l'attività è normalmente titolare dei dati dei propri clienti; Spotly normalmente responsabile quando opera su istruzioni dell'attività; Spotly è titolare autonomo per abbonamenti, fatture e sicurezza propri. Verifica contrattuale e legale necessaria.
- Preferenza per fornitori e trattamento nel SEE. Nessun trasferimento extra-SEE senza preventiva valutazione giuridica e autorizzazione progettuale; verificare anche supporto, subfornitori e telemetria.
- DPIA non completata; valutare obbligo e svolgerla prima delle funzioni ad alto rischio quando necessaria. Non dichiarare conformità GDPR prima di implementazione, contratti, documenti e revisione professionale.

## 13. Continuità, infrastruttura e protezione economica

Protection & Backup System: backup automatici, copia indipendente cifrata, point-in-time recovery quando disponibile, backup separati di documenti/media e procedure di ripristino. Obiettivi progettuali RPO massimo 15 minuti e RTO massimo 4 ore; test di ripristino almeno trimestrali. Sono target, non garanzie già raggiunte. Se il database è indisponibile, non confermare prenotazioni, pagamenti o modifiche; evitare scritture su database alternativi non sincronizzati.

Control Center deve poter sospendere una funzione o operazione rischiosa con interruttori di emergenza globali o selettivi, mantenendo quando possibile un funzionamento degradato sicuro. Accesso amministrativo motivato, ristretto, autenticato e registrato; distinguere lettura, intervento, ripristino e configurazione.

**Risk First:** prima di attivare ogni modulo valutare beneficio, rischio tecnico, legale, economico, responsabilità Spotly/attività, protezioni, assicurazione e parere professionale. Se il rischio residuo è inaccettabile, la funzione si modifica, limita o non si lancia. Nessuna funzione critica va in produzione senza test, rollback e interruttore di arresto.

Per ridurre il rischio del titolare: valutazione professionale della struttura societaria, contratti, coperture cyber/RC, limiti di spesa, riserva economica, fornitori verificati, audit indipendenti e nessuna garanzia commerciale non dimostrabile. SRL/SRLS e assicurazioni non azzerano tutte le responsabilità; serve consulenza legale e fiscale.

## 14. Decisioni ancora aperte o da verificare

- Selezione definitiva degli otto moduli iniziali e distribuzione dei moduli nei piani.
- Percentuali/parametri commerciali FairTime e limiti da validare.
- Verifica legale e contrattuale dell'Acconto Protetto e scelta effettiva dei provider.
- Provider email, SMS e WhatsApp e relativi accordi privacy.
- Tabella di retention con durata e base giuridica per ogni categoria.
- Periodo di inattività prima di avvisi/sospensione/cancellazione.
- Importo del limite globale di spesa AI e revisione del modello di crediti/commissioni.
- Schema database definitivo, ruoli, RLS deny-by-default, API/Edge Functions e test cross-tenant.
- DPIA, informative, accordi titolare/responsabile, contratti e revisione legale/fiscale.
- Forma societaria, assicurazioni e responsabilità professionali.
- Prove tecniche di sicurezza, backup, failover, performance e accessibilità.
- Nessun pilot reale autorizzato in questa fase.

## 15. Metodo di sviluppo e vincoli della demo

La demo vive nel repository separato demo-Spotly, branch feature/unified-spotly-demo. È un ambiente dimostrativo con dati sintetici, stato in memoria, senza backend, pagamenti, messaggi o API esterne reali. Deve mostrare chiaramente “AMBIENTE DIMOSTRATIVO – DATI NON REALI”.

Il lavoro procede un file alla volta: leggere, motivare la modifica, fare il cambiamento minimo, rileggere e verificare. Test automatici desktop e mobile su GitHub Actions. Non usare il PC Windows dell'utente per installazioni o comandi senza consenso. Non toccare app originale, vecchio database/Supabase LIVE, Vercel o produzione senza autorizzazione esplicita.

Ogni requisito deve avere fonte, stato, file, test positivo/negativo e prova. La demo non è il prodotto completo e la progettazione non è una certificazione tecnica o legale.
