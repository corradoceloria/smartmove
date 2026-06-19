SmartMove - SPEC funzionale

1. Obiettivo dell’app

SmartMove è un’app per gestire il trasloco tramite etichette fisiche con codice QR.

L’app non parte dall’inventario digitale.

L’app parte dalla stampa preventiva di etichette QR fisiche, che vengono poi applicate a mobili, contenitori e scatoloni.

Il flusso principale è:

1. Corrado genera e stampa dal Mac etichette QR progressive.
2. Le etichette vengono distribuite fisicamente alla famiglia.
3. Ogni persona applica due etichette gemelle sullo stesso mobile, contenitore o scatolone.
4. Ogni codice QR viene scansionato con iPhone.
5. Se il codice non è ancora registrato, l’app chiede se si tratta di:
    * mobile / contenitore;
    * scatolone.
6. L’utente associa il codice a una stanza, a un mobile o a un contenuto.
7. L’app salva l’associazione.
8. L’app indica cosa scrivere a mano nello spazio bianco dell’etichetta.
9. I traslocatori leggono solo la parte scritta a pennarello.
10. La famiglia usa il QR per consultare digitalmente destinazione e contenuto.

⸻

2. Modalità dell’app

SmartMove è un unico file app, ma deve avere due modalità d’uso.

All’avvio l’app deve chiedere:

1. Mac master Corrado
2. iPhone lavoro famiglia

La modalità scelta deve essere salvata localmente e deve essere modificabile dalle impostazioni.

2.1 Mac master Corrado

Corrado sceglie questa modalità quando usa l’app dal Mac.

Il Mac di Corrado è il dispositivo master.

Serve per:

* generare e stampare le etichette QR;
* mantenere il contatore progressivo ufficiale dei codici;
* precaricare stanze;
* precaricare mobili / contenitori;
* ricevere i file esportati dagli iPhone;
* importare e unire i lavori dei familiari;
* risolvere eventuali conflitti;
* creare il database master completo;
* esportare il database completo finale;
* ridistribuire il database completo agli iPhone.

Solo il Mac di Corrado deve generare nuove serie di etichette.

Gli iPhone non devono generare etichette, per evitare duplicazioni dei codici.

2.2 iPhone lavoro famiglia

Corrado sceglie questa modalità quando usa l’app sul suo iPhone.

Anche Alessandra, Andrea e Gregorio scelgono questa modalità sui rispettivi iPhone.

Gli iPhone sono dispositivi di lavoro sul campo.

Servono per:

* scansionare codici QR;
* associare un codice a un mobile / contenitore;
* associare un codice a uno scatolone;
* collegare uno scatolone a un mobile / contenitore;
* indicare il contenuto dello scatolone;
* consultare l’inventario;
* modificare dati già inseriti;
* esportare il proprio lavoro;
* importare il database completo finale.

Gli iPhone devono poter aggiungere nuove stanze e nuovi mobili anche se non erano stati precaricati dal Mac.

⸻

3. Etichette QR

3.1 Generazione delle etichette

La prima funzione dell’app è la generazione di etichette QR stampabili.

Le etichette vengono generate solo dal Mac di Corrado.

Ogni etichetta contiene:

* codice QR;
* codice numerico leggibile;
* spazio bianco per scrivere a mano la stanza di destinazione;
* eventuale breve indicazione: “Scrivi destinazione”.

Il QR contiene solo il codice numerico.

Esempio:

0001

Il QR non contiene:

* URL;
* dati del mobile;
* dati dello scatolone;
* stanza;
* contenuto;
* informazioni personali.

3.2 Formato del foglio

Il PDF deve essere in formato A4.

Ogni foglio A4 contiene 4 etichette formato A6.

Ogni foglio contiene 2 codici univoci, ciascuno stampato due volte.

Esempio:

Foglio 1:
0001    0001
0002    0002
Foglio 2:
0003    0003
0004    0004
Foglio 3:
0005    0005
0006    0006

