---
tags: [basi-di-dati, progetto, guida, metodo]
fonte: esercitazione_finale_report.pdf (esempio "voli") + final-example (codice "Airport", Prof. Pellegrini) + slides del corso 2k27
---

# Guida al progetto — cosa fare, come e perché (passo passo)

> [!info] Come leggere questa nota
> La nota [[Esercitazione finale - Report di progetto (esempio voli)]] è la **trascrizione** del report d'esempio. Qui invece ogni sezione del report è spiegata come un **procedimento**: *cosa* si consegna, *come* si ottiene e *perché* serve, usando sempre l'esempio del professore (compagnia aerea).
> Per il **codice** (procedure transazionali, grant, client Java/JDBC) l'esempio di riferimento è [[Esempio di codice del progetto - Airport (JDBC e stored procedure)]], riassunto nella sezione 6.
> Teoria di riferimento: [[Progettazione concettuale - Metodologia e strategie]] · [[Progettazione logica - Ristrutturazione dello schema E-R]] · [[Progettazione logica - Traduzione nel modello relazionale]] · [[Normalizzazione]] · [[Organizzazione fisica dei dati]] · [[Gestione delle transazioni - Affidabilità]] · [[00 Indice|Indice]]

```mermaid
flowchart LR
  M["1. Minimondo<br/>(testo)"] --> R["2. Analisi requisiti<br/>(testo pulito, glossario)"]
  R --> C["3. Concettuale<br/>(schema E-R)"]
  C --> L["4. Logica<br/>(volumi, costi, tabelle)"]
  L --> F["5. Fisica<br/>(SQL: tabelle, indici,<br/>trigger, procedure, utenti)"]
  F --> J["6. Implementazione<br/>(script SQL + client JDBC)"]
```

> [!important] L'idea di fondo
> Ogni fase prende in input il risultato della precedente. Gli errori fatti all'inizio (un termine ambiguo non chiarito) si propagano fino al codice SQL: per questo il report chiede di **documentare ogni decisione** e la sua motivazione.

---

## 1. Descrizione del minimondo

**Cosa**: il testo della specifica, così come ti viene dato, con le **righe numerate**.

**Come**: copialo senza modificarlo e numera le righe.

**Perché**: nella fase successiva dovrai dire "alla riga 7 il termine *tratta* è ambiguo": i numeri di riga servono a riferirsi in modo preciso al testo originale. Nell'esempio il testo è di 16 righe.

---

## 2. Analisi dei requisiti

Obiettivo: trasformare un testo in linguaggio naturale (impreciso, ridondante) in una specifica **non ambigua** da cui si possa disegnare lo schema E-R. È l'applicazione delle regole viste in [[Progettazione concettuale - Metodologia e strategie]].

### 2.1 Termini ambigui e correzioni
**Cosa**: una tabella *Linea | Termine | Nuovo termine | Motivo*.

**Come** — rileggi il testo cercando:
- **sinonimi**: parole diverse per lo stesso concetto → scegline una. Es.: *utente / cliente / prenotati* → **Cliente**; *destinazione / aeroporto* → **Aeroporto**.
- **omonimi / termini vaghi**: una parola usata per concetti diversi → separali. Es.: *aereo* è usato sia per il singolo velivolo sia per il modello → il sistema gestisce solo la **Tipologia di aereo**.
- **errori concettuali** del committente. Es.: "il cliente indica per quale **tratta** vuole prenotare" → in realtà si prenota un **volo**, cioè un'istanza della tratta in un certo giorno e orario.
- **concetti fuori dal sistema**. Es.: *acquistare* → **prenotare**, perché il sistema non gestisce pagamenti.
- **casi speciali che non lo sono**. Es.: i *charter* estivi sono solo **tratte** come le altre: non serve un concetto apposito.

**Perché**: se lasci "tratta" e "volo" confusi, nello schema E-R non saprai se la prenotazione va collegata alla tratta o al volo, e sbaglierai le cardinalità.

> [!tip] Come motivare
> Il motivo va scritto sempre (es. "a valle del contatto con il cliente si è capito che il sistema non deve gestire la singola istanza di aereo"). Se una scelta non è deducibile dal testo, dichiara l'ipotesi che hai fatto.

