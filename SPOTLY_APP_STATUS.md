# SPOTLY 2.0 — Stato dell'app

**Repository:** novawebagency3-tech/demo-Spotly  
**Branch:** feature/unified-spotly-demo  
**Ultimo commit considerato:** afdf4617b4a3741763e319a2787fd6a22229af57

## Legenda
- 🟢 Presente nella demo: funzione visibile o simulata con dati fittizi.
- 🟡 Presente ma da completare/verificare: test non conclusivi o flusso parziale.
- 🔴 Da realizzare: non implementato come funzione reale.

## 🟢 Presente nella demo
- Un unico punto di accesso con ambienti Business, Customer e Control Center.
- Scelta settore e navigazione responsive.
- Avviso “AMBIENTE DIMOSTRATIVO – DATI NON REALI”.
- Dashboard Business, dati sintetici e ripristino della demo.
- Clienti demo, ricerca/inserimento e scheda cliente.
- Servizi attivabili/disattivabili in memoria.
- Agenda demo, creazione appuntamenti e controlli locali su orari/sovrapposizioni.
- Stati appuntamento, motivazioni, storico locale e no-show manuale.
- Registrazione demo delle assenze e blocco delle nuove prenotazioni negli intervalli indicati.
- Lista d'attesa demo: proposta slot e simulazione accettazione.
- Ristorante/pizzeria demo: tavoli, capienza, menu, comande e asporto.
- Customer: richiesta di prenotazione demo e conteggio richieste.
- Punti fedeltà e movimenti simulati.
- Schermate illustrative di moduli, preventivi, reputazione e Control Center.
- Istruzioni comportamentali di SPOT in src/ai/spotly-ai-instructions.js; sono un contratto documentale, non una AI collegata.

## 🟡 Da completare o collaudare nella demo
- La navigazione e il contenuto della lista d'attesa non superano tutti i controlli Playwright.
- Il test Customer non trova nel contenuto la dicitura “In attesa di verifica” dopo l'invio; su mobile è presente anche un timeout di interazione nel flusso.
- La presenza di componenti Customer, Business e Control Center non dimostra che tutte le funzioni previste siano complete.
- I test della demo sono limitati a Chromium desktop e mobile; servono ulteriori controlli su altri browser, accessibilità, casi limite e regressioni.
- I controlli locali su appuntamenti, capienza, assenze e lista d'attesa non sostituiscono transazioni e verifiche server-side.
- Alcuni moduli mostrano soltanto schermate o simulazioni; non sono da considerare operativi.

## Collaudo Playwright verificato
GitHub Actions **run #70**, ID 46708488244, commit afdf4617b4a3741763e319a2787fd6a22229af57:
- **36 test superati**
- **6 test falliti**
- 42 test complessivi (scenari eseguiti su desktop e mobile).

Errori osservati nei log:
1. Navigazione Business: il test si aspettava la sezione lista d'attesa con “Anna Demo”, ma il contenuto mostrato restava la panoramica/struttura principale.
2. Flusso lista d'attesa: stesso mancato riscontro di “Anna Demo” prima di poter proporre lo slot.
3. Flusso Customer: dopo l'invio la pagina non mostrava “In attesa di verifica”; su mobile il test ha anche registrato un timeout di interazione.

I tre scenari hanno fallito su desktop e mobile. Non sono sei difetti distinti: sono tre scenari ripetuti sui due progetti browser.

[Apri i log della run #70](https://github.com/novawebagency3-tech/demo-Spotly/actions/runs/46708488244)

## 🔴 Non ancora realizzato come prodotto reale
### Fondamenta
- Backend e database persistente.
- Autenticazione reale, OTP, recupero PIN/password e MFA.
- Isolamento multi-tenant e RLS verificata.
- Ruoli granulari, approvazioni server-side e multi-sede.
- Sessioni, dispositivi, revoche e audit persistente.

### Agenda e Customer
- Prenotazioni atomiche server-side e protezione concorrenza.
- Risorse, pause, preparazione/riordino e disponibilità completa.
- Regole reali di modifica, cancellazione, emergenza e conferma cliente.
- Lista d'attesa con blocchi temporanei reali, scadenze e notifiche.
- Portale Customer autenticato, account unico e QR sicuri.

### Moduli e servizi
- Pagamenti, acconti, rimborsi, webhook e Acconto Protetto.
- FairTime con formula matematica e contestazioni.
- SPOT AI collegato tramite backend sicuro.
- Guardian AI e monitoraggio.
- Reputation Intelligence, Smart Quote AI e analisi operative.
- Fidelizzazione completa, Gift Card, referral, compleanni, campagne e recupero clienti.
- Notifiche reali, report e statistiche persistenti.
- Gestione completa ristorante/pizzeria e ordini.

### Privacy e operatività
- Privacy Center e gestione consensi reale.
- Retention, esportazione e cancellazione.
- Backup cifrati, restore, monitoraggio e incident response.
- Revisione legale, DPIA ove necessaria, contratti provider e audit indipendente.

## Prossimo ordine di lavoro
1. Correggere i tre scenari Playwright falliti e rieseguire la suite.
2. Aggiornare la mappa di tracciabilità e la checklist QA con i requisiti dei due documenti storici.
3. Completare e collaudare i flussi demo, senza dichiararli funzioni di produzione.
4. Definire architettura e database definitivi.
5. Implementare autenticazione, ruoli e isolamento tenant.
6. Implementare backend Agenda e Customer.
7. Implementare privacy, audit, backup e ripristino.
8. Integrare pagamenti e FairTime dopo approvazioni tecniche/legali.
9. Integrare SPOT AI e Guardian AI.
10. Completare gli altri moduli e svolgere verifiche indipendenti.

## Vincoli permanenti
- Solo dati sintetici nella demo.
- Nessun pagamento, messaggio o API reale.
- Nessuna modifica ad app originale, Supabase LIVE, Vercel LIVE o produzione senza autorizzazione esplicita.
- Nessuna funzione è completata solo perché appare nell'interfaccia.
