PROMPT PER CLAUDE CODE - SmartMove

Leggi attentamente il file SPEC.md presente in questa cartella.

Devi creare una applicazione chiamata SmartMove.

L’app deve essere contenuta in un unico file:

trasloco.html

Non devi creare altri file applicativi.

⸻

Obiettivo principale

SmartMove serve a gestire un trasloco tramite etichette fisiche con QR code.

Il flusso fondamentale NON è:

creo inventario → genero QR

Il flusso corretto è:

genero e stampo etichette QR fisiche
→ applico le etichette a mobili e scatoloni
→ scansiono il codice QR
→ se il codice non esiste, lo associo a mobile o scatolone
→ scrivo a mano sull’etichetta la stanza di destinazione
→ esporto i dati
→ unisco i dati sul Mac master
→ ridistribuisco il database completo agli iPhone

Questa logica è obbligatoria.

⸻

Ruoli dell’app

SmartMove è un unico file, ma deve avere due modalità:

1. Mac master Corrado
2. iPhone lavoro famiglia

La modalità scelta deve essere salvata localmente e modificabile dalle impostazioni.

Modalità 1: Mac master Corrado

Questa modalità serve per:

* generare PDF etichette QR;
* mantenere il contatore progressivo ufficiale;
* precaricare stanze;
* precaricare mobili / contenitori;
* importare e unire i file esportati dagli iPhone;
* risolvere eventuali conflitti;
* esportare il database completo finale.

Solo questa modalità deve permettere la generazione di nuove etichette QR.

Modalità 2: iPhone lavoro famiglia

Questa modalità serve per:

* scansionare QR;
* inserire codice manualmente se la scansione non funziona;
* associare codice a mobile / contenitore;
* associare codice a scatolone;
* modificare dati;
* consultare inventario;
* esportare il proprio lavoro;
* importare il database completo finale.

Gli iPhone NON devono generare nuove etichette QR.

⸻

Requisiti tecnici

Crea una SPA locale contenuta in trasloco.html.

Usa:

* HTML;
* Tailwind CSS via CDN;
* JavaScript vanilla;
* localStorage;
* jsPDF per generare PDF etichette;
* QRious per generare QR code;
* html5-qrcode per scansione QR, se possibile;
* Web Share API se disponibile;
* fallback download file se Web Share API non è disponibile.

Non usare:

* backend;
* database online;
* cloud;
* login;
* autenticazione;
* framework JavaScript;
* build system;
* finanza;
* timeline;
* grafici;
* Chart.js;
* notifiche;
* calendario.

⸻

Database

Salva i dati in localStorage.

Usa come chiave principale:

smartmove_db

Il database deve contenere almeno:

{
  "schemaVersion": 1,
  "mode": null,
  "lastPrintedCode": 0,
  "rooms": [],
  "items": [],
  "createdAt": "",
  "updatedAt": ""
}

Gli oggetti registrati devono stare in items.

Ogni oggetto deve avere almeno:

{
  "code": "0001",
  "type": "furniture oppure box",
  "name": "",
  "room": "",
  "parentCode": null,
  "contents": "",
  "notes": "",
  "createdAt": "",
  "updatedAt": ""
}

Regole:

* type = furniture significa mobile / contenitore.
* type = box significa scatolone.
* Per i mobili / contenitori, parentCode deve essere null.
* Per gli scatoloni, parentCode deve contenere il codice del mobile / contenitore padre.
* Il campo contents è importante soprattutto per gli scatoloni e deve permettere almeno 250 caratteri.
* Il codice QR deve contenere solo il codice numerico, ad esempio 0001.

⸻

Etichette QR

La sezione Etichette deve funzionare solo in modalità Mac master Corrado.

Deve permettere di generare un PDF A4.

Ogni foglio A4 deve contenere 4 etichette A6.

Ogni foglio deve contenere 2 codici univoci, ciascuno ripetuto due volte.

Esempio:

Foglio 1:
0001    0001
0002    0002
Foglio 2:
0003    0003
0004    0004

Ogni etichetta deve contenere:

* QR code;
* codice numerico leggibile;
* spazio bianco ampio per scrivere a mano la stanza;
* dicitura breve: “Scrivi destinazione”.

Quando l’utente genera altri fogli, l’app deve partire automaticamente dal codice successivo rispetto a lastPrintedCode.

Esempio:

* se lastPrintedCode è 20;
* la stampa successiva deve partire da 0021.

⸻

Scansione e associazione

La sezione Scansiona / Associa deve essere centrale.

Quando l’utente scansiona o inserisce manualmente un codice:

1. l’app cerca il codice in items;
2. se lo trova, mostra la scheda dell’oggetto;
3. se non lo trova, apre il flusso di nuova associazione.

Se il codice non esiste, mostra:

Codice 0001 non ancora associato.
Che cosa vuoi registrare?
[ Mobile / contenitore ]
[ Scatolone ]

Se l’utente sceglie Mobile / contenitore

Chiedi:

* nome mobile / contenitore;
* stanza destinazione;
* note eventuali.

Poi salva un item con:

{
  "code": "0001",
  "type": "furniture",
  "name": "Libreria 1",
  "room": "Ingresso",
  "parentCode": null,
  "contents": "",
  "notes": ""
}