Le due etichette con lo stesso codice vengono applicate sullo stesso oggetto, per esempio:

* una sul lato visibile;
* una su un altro lato;
* una all’interno e una all’esterno, se si tratta di mobile o contenitore.

3.3 Progressione dei codici

I codici devono essere progressivi.

Esempio:

0001
0002
0003
0004

Se Corrado stampa 10 fogli, l’app genera 20 codici univoci.

Esempio:

10 fogli = 20 codici:
0001-0020

Se Corrado stampa altri 10 fogli, l’app deve partire automaticamente dal codice successivo.

Esempio:

Seconda stampa:
0021-0040

Il Mac deve mantenere memoria dell’ultimo codice generato.

⸻

4. Uso nella casa di partenza

La casa di partenza è il luogo in cui vengono preparati mobili, contenitori e scatoloni.

Qui si svolge il lavoro principale di associazione.

4.1 Associazione di un mobile / contenitore

Flusso:

1. L’utente prende due etichette gemelle, per esempio codice 0001.
2. Applica le due etichette allo stesso mobile o contenitore.
3. Scansiona il QR con iPhone.
4. L’app legge il codice 0001.
5. L’app cerca 0001 nel database locale.
6. Se il codice non esiste, l’app lo crea al momento.
7. L’app chiede:

Codice 0001 non ancora associato.
Che cosa vuoi registrare?
[ Mobile / contenitore ]
[ Scatolone ]

8. L’utente sceglie “Mobile / contenitore”.
9. L’app chiede:

Nome mobile / contenitore
Stanza di destinazione
Note eventuali

10. L’utente inserisce, per esempio:

Nome: Libreria 1
Stanza: Ingresso

11. L’app salva.
12. L’app mostra:

Registrato:
0001 - Libreria 1 → Ingresso
Scrivi sull’etichetta: INGRESSO

13. L’utente scrive a pennarello “INGRESSO” nello spazio bianco dell’etichetta.

4.2 Associazione di uno scatolone

Flusso:

1. L’utente prende due etichette gemelle, per esempio codice 0002.
2. Applica le due etichette allo stesso scatolone.
3. Scansiona il QR con iPhone.
4. L’app legge il codice 0002.
5. L’app cerca 0002 nel database locale.
6. Se il codice non esiste, l’app lo crea al momento.
7. L’app chiede:

Codice 0002 non ancora associato.
Che cosa vuoi registrare?
[ Mobile / contenitore ]
[ Scatolone ]

8. L’utente sceglie “Scatolone”.
9. L’app chiede a quale mobile / contenitore associare lo scatolone.
10. L’utente sceglie, per esempio:

Libreria 1

11. L’app eredita automaticamente la stanza del mobile padre.

Esempio:

Libreria 1 → Ingresso

Quindi anche lo scatolone va in:

Ingresso

12. L’app chiede il contenuto dello scatolone.

Il campo contenuto deve permettere almeno 250 caratteri.

Esempio:

Libri di matematica, quaderni, appunti, piccoli oggetti della libreria.

13. L’app salva.
14. L’app mostra:

Registrato:
0002 - Scatolone collegato a Libreria 1 → Ingresso
Scrivi sull’etichetta: INGRESSO

15. L’utente scrive a pennarello “INGRESSO” nello spazio bianco dell’etichetta.

Il contenuto dello scatolone non viene scritto sull’etichetta.

Il contenuto resta solo nel database digitale.

⸻

5. Funzione analogica dell’etichetta

L’etichetta deve servire a due tipi di utenti diversi.

5.1 Traslocatori

I traslocatori non devono usare l’app.

I traslocatori leggono solo la parte scritta a pennarello.

Esempio:

INGRESSO

In questo modo sanno dove portare:

* mobile;
* contenitore;
* scatolone.

5.2 Famiglia

La famiglia usa il QR.

Scansionando il QR, la famiglia può vedere:

