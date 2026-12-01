# SPOTLY 2.0 — Stato dell'applicazione

**Repository demo:** `novawebagency3-tech/demo-Spotly`  
**Branch di lavoro:** `feature/unified-spotly-demo`  
**Ultimo commit verificato nel riepilogo:** `afdf4617b4a3741763e319a2787fd6a22229af57`

Legenda: 🟢 presente nella demo; 🔴 da realizzare o completare. La presenza di una schermata dimostrativa non equivale a una funzione pronta per la produzione.

## 🟢 Già realizzato nella demo
- Ambienti Business, Customer e Control Center.
- Navigazione responsive e selezione dei settori.
- Dati sintetici, modifiche in memoria e avviso di ambiente dimostrativo.
- Panoramica Business, agenda, clienti, servizi e schede cliente.
- Controlli locali sulle sovrapposizioni degli appuntamenti.
- Stati appuntamento, motivazioni, storico locale e no-show manuale.
- Registrazione demo delle assenze dei collaboratori e blocco delle nuove prenotazioni negli intervalli indicati.
- Lista d'attesa: visualizzazione, proposta di slot e simulazione di accettazione.
- Ristorante/pizzeria: prenotazioni tavoli, menu, comande e asporto simulati.
- Customer: visualizzazione delle prenotazioni e invio di richieste demo.
- Elementi illustrativi per moduli, punti fedeltà, preventivi, reputazione e Control Center.
- Documentazione di progetto, requisiti, privacy demo, istruzioni AI e workflow Playwright.

## 🔴 Da realizzare o completare
### Fondamenta
- Backend e database persistente.
- Autenticazione, recupero account, MFA e gestione dispositivi/sessioni.
- Multi-tenant reale, isolamento dei dati, RLS e autorizzazioni server-side.
- Ruoli granulari, multi-sede e gestione agenzie/White Label.

### Agenda e Customer
- Disponibilità e prenotazioni atomiche sul server.
- Protezione da concorrenza e doppie prenotazioni.
- Durate, pause, assenze, risorse e regole temporali complete.
- Lista d'attesa con blocco reale degli slot, scadenze e notifiche.
- Account Customer unico, sincronizzazione e gestione reale dei dati.

### Moduli
- Pagamenti e Acconto Protetto tramite provider esterno.
- FairTime operativo.
- SPOT AI collegato tramite backend sicuro.
- Reputation Intelligence e Smart Quote AI operativi.
- Fidelizzazione completa, Gift Card, referral e campagne.
- Guardian AI e automazioni controllate.
- Completamento dei flussi ristorante/pizzeria con backend.

### Privacy e operatività
- Privacy Center e registrazione effettiva dei consensi.
- Retention, esportazione e cancellazione dei dati.
- Audit persistente, backup cifrati e prove di ripristino.
- Monitoraggio, incident response e verifiche di sicurezza.

## Collaudo
L'ultima esecuzione citata nel riepilogo è GitHub Actions **#70** (run ID `46708488244`), sul commit `afdf4617b4a3741763e319a2787fd6a22229af57`. Il riepilogo disponibile riportava 36 test superati e 6 falliti su 42. I problemi riguardavano scenari della lista d'attesa/navigazione e Customer, inclusa un'interazione mobile.

[Apri l'esecuzione #70](https://github.com/novawebagency3-tech/demo-Spotly/actions/runs/46708488244)

**Nota:** prima di riprendere lo sviluppo bisogna verificare nuovamente lo stato attuale del branch e dell'ultima esecuzione. Non considerare questo conteggio come risultato aggiornato se sono stati eseguiti altri test.

## Ordine di lavoro
1. Verificare e correggere i test falliti.
2. Aggiornare la tracciabilità dei requisiti rispetto ai flussi effettivi.
3. Completare e collaudare la demo.
4. Definire architettura e database.
5. Implementare identità, autorizzazioni e isolamento tenant.
6. Implementare backend Agenda e Customer.
7. Implementare privacy, audit, backup e ripristino.
8. Integrare pagamenti e FairTime.
9. Integrare SPOT AI e Guardian AI.
10. Completare gli altri moduli e svolgere verifiche indipendenti.

## Vincoli
- Nessun dato reale nella demo.
- Nessun pagamento o messaggio reale.
- Nessuna modifica a produzione, Supabase LIVE o Vercel LIVE senza autorizzazione esplicita.
- Nessuna funzione è completata solo perché appare nell'interfaccia.
