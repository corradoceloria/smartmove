REGOLE ANTI-REGRESSIONE - SmartMove

Queste regole devono essere applicate ogni volta che Claude Code modifica trasloco.html.

1. Regola principale

Modifica solo quanto richiesto.

Non riscrivere l’intera app se la richiesta riguarda una sola funzione.

Non fare refactor globali.

Non cambiare il flusso principale dell’app.

Il flusso principale è:

genera etichette QR fisiche
→ applica etichette
→ scansiona codice
→ associa oggetto a mobile o scatolone
→ scrivi stanza a pennarello
→ esporta dati
→ unisci dati sul Mac master
→ ridistribuisci database completo
→ consulta nella casa nuova

⸻

2. Cose da non modificare senza richiesta esplicita

Non modificare senza autorizzazione:

* struttura generale del database;
* chiave localStorage smartmove_db;
* sistema delle due modalità:
    * Mac master Corrado;
    * iPhone lavoro famiglia;
* logica del contatore progressivo delle etichette;
* logica QR con solo codice numerico;
* associazione codice → mobile / contenitore;
* associazione codice → scatolone;
* ereditarietà stanza da mobile padre a scatolone;
* importazione con controllo conflitti;
* esportazione JSON;
* backup automatico prima di sostituire dati;
* possibilità di modificare sempre il contenuto degli scatoloni;
* possibilità di aggiungere nuove stanze al volo.

⸻

3. Funzioni vietate

Non aggiungere:

* login;
* utenti;
* backend;
* database online;
* cloud;
* sincronizzazione automatica;
* Firebase;
* Supabase;
* finanza;
* timeline;
* grafici;
* Chart.js;
* calendario;
* notifiche;
* dashboard non richiesta;
* librerie non previste dalla SPEC.

⸻

4. Prima di modificare

Prima di toccare il codice, Claude Code deve dire:

1. quali sezioni toccherà;
2. quali sezioni non toccherà;
3. perché la modifica è limitata;
4. quali rischi vede.

⸻

5. Durante la modifica

Claude Code deve:

* cambiare solo le parti necessarie;
* rispettare SPEC.md;
* non rimuovere funzioni funzionanti;
* non rinominare campi del database senza motivo;
* non rompere le funzioni già esistenti;
* mantenere codice leggibile e commentato.

⸻

6. Dopo la modifica

Claude Code deve dire:

1. cosa ha cambiato;
2. quali file ha modificato;
3. quali funzioni potrebbero essere state toccate indirettamente;
4. quali test manuali devo fare;
5. se ci sono limiti o rischi residui.

⸻

7. Test minimi dopo ogni modifica

Dopo ogni modifica bisogna verificare almeno:

1. apertura di trasloco.html;
2. permanenza dei dati in localStorage;
3. modalità Mac master Corrado;
4. modalità iPhone lavoro famiglia;
5. creazione PDF etichette;
6. progressione codici;
7. inserimento manuale codice;
8. associazione mobile;
9. associazione scatolone;
10. ereditarietà stanza;
11. modifica contenuto scatolone;
12. export JSON;
13. importazione e unione nel master;
14. gestione conflitto codice duplicato;
15. importazione database completo;
16. inventario consultabile.

⸻

8. Frase da usare prima di ogni richiesta futura

Quando si chiede una modifica a Claude Code, iniziare sempre con:

Applica le REGOLE ANTI-REGRESSIONE contenute in ANTI_REGRESSIONE.md.
Modifica solo quanto richiesto.
Non riscrivere l’app.
Non cambiare il modello dati.
Non aggiungere funzioni fuori specifica.
Prima dimmi quali sezioni toccherai.
Poi procedi solo dopo conferma.

⸻

9. Principio finale

SmartMove deve restare uno strumento semplice per il trasloco reale.

Non deve diventare una piattaforma gestionale generica.

Non deve trasformarsi in un progetto più grande del problema che deve risolvere.