* codice;
* tipo oggetto;
* nome mobile / contenitore;
* stanza di destinazione;
* mobile padre, se è uno scatolone;
* contenuto dello scatolone;
* note.

⸻

6. Uso nella casa nuova

Nella casa nuova ogni iPhone deve avere il database completo finale.

Quando la famiglia arriva nella nuova casa:

1. i traslocatori portano mobili e scatoloni nelle stanze leggendo la scritta a pennarello;
2. la famiglia scansiona i QR;
3. l’app mostra le informazioni digitali.

Esempio mobile:

Codice: 0001
Tipo: Mobile / contenitore
Nome: Libreria 1
Destinazione: Ingresso

Esempio scatolone:

Codice: 0002
Tipo: Scatolone
Mobile padre: Libreria 1
Destinazione: Ingresso
Contenuto: libri di matematica, quaderni, appunti.

⸻

7. Stanze

L’app deve avere un elenco di stanze.

Corrado può precaricare le stanze dal Mac.

Esempio:

Ingresso
Salone
Camera Andrea
Camera Gregorio
Camera matrimoniale
Cucina
Bagno
Cantina
Balcone

Le stanze devono essere modificabili.

Ogni dispositivo deve poter aggiungere nuove stanze al volo.

Esempio:

1. l’utente sta associando un mobile;
2. non trova la stanza “Balcone”;
3. preme “Aggiungi nuova stanza”;
4. scrive “Balcone”;
5. la stanza viene salvata;
6. può essere usata subito.

L’elenco delle stanze non deve essere rigido.

⸻

8. Mobili / contenitori

L’app deve gestire mobili e contenitori come oggetti padre.

Esempi:

Libreria 1
Armadio Andrea
Letto Andrea
Cassettiera Gregorio
Mobile bagno
Scaffale cantina
Contenitore cucina

Ogni mobile / contenitore deve avere:

* codice QR;
* nome;
* stanza di destinazione;
* note eventuali.

Corrado può precaricare alcuni mobili dal Mac.

Durante il lavoro sul campo deve essere sempre possibile aggiungere un nuovo mobile.

⸻

9. Scatoloni

Ogni scatolone deve avere:

* codice QR;
* mobile / contenitore padre;
* stanza di destinazione;
* contenuto;
* note eventuali.

La stanza dello scatolone viene normalmente ereditata dal mobile / contenitore padre.

Esempio:

Mobile padre: Libreria 1
Stanza mobile: Ingresso
Scatolone: 0002
Destinazione scatolone: Ingresso

Il contenuto dello scatolone deve essere sempre modificabile.

Il mobile associato allo scatolone deve essere sempre modificabile.

Se cambia il mobile associato, l’app deve aggiornare o proporre di aggiornare la stanza dello scatolone in base alla stanza del nuovo mobile.

⸻

10. Inventario

L’app deve avere una schermata Inventario.

L’inventario serve per consultare, correggere e controllare il lavoro fatto.

Deve mostrare:

* elenco mobili / contenitori;
* elenco scatoloni;
* relazione mobile → scatoloni;
* stanza di destinazione;
* contenuto degli scatoloni;
* codice QR associato.

Vista ideale:

Ingresso
  Libreria 1 - codice 0001
    0002 - libri di matematica
    0003 - romanzi
    0004 - documenti
Camera Andrea
  Letto Andrea - codice 0021
    0022 - lenzuola e cuscini
    0023 - coperte

Azioni necessarie:

* cerca per codice;
* cerca per contenuto;
* filtra per stanza;
* filtra per mobile;
* modifica mobile;
* modifica stanza mobile;
* modifica scatolone;
* modifica contenuto scatolone;
* modifica associazione scatolone-mobile;
* eliminare o correggere registrazioni errate con conferma.

⸻

11. Database personale e database master

L’app deve distinguere tra:

* database personale;
* database master.

11.1 Database personale

È il database presente su ogni iPhone durante il lavoro.

Ogni familiare registra i propri codici sul proprio iPhone.