Dopo il salvataggio, mostra:

Registrato:
0001 - Libreria 1 → Ingresso
Scrivi sull’etichetta: INGRESSO

Se l’utente sceglie Scatolone

Chiedi:

* mobile / contenitore padre;
* contenuto scatolone;
* note eventuali.

La stanza dello scatolone deve essere ereditata automaticamente dal mobile padre.

Esempio:

* mobile padre: Libreria 1;
* stanza mobile: Ingresso;
* stanza scatolone: Ingresso.

Poi salva un item con:

{
  "code": "0002",
  "type": "box",
  "name": "Scatolone 0002",
  "room": "Ingresso",
  "parentCode": "0001",
  "contents": "Libri di matematica, quaderni, appunti",
  "notes": ""
}

Dopo il salvataggio, mostra:

Registrato:
0002 - Scatolone collegato a Libreria 1 → Ingresso
Scrivi sull’etichetta: INGRESSO

⸻

Stanze

L’app deve avere stanze modificabili.

Stanze iniziali consigliate:

* Ingresso
* Salone
* Camera Andrea
* Camera Gregorio
* Camera matrimoniale
* Cucina
* Bagno
* Cantina
* Balcone
* Altro

Ogni dispositivo deve poter aggiungere nuove stanze al volo, anche durante l’associazione di un mobile.

⸻

Mobili / contenitori

L’app deve permettere:

* creazione mobile / contenitore da QR;
* creazione mobile / contenitore manuale;
* modifica nome;
* modifica stanza;
* modifica note;
* visualizzazione degli scatoloni associati.

⸻

Scatoloni

L’app deve permettere:

* creazione scatolone da QR;
* associazione a mobile / contenitore;
* modifica contenuto;
* modifica mobile padre;
* modifica stanza, se necessario;
* modifica note;
* visualizzazione del contenuto tramite QR.

Il contenuto dello scatolone deve essere sempre modificabile.

⸻

Inventario

Crea una sezione Inventario.

Deve mostrare:

* mobili / contenitori;
* scatoloni;
* relazione mobile → scatoloni;
* stanza di destinazione;
* contenuto scatoloni;
* codice QR associato.

Deve permettere:

* ricerca per codice;
* ricerca per contenuto;
* filtro per stanza;
* filtro per mobile;
* modifica dei dati;
* correzione di associazioni sbagliate;
* eliminazione con conferma custom.

Non usare confirm() nativo.

Usa modali custom.

⸻

Importazione ed esportazione

Crea una sezione Importa / Esporta.

Deve contenere:

1. Esporta il mio lavoro
2. Importa e unisci nel master
3. Importa database completo
4. Backup di sicurezza

Esporta il mio lavoro

Esporta il database locale in JSON.

Il nome file deve essere leggibile, per esempio:

smartmove-export-YYYY-MM-DD-HHMM.json

Importa e unisci nel master

Funzione pensata per il Mac di Corrado.

Quando viene importato un file JSON:

* se un codice non esiste, aggiungilo;
* se un codice esiste già, non sovrascrivere in silenzio.

In caso di conflitto mostra:

Il codice 0021 esiste già.
Vuoi mantenere quello attuale o sostituirlo con quello importato?
[ Mantieni attuale ]
[ Sostituisci con importato ]

Corrado deve poter decidere.

Importa database completo

Funzione pensata per gli iPhone quando Corrado ridistribuisce il database completo finale.

Prima di sostituire il database locale, crea un backup automatico.

Mostra un messaggio chiaro:

Sto per sostituire il database locale con il database completo importato.
Prima verrà creato un backup.
Vuoi procedere?

Backup di sicurezza

Permetti di esportare e scaricare un backup JSON.

⸻

Interfaccia

L’interfaccia deve essere semplice e mobile-first.

Usa una bottom-bar con sezioni:

* Etichette
* Scansiona
* Inventario
* Importa / Esporta
* Impostazioni

In modalità iPhone lavoro famiglia, la sezione Etichette deve essere nascosta oppure visibile come funzione disabilitata con messaggio:

Funzione riservata al Mac master Corrado.

L’app deve usare:

* pulsanti grandi;
* testi chiari;
* modali custom;
* input con font-size almeno 16px;
* layout leggibile su iPhone.

⸻

Stabilità

Regole obbligatorie:

* non usare prompt() nativo;
* non usare confirm() nativo;
* non usare alert() per operazioni importanti;
* non aggiungere funzioni fuori specifica;
* non cambiare il flusso principale;
* non generare codici QR sugli iPhone;
* non introdurre cloud;
* non introdurre login;
* non introdurre backend;
* non introdurre funzioni finanziarie o timeline.

⸻

Output richiesto

Prima di scrivere codice:

1. leggi SPEC.md;
2. riassumi in massimo 15 righe cosa hai capito;
3. elenca le sezioni che creerai;
4. elenca le librerie CDN che userai;
5. conferma che non implementerai finanza, timeline, cloud, login o backend.

Poi crea o aggiorna il file:

trasloco.html

Alla fine dimmi:

1. cosa hai creato;
2. quali funzioni sono incluse;
3. quali limiti ci sono;
4. come devo testare manualmente la prima versione.

Non procedere con ulteriori miglioramenti finché non confermo che la prima versione funziona.