### 2.2 Specifica disambiguata
**Cosa**: il testo riscritto applicando tutte le sostituzioni (nell'esempio sono in grassetto).

**Perché**: è il testo "ufficiale" su cui lavorerai da qui in poi; deve contenere un solo termine per concetto.

### 2.3 Glossario dei termini
**Cosa**: tabella *Termine | Descrizione | Sinonimi | Collegamenti*.

**Come**: una riga per ogni concetto rilevante. Nei **sinonimi** metti i termini che hai eliminato al passo 2.1 (Cliente ← utente, prenotato). Nei **collegamenti** metti i concetti con cui è in relazione (Prenotazione → Cliente, Volo).

**Perché**: il glossario è una **bozza dello schema E-R**. I termini diventeranno quasi sempre entità e i "collegamenti" diventeranno associazioni. Nell'esempio sono 6 termini, e infatti lo schema finale ha 6 entità: Aeroporto, Tratta, Volo, Cliente, Prenotazione, Aereo.

### 2.4 Raggruppamento dei requisiti in insiemi omogenei
**Cosa**: per ogni concetto del glossario, l'elenco delle frasi della specifica che lo riguardano.

**Come**: prendi ogni frase e mettila sotto **tutti** i concetti che nomina. Una frase può comparire in più gruppi (es. "l'agenzia permette… di prenotare biglietti su voli operanti nelle tratte" sta in Prenotazione, Tratta, Volo e Cliente). Usa `[…]` per tagliare e `[parole]` per integrare il testo.

**Perché**: quando modelli un'entità hai sotto gli occhi tutto ciò che il testo dice su di essa. Così trovi attributi (Cliente → nome, cognome), vincoli ("non più di un biglietto per volta") e operazioni (report, inserimento voli) senza perderne nessuno.

---

## 3. Progettazione concettuale

Teoria: [[Modello Entity-Relationship]] · [[Modello ER esteso]] · [[Progettazione concettuale - Metodologia e strategie]].

### 3.1 Costruzione dello schema E-R
**Come**: parti dai gruppi del passo 2.4 e scegli una **strategia** (top-down, bottom-up, inside-out o mista). Nel report d'esempio questa parte è "omessa per brevità", ma nel tuo progetto conviene mostrare gli schemi intermedi. Per ogni concetto chiediti:
- ha **proprietà proprie** e **esistenza autonoma**? → **entità** (Aeroporto, con Città e Nazione);
- ha una sola proprietà semplice? → **attributo** di un'altra entità;
- è un **legame** tra concetti? → **associazione** (Effettua: Cliente–Prenotazione).

### 3.2 Integrazione finale — lettura dello schema d'esempio
| Elemento | Scelta | Perché |
|---|---|---|
| AEROPORTO (Città ●, Nazione) | entità con identificatore interno | in una compagnia piccola c'è un aeroporto per città |
| TRATTA, id. esterno **Da + A** | entità **debole** identificata dai due aeroporti | una tratta *è* la coppia (partenza, arrivo); due associazioni distinte Da e A, ciascuna (1,1) dal lato tratta |
| VOLO, id. **Codice + Giorno + tratta** | entità debole rispetto a TRATTA, (1,1) su COPERTA DA | lo stesso codice volo si ripete ogni giorno: serve il giorno per distinguere le istanze |
| TRATTA (1,N) su COPERTA DA | ogni tratta ha almeno un volo | le tratte esistono perché sono servite |
| CLIENTE, id. **Nome + Cognome** | identificatore composto | la specifica dice che il cliente comunica solo nome e cognome (ipotesi semplificativa: niente omonimi) |
| PRENOTAZIONE (1,1)–(0,N) con CLIENTE e VOLO | una prenotazione = un cliente, un volo | "non è possibile prenotare più di un biglietto per volta" |
| AEREO (Tipo ●, Passeggeri) | è la *tipologia*, non il velivolo | deriva direttamente dalla correzione del passo 2.1 |

> [!warning] Cardinalità e identificatori cambiano il significato
> Spostare un (1,1) o un identificatore esterno cambia la realtà descritta (vedi [[Modello ER esteso]], sezione "Attenzione"). Per ogni cardinalità chiediti: "con quante istanze dell'altra entità può essere collegata **al minimo** e **al massimo** una singola istanza?"

### 3.3 Regole aziendali
**Cosa**: i vincoli che lo schema E-R **non riesce a esprimere** (vedi [[Modello ER esteso#6. Vincoli non esprimibili]]).

**Come**: rileggi i requisiti e cerca condizioni su valori o conteggi. Nell'esempio:
- un cliente non può avere più di una prenotazione per volo → sarà un **indice UNIQUE**;
- le prenotazioni non superano la capienza dell'aereo → sarà un **trigger**;
- posti dell'aereo > 0 → `UNSIGNED` / `CHECK`;
- partenza precedente all'arrivo → `CHECK` o trigger.

**Perché**: ogni regola dovrà essere **implementata** nella progettazione fisica. Scriverle qui significa preparare l'elenco di cosa controllare in SQL.

### 3.4 Dizionario dei dati
**Cosa**: tabella *Entità | Descrizione | Attributi | Identificatori* (e, se vuoi, la stessa per le associazioni).

**Perché**: è la documentazione dello schema. Chi legge deve capire ogni concetto senza guardare il disegno.

---

## 4. Progettazione logica

Teoria: [[Progettazione logica - Ristrutturazione dello schema E-R]] e [[Progettazione logica - Traduzione nel modello relazionale]].

Obiettivo: passare dallo schema E-R alle **tabelle**, facendo scelte motivate dalle **prestazioni**. Per misurarle servono due ingredienti: quanti dati ci sono (volumi) e quanto spesso li usi (operazioni).

### 4.1 Tavola dei volumi
**Cosa**: per ogni entità (E) e associazione (R), il numero di istanze attese.

**Come**: fai **ipotesi esplicite** e ricava i numeri con dei conti. Nell'esempio le ipotesi sono: dati conservati 10 anni, il 15% delle tratte coperte ogni giorno, 50 posti per aereo occupati al 50%, 60% di clienti ricorrenti.
- **Aeroporti = 20**. Le coppie ordinate possibili sono 20 × 19 = 380; le **Tratte** previste sono **300**.
- **Voli**: 300 × 15% = 45 voli/giorno; 45 × 365 × 10 ≈ **165.000**.
- **Prenotazioni**: 165.000 voli × 50 posti × 50% ≈ **4.100.000**.
- **Clienti = 500.000**. Questo valore è dato nel report; i clienti sono molti meno delle prenotazioni perché la maggior parte è ricorrente.
- **Associazioni**: un'associazione con un lato (1,1) ha tante istanze quante l'entità su quel lato. Quindi Effettua = Associata = n° prenotazioni = 4.100.000; Coperto da = Utilizza = n° voli = 165.000; Da = A = n° tratte = 300.

**Perché**: senza volumi non puoi stimare il costo delle operazioni né decidere se una ristrutturazione conviene.

### 4.2 Tavola delle operazioni
**Cosa**: *Codice | Descrizione | Frequenza*.

**Come**: estrai dai requisiti **ogni azione** degli utenti e raggruppala per ruolo:
- **AG** = agenzia/segreteria: lista voli, registra prenotazione, report prenotazioni;
- **AM** = amministrazione: registra volo, report occupazione;
- **L** = login.

Stima la frequenza in modo ragionevole e, se puoi, verificala contro i volumi.

> [!warning] Controllo di coerenza
> Nell'esempio le prenotazioni sono 340/giorno, ma 4.100.000 prenotazioni in 10 anni farebbero circa 4.100.000 / 3.650 ≈ 1.120 al giorno. Nel tuo progetto conviene che volumi e frequenze tornino tra loro.

**Perché**: le codifiche (AG1, AM2…) verranno riusate tal quali per **stored procedure** e **privilegi** nella fase fisica. Le frequenze servono a pesare i costi.

### 4.3 Costo delle operazioni
**Come**: per ogni operazione importante, conta gli **accessi** a entità e associazioni (tavola degli accessi), poi moltiplica per la frequenza.

Esempio **AG1 – Lista voli** sullo schema E-R non ristrutturato. Per mostrare ogni volo con le città bisogna:
- leggere tutti i Voli (165.000);
- per ciascuno, seguire Coperta da (165.000) fino alla Tratta (165.000);
- dalla Tratta seguire Da e A (165.000 + 165.000) fino ai due Aeroporti (2 × 165.000 = 330.000).

Totale per esecuzione: 1.155.000 accessi; × 500 esecuzioni/giorno = **577.500.000 accessi/giorno**.

**Accorpando** Tratta (e i dati di partenza/arrivo) dentro Volo si legge solo Volo: 165.000 × 500 = **82.500.000** accessi/giorno. Il risparmio è di **495.000.000** accessi/giorno.

**Perché**: è la **giustificazione quantitativa** delle scelte di ristrutturazione. Il professore vuole vedere il numero, non un "conviene".

### 4.4 Ristrutturazione e schema logico
**Cosa**: lo schema relazionale finale, con chiavi primarie sottolineate, tipi e chiavi esterne.

**Come** — procedi nell'ordine delle slide:
1. **analisi delle ridondanze**: tenerle o no, in base ai costi;
2. **eliminazione delle generalizzazioni**: qui non ce ne sono;
3. **partizionamento/accorpamento** di entità e associazioni. Nell'esempio:
   - **Tratta accorpata in Volo**: Volo contiene CittaPart, CittaArr (FK → Aeroporto) e gli orari. Perché: risparmio calcolato al passo 4.3, e le tratte sono fisse (non si aggiornano mai), quindi la ridondanza non crea problemi di aggiornamento.
   - **Cliente accorpato in Prenotazione**: Nome e Cognome diventano colonne di Prenotazione. Perché: del cliente interessa solo il nome, e non c'è un'operazione che lavori sui clienti da soli.
   - **Aereo** resta tabella a sé: ha solo 5 righe e Volo lo referenzia con TipoAereo (FK).
4. **scelta degli identificatori primari**. Volo: (idVolo, Giorno). Prenotazione: codice artificiale `INT AUTO_INCREMENT`, più semplice di una chiave composta.
5. **traduzione** in tabelle, secondo le regole di [[Progettazione logica - Traduzione nel modello relazionale]].

Risultato:
- Aeroporto(<u>Citta</u>, Nazione)
- Aereo(<u>TipoAereo</u>, NumPasseggeri)
- Volo(<u>idVolo</u>, <u>Giorno</u>, CittaPart, OraPart, CittaArr, OraArr, TipoAereo)
- Prenotazione(<u>codice</u>, idVolo, Giorno, Nome, Cognome)

### 4.5 Normalizzazione
**Cosa**: verificare le forme normali (vedi [[Normalizzazione]]) e **dichiarare** l'esito.

**Come**: cerca le dipendenze funzionali che non partono da una chiave.
- In **Volo**, (CittaPart, CittaArr) determina i dati della tratta, che si ripetono per ogni giorno.
- In **Prenotazione**, i dati del cliente si ripetono per ogni sua prenotazione.

Queste ripetizioni causano anomalie di aggiornamento, inserimento e cancellazione.

**Perché si accetta**: è una **denormalizzazione voluta**. Si scambia la pulizia dello schema con le prestazioni (passo 4.3). Inoltre le tratte non vengono mai aggiornate, quindi l'anomalia di aggiornamento non si presenta in pratica.

> [!tip] Cosa conta per il voto
> Non è obbligatorio essere in forma normale. È obbligatorio **sapere** di non esserlo e **motivare** la scelta, come fa l'esempio.

---

## 5. Progettazione fisica

Obiettivo: il codice SQL (MySQL) che realizza schema, vincoli, operazioni e sicurezza. Teoria: [[SQL - Definizione dei dati (DDL)]], [[SQL - Interrogazioni e aggiornamenti (DML)]], [[Organizzazione fisica dei dati]], [[Gestione delle transazioni - Affidabilità]].

### 5.1 Utenti e privilegi
**Cosa**: i ruoli del database e cosa può eseguire ciascuno.

**Come**: un ruolo per ogni gruppo di operazioni della tavola 4.2 → **Login** (L1), **Agenzia** (AG1–AG3), **Amministratore** (AM1–AM2). A ciascun ruolo si dà solo il privilegio `EXECUTE` sulle **sue** stored procedure, non l'accesso diretto alle tabelle. Serve anche una tabella **Utenti** (username, password come hash MD5 in `CHAR(32)`, ruolo) per fare il login applicativo.

**Perché**: è il **principio del privilegio minimo**. Se le credenziali dell'agenzia vengono rubate, con esse non si possono inserire voli né leggere le password.

### 5.2 Strutture di memorizzazione (tabelle)
**Cosa**: per ogni tabella, *Colonna | Tipo | Attributi* (PK, NN, AI, UQ…).

**Come** — scegli i tipi in base ai dati:
- `VARCHAR(45)` per i testi;
- `DATE` e `TIME` separati (Giorno + OraPart), così l'indice per data funziona bene;
- `UNSIGNED INT` per i posti, che non possono essere negativi (regola aziendale 3);
- `INT AUTO_INCREMENT` per il codice di prenotazione;
- `NOT NULL` ovunque il dato sia obbligatorio.

**Perché**: i tipi e gli attributi realizzano già parte dei vincoli, senza scrivere codice.

### 5.3 Indici
**Come** — gli indici si usano per due scopi diversi:
1. **vincolo**: `unique_reservation` UNIQUE su (idVolo, Giorno, Nome, Cognome) realizza la regola "un cliente al massimo una prenotazione per volo". Il DBMS rifiuta da solo l'insert duplicato.
2. **prestazioni**: `departure` su (Giorno, OraPart) di Volo. AG1 cerca i voli a partire da una certa data; senza indice è una scansione di 165.000 righe 500 volte al giorno. Con un indice secondario (un B⁺-tree, vedi [[Organizzazione fisica dei dati#7. File indicizzati]]) si accede direttamente all'intervallo di date.

**Perché**: ogni indice va **motivato** da un'operazione della tavola 4.2 o da una regola aziendale. Gli indici rallentano gli inserimenti, quindi non vanno messi "a caso".

### 5.4 Trigger
**Cosa**: `Check_Prenotazione`, BEFORE INSERT su Prenotazione.

**Come funziona**, riga per riga:
1. unisce Volo e Aereo per ottenere la capienza (`NumPasseggeri`) del volo che si sta prenotando (`NEW.idVolo`, `NEW.Giorno`);
2. usa un `LEFT JOIN` con Prenotazione e `count(codice)` per contare le prenotazioni già fatte. Il LEFT JOIN serve perché un volo senza prenotazioni deve contare 0, invece di sparire dal risultato;
3. se le prenotazioni + 1 superano la capienza, `SIGNAL SQLSTATE '45001'` blocca l'insert con il messaggio "Disponibilità esaurita".

**Perché un trigger**: la regola "prenotazioni ≤ capienza" confronta righe di **tabelle diverse** e un conteggio, quindi un `CHECK` non basta. Il trigger scatta su **ogni** insert, da qualunque procedura arrivi.

### 5.5 Eventi e viste
Nell'esempio **non** sono usati. Nel report va comunque scritto ("non sono stati utilizzati eventi/viste"), così si vede che la sezione è stata considerata. Gli eventi servono, per esempio, a cancellare periodicamente i dati più vecchi di 10 anni (ipotesi 4.1); le viste servono a semplificare query ricorrenti.

### 5.6 Stored procedure e transazioni
Ogni operazione della tavola 4.2 diventa una **procedura** con lo stesso codice. Lo schema ricorrente è:

```sql
declare exit handler for sqlexception
begin
    rollback;   -- annulla tutto ciò che la transazione ha fatto
    resignal;   -- ripassa l'errore al client
end;
set transaction isolation level <livello>;
set transaction read only;   -- solo se l'operazione legge e basta
start transaction;
    ...
commit;
```

Perché questo schema: garantisce l'**atomicità** (vedi proprietà ACID in [[Gestione delle transazioni - Affidabilità]]). Se qualcosa fallisce non restano modifiche a metà, e il client sa che c'è stato un errore.

**Come si sceglie il livello di isolamento** (il punto più importante da motivare):
| Procedura | Livello | Motivo |
|---|---|---|
| AG1 Lista voli | `READ COMMITTED`, read only | è una sola lettura, mostrata all'utente; basta non vedere dati non confermati. Un livello più debole aumenta la concorrenza |
| AG2 Registra prenotazione | `SERIALIZABLE` | due agenti che prenotano l'ultimo posto in contemporanea potrebbero leggere entrambi "1 posto libero" nel trigger. Serializzando, il secondo vede la prenotazione del primo e viene respinto. Il commento nel codice ricorda che nel trigger non si può usare `FOR UPDATE` |
| AG3 Report prenotazioni | `SERIALIZABLE`, read only | il cursore legge la stessa query **due volte**: i due passaggi devono vedere gli stessi dati |
| AM1 Registra volo | nessuna transazione esplicita | è un solo `INSERT`, già atomico di suo |
| AM2 Report occupazione | `READ COMMITTED`, read only | come AG1 |

Altri costrutti da saper spiegare:
- `left join` + `count(codice)` + `having Disponibili > 0` (AG1): calcola i posti liberi e mostra solo i voli non pieni e futuri;
- `last_insert_id()` (AG2): restituisce al chiamante il codice generato dall'`AUTO_INCREMENT`, tramite il parametro `out`;
- **cursore** + `continue handler for not found` + **tabella temporanea** (AG3): scorre i voli con almeno una prenotazione. Il professore stesso avverte che questa implementazione è *subottimale* e serve solo a mostrare i costrutti; nel tuo progetto preferisci una query con join quando basta;
- **login** (L1): confronta `md5(password)` con l'hash salvato e restituisce un intero per il ruolo (1 = amministratore, 2 = agenzia, 3 = credenziali errate). Il client usa quell'intero per sapere con quale utente DB riconnettersi.

---

## 6. Implementazione: script SQL e client Java

Oltre al report si consegna il **codice**. Il modello è il progetto d'esempio "Airport" del Prof. Pellegrini, descritto per intero in [[Esempio di codice del progetto - Airport (JDBC e stored procedure)]]. Qui le scelte da imitare, con il perché.

### 6.1 Organizzazione degli script SQL
**Cosa**: script separati e numerati, eseguibili in ordine da un amministratore: `01_schema.sql` (database e tabelle), `02_procedures.sql` (procedure), `03_seed.sql` (dati d'esempio, rieseguibile per tornare allo stato iniziale), `04_grants.sql` (privilegi).

**Perché**: chi corregge deve poter ricreare il database da zero con pochi comandi. Ricaricare le procedure le elimina e le ricrea, e **con loro spariscono i grant**: per questo i grant stanno in uno script a parte da rilanciare.

### 6.2 Ogni procedura possiede la sua transazione
**Come**: è lo stesso schema del passo 5.6, con tre accorgimenti in più:
- `SET TRANSACTION ISOLATION LEVEL …` **senza** `SESSION`: vale solo per la transazione successiva e non resta sulla connessione, che verrà riusata dal pool;
- il client **non** apre transazioni proprie (`autoCommit = true`), altrimenti `SET TRANSACTION` fallisce;
- tutte le procedure bloccano le righe **nello stesso ordine** (prima la riga del volo), così non possono andare in deadlock tra loro.

### 6.3 Scelta del livello di isolamento: l'esempio "Airport"
L'esempio mostra come motivare il livello **in base al tipo di transazione**:

| Procedura | Tipo | Livello | Motivo |
|---|---|---|---|
| `book_seat` | leggi–controlla–scrivi | REPEATABLE READ + `SELECT … FOR UPDATE` / `LOCK IN SHARE MODE` | le letture bloccanti impediscono che due prenotazioni vedano entrambe "posto libero" (perdita di aggiornamento, overbooking) e che compaiano prenotazioni fantasma |
| `change_gate` | solo scritture (UPDATE + INSERT) | READ UNCOMMITTED | non legge nulla, quindi non può vedere dati sporchi; i lock in scrittura restano comunque |
| `issue_manifest` | legge e poi scrive in base a ciò che ha letto | SERIALIZABLE | in REPEATABLE READ leggerebbe uno snapshot senza lock e il manifest potrebbe non contenere una prenotazione confermata in parallelo |

> [!tip] Confronto con il report d'esempio
> Nel report dei voli il controllo della capienza è un **trigger**, e la procedura di prenotazione usa SERIALIZABLE perché nel trigger non si può usare `FOR UPDATE`. Nell'esempio "Airport" il controllo è dentro la **procedura**, che può usare le letture bloccanti e restare in REPEATABLE READ. Sono due soluzioni corrette: l'importante è spiegare quale anomalia si evita.

### 6.4 Errori applicativi
**Come**: `SIGNAL SQLSTATE '45xxx' SET MESSAGE_TEXT = '…'` per ogni condizione di errore (volo pieno, volo inesistente, check-in chiuso), e un `EXIT HANDLER` con `ROLLBACK; RESIGNAL;` che fa arrivare al client il codice originale. Si possono sfruttare anche i vincoli: una violazione di chiave esterna (errore 1452) può essere trasformata in "volo inesistente" senza fare una lettura in più.

**Perché**: il client distingue gli errori **dal codice**, non dal testo del messaggio, e li traduce in eccezioni specifiche.

### 6.5 Utente applicativo e credenziali
- Un utente del database con **solo `GRANT EXECUTE`** sulle procedure: le procedure (SQL SECURITY DEFINER) sono l'unica porta verso i dati (vedi passo 5.1).
- Le credenziali stanno in un file `config/db.properties` **escluso da git**; nel repository si mette solo `db.properties.example`.

### 6.6 Struttura del client Java
| Strato | Cosa fa nell'esempio |
|---|---|
| config | legge il file `.properties` e costruisce il pool |
| pool | riusa poche connessioni fisiche (semaforo, proxy che restituisce la connessione su `close()`, validazione con `isValid`) |
| DAO | interfacce (`BookingDao`, `FlightDao`) e implementazioni JDBC con `CallableStatement`, parametri `OUT`, lettura di più result set |
| ProcedureCaller | prende la connessione con try-with-resources, **riprova** i deadlock (errore 1213) fino a 3 volte, traduce gli SQLSTATE in eccezioni (`FlightFullException`, …) |
| DTO | `record` Java che validano l'input nel costruttore |
| Main | unico punto che crea le classi concrete; nella demo lancia 20 thread su 4 connessioni per mostrare che non c'è overbooking |

**Perché**: separare gli strati rende il codice leggibile e permette di spiegare nel report **dove** si trova ciascuna responsabilità (transazioni nel DBMS, riprova ed errori nel client).

---

## Checklist finale del report

| Sezione | Deve contenere | Collegata a |
|---|---|---|
| Minimondo | testo numerato | — |
| Requisiti | ambiguità + motivi, testo pulito, glossario, gruppi di frasi | → entità e operazioni |
| Concettuale | schema E-R, regole aziendali, dizionario dati | → regole → trigger/indici/CHECK |
| Logica | volumi (con ipotesi e conti), operazioni, costi, ristrutturazione motivata, schema relazionale, normalizzazione | → tabelle, indici |
| Fisica | utenti/privilegi, tabelle, indici motivati, trigger, eventi, viste, procedure con livello di isolamento motivato | ← codici operazione |
| Implementazione | script SQL numerati (schema, procedure, dati, grant), utente con solo `EXECUTE`, credenziali fuori dal codice, client JDBC che chiama le procedure e gestisce errori e deadlock | ← procedure e privilegi |

> [!important] Il filo rosso
> **Ogni regola aziendale** deve trovare un'implementazione (UNIQUE, UNSIGNED, trigger, CHECK). **Ogni operazione** della tavola deve diventare una procedura con un privilegio. **Ogni ristrutturazione** deve essere giustificata da un conto. Se un pezzo non è collegato agli altri, manca qualcosa.