Esempio:

Andrea registra codici 0021-0040.
Gregorio registra codici 0041-0060.
Alessandra registra codici 0061-0080.

Ogni iPhone può esportare il proprio lavoro.

11.2 Database master

Il database master viene creato sul Mac di Corrado.

Corrado riceve i file esportati dagli iPhone.

Corrado importa e unisce i dati.

Alla fine, il Mac contiene il database completo.

Corrado esporta il database completo e lo manda agli iPhone.

Gli iPhone importano il database completo prima dell’arrivo nella casa nuova.

⸻

12. Importazione ed esportazione

L’app deve avere una schermata Importa / Esporta.

Funzioni richieste:

1. Esporta il mio lavoro
2. Importa e unisci nel master
3. Importa database completo
4. Backup di sicurezza

12.1 Esporta il mio lavoro

Usata da ogni iPhone.

Produce un file JSON contenente i dati registrati su quel dispositivo.

Esempio:

smartmove-andrea.json
smartmove-gregorio.json
smartmove-alessandra.json

12.2 Importa e unisci nel master

Usata dal Mac di Corrado.

Quando Corrado importa un file, l’app deve controllare ogni codice.

Se il codice non esiste nel master:

aggiungi il codice importato

Se il codice esiste già:

Il codice 0021 esiste già.
Vuoi mantenere quello attuale o sostituirlo con quello importato?
[ Mantieni attuale ]
[ Sostituisci con importato ]

L’app non deve mai sovrascrivere in silenzio.

Corrado deve poter decidere controllando fisicamente.

12.3 Importa database completo

Usata dagli iPhone quando Corrado distribuisce il database finale.

Questa funzione può sostituire il database locale, ma prima deve creare un backup automatico.

Messaggio richiesto:

Sto per sostituire il database locale con il database completo importato.
Prima verrà creato un backup.
Vuoi procedere?

12.4 Backup di sicurezza

Prima di ogni importazione importante, l’app deve salvare una copia di sicurezza.

Il backup deve permettere il ripristino in caso di errore.

⸻

13. Modificabilità dei dati

L’app deve permettere sempre la correzione dei dati.

Deve essere possibile:

* modificare nome mobile;
* modificare stanza mobile;
* modificare note mobile;
* modificare contenuto scatolone;
* modificare mobile associato allo scatolone;
* modificare stanza dello scatolone;
* correggere un codice associato per errore;
* eliminare una registrazione sbagliata con conferma.

Questo è necessario perché durante un trasloco le decisioni cambiano.

⸻

14. Inserimento manuale codice

La scansione QR è il metodo principale.

Ma l’app deve avere sempre un’alternativa:

Inserisci codice manualmente

Questo serve se:

* la fotocamera non funziona;
* il QR è rovinato;
* la luce è scarsa;
* il browser blocca la scansione;
* l’utente vuole cercare rapidamente un codice.

Il codice inserito manualmente deve seguire lo stesso flusso della scansione QR.

⸻

15. Funzioni escluse

L’app non deve gestire:

* finanza;
* timeline;
* grafici;
* spese;
* statistiche avanzate;
* utenti;
* login;
* cloud;
* sincronizzazione automatica;
* database online;
* notifiche;
* calendario;
* funzioni decorative non necessarie.

L’app deve restare centrata sul flusso:

stampa etichette
→ applica etichette
→ scansiona codice
→ associa oggetto
→ scrivi stanza a pennarello
→ esporta dati
→ unisci nel master
→ ridistribuisci database completo
→ consulta nella casa nuova

⸻

16. Principio guida

SmartMove deve servire il trasloco reale.

La parte digitale deve aiutare la parte fisica.

Il QR serve alla famiglia.

La scritta a pennarello serve ai traslocatori.

Il Mac di Corrado genera e coordina.

Gli iPhone raccolgono dati sul campo.

Il database master finale deve contenere tutto l’inventario utile nella casa nuova. 