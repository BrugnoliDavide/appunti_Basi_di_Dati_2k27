---
tags: [basi-di-dati, sql, sql-avanzato, trigger, permessi, stored-procedure, isolamento, jdbc]
fonte: 5__SQL_avanzato.pdf (Prof. Alessandro Pellegrini)
---

# SQL avanzato — eventi, trigger, permessi, procedure, isolamento, prepared statement

> [!info] Fonte
> Slides *"SQL avanzato"* — Prof. Alessandro Pellegrini (a.pellegrini@ing.uniroma2.it). Gli esempi usano la sintassi di **MySQL**.
> Collegamenti: [[SQL - Definizione dei dati (DDL)]] · [[SQL - Interrogazioni e aggiornamenti (DML)]] · [[Gestione delle transazioni - Affidabilità]] · [[Organizzazione fisica dei dati]] (indici) · [[Esercitazione finale - Report di progetto (esempio voli)]] e [[Guida al progetto - passo passo]] (uso pratico di trigger, procedure, livelli di isolamento) · [[00 Indice|Indice]]

```mermaid
flowchart LR
  S["SQL avanzato"] --> E["Eventi temporizzati"]
  S --> F["Funzioni condizionali<br/>case, coalesce"]
  S --> I["Creazione di indici"]
  S --> C["Cursori"]
  S --> T["Trigger<br/>(basi di dati attive)"]
  S --> P["Permessi<br/>grant / revoke"]
  S --> SP["Stored procedure<br/>e transazioni"]
  SP --> L["Livelli di isolamento<br/>snapshot isolation"]
  S --> PS["Prepared statement<br/>JDBC"]
```

---

## 1. Eventi temporizzati
- Permettono di **attivare del codice SQL periodicamente** (in stile *cron job*).
- Sono **eseguiti in thread pool dedicati**.

```sql
set global event_scheduler = on;

create event if not exists `cleanup`
    on schedule
        every 2 day
        on completion preserve
    comment 'Remove old tuples'
    do
        delete from `entity` where `created_at` < (NOW() - interval 2 day)
```

*(integrazione)* `set global event_scheduler = on` attiva lo scheduler degli eventi di MySQL (senza di esso gli eventi non partono); `on completion preserve` fa sì che l'evento non venga eliminato quando la sua pianificazione termina.

---

## 2. Funzioni condizionali: `case`, `coalesce`

**`coalesce`** — restituisce il primo argomento non nullo (qui: se `Dipart` è NULL si mostra `'Ignoto'`):
```sql
select Nome, Cognome, coalesce(Dipart, 'Ignoto')
from Impiegato
```

**`case`** — sceglie un valore in base a condizioni:
```sql
select Targa,
       case Tipo
           when 'Auto' then 2.58 * KWatt
           when 'Moto' then (22.00 + 1.00 * KWatt)
           else null
       end as Tassa
from Veicolo
where Anno > 1975
```

> [!tip] Collegamento
> I valori nulli e il loro trattamento nelle interrogazioni sono discussi in [[SQL - Interrogazioni e aggiornamenti (DML)#Gestione dei valori nulli]].

---

## 3. Creazione di indici (sintassi MySQL)

```sql
CREATE [OR REPLACE] [UNIQUE|FULLTEXT|SPATIAL] INDEX
    [IF NOT EXISTS] index_name
    [index_type]
    ON tbl_name (index_col_name,...)
    [index_option]

index_type:
    USING {BTREE | HASH | RTREE}

index_col_name:
    col_name [(length)] [ASC | DESC]

index_option:
    KEY_BLOCK_SIZE [=] value
  | COMMENT 'string'
  | CLUSTERING={YES | NO}
```

- `USING BTREE | HASH | RTREE` → struttura dell'indice (B⁺-tree, hash, R-tree): vedi [[Organizzazione fisica dei dati#8. Indici ad albero]] e [[Organizzazione fisica dei dati#Hashed file]];
- `CLUSTERING={YES|NO}` → indice raggruppato o no (vedi [[Organizzazione fisica dei dati#Raggruppato / Non raggruppato]]);
- la forma base `create [unique] index` è già in [[SQL - Definizione dei dati (DDL)#Definizione degli indici]].

---

## 4. Cursori
- I cursori permettono di **iterare su una tabella**;
	- utili per **processare l'output restituito dall'invocazione di stored procedure**.

```sql
declare done int default false;
declare var_a1 varchar(45);
declare var_a2 varchar(45);
declare cur cursor for select a1, a2 from relation;
declare continue handler for not found set done = true;
open cur;
process_loop: loop
    fetch cur into var_a1, var_a2;
    if done then
        leave process_loop;
    end if;
end loop;
close cur;
```

Schema d'uso:
```mermaid
flowchart LR
  D["declare cursor<br/>+ handler not found"] --> O[open]
  O --> F["fetch into variabili"]
  F --> Q{"done?"}
  Q -- no --> F
  Q -- sì --> L["leave loop"]
  L --> C[close]
```
*(integrazione)* L'handler `continue handler for not found` scatta quando `fetch` non trova più righe: imposta `done = true` e l'esecuzione continua, così il ciclo può uscire con `leave`.

---

## 5. Trigger — basi di dati attive

### 5.1 Concetto
- Una base di dati può contenere **regole attive** (chiamate **trigger**).
- Basato sul concetto di ***event driven programming***:
	- niente di particolarmente nuovo: interrupt, Windows Message Queues, interfacce grafiche, …
- Paradigma **Evento-Condizione-Azione** (ECA):
	- **quando** un evento si verifica,
	- **se** la condizione è vera,
	- **allora** l'azione è eseguita.
- Problema: è **difficile realizzare applicazioni complesse**.

```mermaid
flowchart LR
  E["Evento<br/>(insert / update / delete)"] --> C{"Condizione<br/>vera?"}
  C -- sì --> A["Azione eseguita"]
  C -- no --> N["nessun effetto"]
```

### 5.2 Tipi di eventi: `BEFORE` e `AFTER`
- **BEFORE**
	- il trigger è considerato e possibilmente eseguito **prima** dell'evento di modifica dei dati;
	- i trigger before **possono condizionare i valori** che si stanno per inserire nel database;
	- normalmente questa modalità è usata quando si vuole **verificare una modifica prima che essa avvenga** e "**modificare la modifica**".
- **AFTER**
	- il trigger è considerato ed eseguito **dopo** l'evento.

### 5.3 Granularità degli eventi
- **Modalità statement-level** (`for each statement`)
	- il trigger viene considerato e possibilmente eseguito **solo una volta per ogni comando** che lo ha attivato, indipendentemente dal numero di tuple modificate;
	- in linea con SQL (*set-oriented*).
- **Modalità row-level** (opzione `for each row`)
	- il trigger viene considerato e possibilmente eseguito **una volta per ogni tupla modificata**;
	- scrivere trigger row-level è **più semplice**.

### 5.4 Variabili e tabelle di transizione
Dipendono dalla granularità:

| Granularità | Cosa è disponibile | Significato |
|---|---|---|
| row-level | **variabili di transizione** `old` e `new` | valore precedente / successivo alla modifica di una tupla |
| statement-level | **tabelle di transizione** `old table` e `new table` | valori precedenti / successivi delle tuple modificate dallo statement |

- `old` e `old table` **non sono presenti con l'evento `insert`**;
- `new` e `new table` **non sono presenti con l'evento `delete`**.

| Evento | `old` / `old table` | `new` / `new table` |
|---|---|---|
| `insert` | ✗ | ✓ |
| `update` | ✓ | ✓ |
| `delete` | ✓ | ✗ |

### 5.5 Un esempio: *conditioner* e *re-installer*
Regola: un aumento di salario non può superare il 20%.

**Conditioner** (agisce **prima** dell'update e della verifica di integrità):
```sql
create trigger LimitaAumenti
before update of Salario on Impiegato
for each row
when (New.Salario > Old.Salario * 1.2)
set New.Salario = Old.Salario * 1.2
```

**Re-installer** (agisce **dopo** l'update):
```sql
create trigger LimitaAumenti
after update of Salario on Impiegato
for each row
when (New.Salario > Old.Salario * 1.2)
set New.Salario = Old.Salario * 1.2
```

*(integrazione)* Il *conditioner* corregge il valore prima che venga scritto ("modifica la modifica"); il *re-installer* lascia avvenire l'update e poi reinstalla un valore ammissibile.

### 5.6 Trigger per le regole aziendali
È possibile utilizzare i trigger per implementare le **regole aziendali**:
```sql
create trigger maggiorenni
before insert on `studenti` for each row
begin
    if New.eta < 18 then
        signal sqlstate '45000';
    end if;
end
```

> [!warning] Attenzione
> In un'**applicazione a 3 livelli**, la **logica applicativa non dovrebbe essere inserita nel livello dei dati**!

### 5.7 SQL States
- Alcune procedure SQL hanno la necessità di fornire al DBMS (che eventualmente lo propagherà al client chiamante) un **codice** che fornisca informazioni sul **successo o sul fallimento** dell'esecuzione.
- Gli **SQL States** sono codici di **5 byte** (i **primi due per la classe**).

| SQLSTATE | Significato |
|---|---|
| `3F000` | invalid schema name |
| `30000` | invalid SQL statement identifier |
| `23000` | integrity constraint violation |
| `22012` | data exception: division by zero |
| `45000` | unhandled user-defined exception |

---

## 6. Permessi

### 6.1 Controllo dell'accesso
- Le basi di dati sono **condivise** e tipicamente **accessibili sulla rete**.
- Per motivi di sicurezza è necessario verificare se consentire o negare l'accesso alla base di dati.

> [!abstract] Controllo dell'accesso
> Controllare la possibilità di un **soggetto** di effettuare un'**azione** su un **oggetto**.

| Componente | Descrizione |
|---|---|
| **Soggetto** | l'entità che effettua la richiesta (processo o utente) |
| **Azione** | l'operazione richiesta (lettura, scrittura, esecuzione) |
| **Oggetto** | il bersaglio dell'azione (una tabella, una vista, una procedura) |

### 6.2 Permessi in SQL: obiettivi e caratteristiche
L'obiettivo dell'Access Control in SQL è **limitare i danni** causati da:
- applicazioni malevole;
- utenti malevoli;
- applicazioni compromesse;
- applicazioni implementate male (*exploit*);
- errori degli utenti.

Un **privilegio** è caratterizzato da:
- la **risorsa** cui si riferisce;
- l'**utente che concede** il privilegio;
- l'**utente che riceve** il privilegio;
- l'**azione** che viene permessa;
- la **trasmissibilità** del privilegio.

### 6.3 Tipi di permessi offerti da SQL

| Privilegio | Permette di… |
|---|---|
| `insert` | inserire nuovi oggetti (ennuple) |
| `update` | modificare il contenuto |
| `delete` | eliminare oggetti |
| `select` | leggere la risorsa |
| `references` | definire vincoli di integrità referenziale verso la risorsa (può limitare la possibilità di modificare la risorsa) |
| `execute` | attivare una stored procedure |

- Concetto di **ruolo**: insieme di permessi che vengono poi associati ad un utente specifico.

### 6.4 `grant` e `revoke`
**Concessione** di privilegi:
```sql
grant <Privileges | all privileges> on Resource
    to Users [ with grant option ]
```
- `grant option` specifica se il privilegio **può essere trasmesso ad altri utenti**.

**Revoca** di privilegi:
```sql
revoke Privileges on Resource from Users
```

*(integrazione)* Esempio: `grant select, update on Impiegato to Mario with grant option;` — nel progetto i ruoli ricevono tipicamente solo `execute` sulle procedure (vedi [[Esercitazione finale - Report di progetto (esempio voli)]]).

### 6.5 Principle of Least Privilege
- I soggetti del sistema devono poter accedere **soltanto alle informazioni ed alle risorse necessarie per i loro scopi legittimi**.
- **Migliore stabilità** del sistema: è più semplice testare i possibili effetti delle azioni delle applicazioni/utenti e le interazioni con altre applicazioni.
- **Migliore sicurezza** del sistema: le vulnerabilità in un'applicazione non possono essere utilizzate per compromettere il resto della macchina.
- **Facilità di dispiego**: meno privilegi sono richiesti da un'applicazione (o parte di essa), più semplice diventa il dispiegamento in un ambiente di più grandi dimensioni.

### 6.6 Need-to-know Principle
- Un utente deve poter accedere **soltanto alle informazioni richieste dalla sua funzione**, indipendentemente dal suo livello di sicurezza o da altre autorizzazioni.
- Il principio è fortemente legato ai **reali obiettivi di un'azione** che un utente compie in un determinato istante.
- Realizzazione **più complessa**:
	- necessità di **ruoli differenti per lo stesso utente**, cambiati dinamicamente;
	- può richiedere di **nascondere parte di tabelle**: utilizzo di **viste** con condizioni di selezione appositamente codificate;
	- l'**assenza di dati non deve essere distinguibile dalla non accessibilità** ai dati.

---

## 7. Stored procedure e transazioni

### 7.1 Procedure
- Una **stored procedure** contiene una **sequenza di comandi SQL precompilati** nella base di dati per consentirne una successiva invocazione.
	- **Velocità maggiore**: l'*execution plan* è già compilato.
	- Possibilità di restituire **output complessi** (result set composti da più tabelle).
	- **Svantaggio**: difficoltà di mantenere il codice sotto **controllo di versione**.
- Definizione:
```sql
create procedure <proc-name> (p1, p2, ..., pn)
begin
    -- execution code
end;
```
- Le procedure hanno **parametri in ingresso ed in uscita** (ispirato ad ADA): `in`, `out` *(e `inout`, vedi §9.4)*.

### 7.2 Un esempio con transazioni
```sql
set autocommit = 0;

create procedure `procedure_name`(in input varchar(45), out output varchar(128))
begin
    declare exit handler for sqlexception
    begin
        rollback; -- rollback any changes made in the transaction
        resignal; -- raise again the sql exception to the caller
    end;

    set transaction isolation level repeatable read;
    start transaction;
    ... -- SQL Commands
    if ... then
        signal sqlstate '45001' set message_text = "Si è verificato un errore";
    end if;
    ... -- SQL Commands
    commit;
end
```
Elementi da notare:
- `declare exit handler for sqlexception` → in caso di errore si esegue `rollback` (annulla le modifiche della transazione) e `resignal` (rilancia l'eccezione al chiamante);
- il **livello di isolamento** si fissa **prima** di `start transaction`;
- `signal sqlstate '45001' set message_text = …` solleva un errore definito dall'utente (vedi [[#5.7 SQL States]]);
- per i concetti di transazione, `commit`/`rollback` e proprietà ACID → [[Gestione delle transazioni - Affidabilità]].

---

## 8. Livelli di isolamento

> [!info] Contesto
> L'**isolamento** (la "I" di ACID, vedi [[Gestione delle transazioni - Affidabilità#2.3 Isolamento (I)]]) può essere **rilassato** per guadagnare concorrenza: ogni livello ammette alcune anomalie.
> Teoria del controllo di concorrenza (anomalie, VSR/CSR, 2PL stretto, lock di predicato, timestamp) e realizzazione dei livelli → [[Gestione delle transazioni - Concorrenza#11. Livelli di isolamento in pratica]].

### 8.1 READ UNCOMMITTED
- Gli statement `SELECT` sono eseguiti in **modalità non bloccante**, ma è possibile che venga utilizzata una versione precedente di una riga: le letture possono **non essere coerenti** (**dirty read**).
- Il fenomeno si verifica poiché una transazione può **leggere dati da una riga aggiornata da un'altra transazione che non ha ancora eseguito il commit**.

**Dirty read** — T1 legge un valore scritto da T2 che poi viene annullato:

| T1 | T2 |
|---|---|
| | `UPDATE users SET age = 21 WHERE id = 1;` |
| `SELECT age FROM users WHERE id = 1;` *(legge 21)* | |
| | `ROLLBACK;` |

*(T1 ha letto un valore — 21 — che non è mai stato confermato.)*

### 8.2 READ COMMITTED
- Il DBMS acquisisce un **lock per ogni dato letto o scritto**.
	- I lock dei dati **scritti** sono mantenuti **fino alla fine della transazione**;
	- i lock dei dati **letti** sono rilasciati **alla fine della singola lettura**.
- Possono verificarsi anomalie di tipo **unrepeatable read**.

**Unrepeatable read** — due letture dello stesso dato nella stessa transazione danno risultati diversi:

| T1 | T2 |
|---|---|
| `SELECT * FROM users WHERE id = 1;` | |
| | `UPDATE users SET age = 21 WHERE id = 1;` |
| | `COMMIT;` |
| `SELECT * FROM users WHERE id = 1;` *(valore diverso)* | |
| `COMMIT;` | |

### 8.3 REPEATABLE READ
- Vengono mantenuti i **lock sia dei dati letti sia di quelli scritti fino alla fine della transazione**.
- **Non** vengono però gestiti i **range lock**: possono verificarsi anomalie di tipo **phantom read**.
- Le phantom read sono associate ad **inserimenti che avvengono in concorrenza**.
- Nelle versioni più nuove di **InnoDB** è il **livello di isolamento predefinito**.

**Phantom read** — la stessa interrogazione su un intervallo restituisce una riga "fantasma" in più:

| T1 | T2 |
|---|---|
| `SELECT * FROM users WHERE age BETWEEN 10 AND 30;` | |
| | `INSERT INTO users(id, name, age) VALUES (3, 'Bob', 27);` |
| | `COMMIT;` |
| `SELECT * FROM users WHERE age BETWEEN 10 AND 30;` *(compare Bob)* | |
| `COMMIT;` | |

### 8.4 SERIALIZABLE
- **Tutti i lock** vengono mantenuti **fino alla fine della transazione** e, ogni volta che una `SELECT` utilizza uno specificatore `WHERE`, viene acquisito anche il **range lock**.

### 8.5 Riepilogo
*(integrazione: tabella riassuntiva costruita dalle definizioni precedenti)*

| Livello | Lock in lettura | Lock in scrittura | Range lock | Dirty read | Unrepeatable read | Phantom read |
|---|---|---|---|---|---|---|
| READ UNCOMMITTED | no (lettura non bloccante) | — | no | possibile | possibile | possibile |
| READ COMMITTED | fino a fine lettura | fino a fine transazione | no | no | possibile | possibile |
| REPEATABLE READ | fino a fine transazione | fino a fine transazione | no | no | no | possibile |
| SERIALIZABLE | fino a fine transazione | fino a fine transazione | sì | no | no | no |

### 8.6 Quale scegliere?
1. Per molte applicazioni, la maggior parte delle transazioni può essere costruita in modo da **non richiedere livelli di isolamento molto alti** (ad esempio `SERIALIZABLE`), riducendo l'**overhead dovuto ai lock**.
2. Lo sviluppatore deve accertarsi con cautela che le modalità di accesso delle transazioni **non causino bug software dovuti alla concorrenza** e al rilassamento dei livelli di isolamento.
3. Se si utilizzano unicamente alti livelli di isolamento, la **probabilità di deadlock cresce notevolmente**.

### 8.7 Effetti della contesa sui lock
Grafico *"Example Symptoms of Lock Contention"*: **throughput** (richieste/minuto) in funzione del numero di **sessioni concorrenti**.

| Sessioni concorrenti | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10–14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Richieste/minuto (≈) | 10 | 20 | 29 | 38 | 42 | 43 | 40 | 35 | 31 | 29 | 28 | 27 | 25 | 23 | 21 | 19 | 17 | 15 | 13 | 11 | 8 |

*(valori letti approssimativamente dal grafico)*

- Il throughput **cresce** con le sessioni fino a un **picco (~43 req/min con ~6 sessioni)**;
- poi **cala**: le transazioni passano sempre più tempo **in attesa dei lock** (contesa), si stabilizza (~29) tra 10 e 14 sessioni e poi **degrada** fino a ~8 req/min con 25 sessioni.

> [!important] Morale
> Aumentare la concorrenza oltre un certo punto **peggiora** le prestazioni se le transazioni contendono gli stessi lock: da qui l'interesse per livelli di isolamento più bassi o per lo **snapshot isolation**.

### 8.8 Snapshot Isolation
- Un'**alternativa agli schemi di locking**.
- Garantisce che **tutte le letture in una transazione osservano una fotografia coerente** del database.
- Tipicamente implementato con **Multiversion Concurrency Control (MVCC)**:
	- quando viene scritta una nuova versione dei dati, **ne viene conservata la versione precedente** (le versioni precedenti in caso di scritture multiple);
	- quando una transazione viene avviata, **acquisisce uno snapshot** dello stato del database: i dati *committed* al momento dell'avvio;
	- **tutte le letture accedono allo snapshot coerente** creato dalla transazione;
	- se una transazione tenta di aggiornare dati che sono stati **modificati e confermati da un'altra transazione dopo l'acquisizione dello snapshot**, si verifica un **conflitto di scrittura**;
	- la **seconda transazione ad andare in commit viene abortita**.

### 8.9 REPEATABLE READ e snapshot isolation
- In **MySQL**, il livello `REPEATABLE READ` **utilizza lo snapshot isolation**:
	- **molto meno costoso** rispetto alle strategie di locking, **aumenta il livello di concorrenza**.
- La **prima lettura** in una transazione definisce il **punto di snapshot**.
- Tutte le letture successive utilizzeranno quello snapshot.
- Problema: RR dovrebbe consentire di implementare **scritture dipendenti da letture**… ma è vero con snapshot isolation?

### 8.10 Anomalia *write skew*
Due transazioni prelevano 50 dallo stesso conto, ciascuna dopo aver controllato il saldo sul proprio snapshot:

| T1 | T2 |
|---|---|
| `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;` | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;` |
| `START TRANSACTION;` | `START TRANSACTION;` |
| `SELECT balance INTO @bal FROM accounts WHERE id = 1;` | `SELECT balance INTO @bal FROM accounts WHERE id = 1;` |
| `IF @bal >= 50 THEN UPDATE accounts SET balance = balance - 50 WHERE id = 1; END IF;` | `IF @bal >= 50 THEN UPDATE accounts SET balance = balance - 50 WHERE id = 1; END IF;` |
| `COMMIT;` | `COMMIT;` |

*(integrazione)* Entrambe leggono lo stesso saldo (es. 50) dal proprio snapshot, entrambe superano il controllo `@bal >= 50` e il conto può finire in negativo: la scrittura **dipende da una lettura ormai non più valida**.

### 8.11 `SELECT … FOR UPDATE`
- MySQL permette di utilizzare esplicitamente **letture bloccanti**:
```sql
SELECT balance INTO @bal FROM accounts WHERE id = 1 FOR UPDATE;
```
- La clausola `FOR UPDATE` assicura che la riga con `id = 1` sia **bloccata esclusivamente dalla transazione corrente fino al commit**.

> [!warning] Attenzione a mescolare letture bloccanti e non bloccanti
> Parte della transazione vede un **mondo immutabile** (quello dello snapshot), e parte **interagisce con lo stato corrente** bloccando righe:
> ```sql
> SELECT balance INTO @bal1 FROM accounts WHERE id = 1;
> SELECT balance INTO @bal2 FROM accounts WHERE id = 1 FOR UPDATE;
> ```
> I valori in `@bal1` e `@bal2` **potrebbero essere diversi**, anche se eseguiti nella stessa transazione con livello di isolamento `REPEATABLE READ`.

---

## 9. Prepared statement

### 9.1 Sicurezza nell'interazione client-DBMS
La slide mostra il celebre fumetto *xkcd* "Exploits of a Mom" (*Bobby Tables*): una scuola perde l'archivio degli studenti perché il nome di un alunno è `Robert'); DROP TABLE Students;--` e viene concatenato direttamente nella query. Morale del fumetto: **"sanitize your database inputs"**.

*(integrazione)* Se la query è costruita concatenando stringhe, ad es. `"insert into Students values ('" + nome + "');"`, il nome malevolo chiude la stringa e la parentesi, aggiunge un secondo comando (`DROP TABLE Students;`) e commenta il resto con `--`: è una **SQL injection**. I prepared statement (§9.2) la evitano perché i parametri sono trattati **sempre come dati**, mai come codice SQL.

### 9.2 Prepared statement
- Tecnica che consente di inviare al DBMS una **"query incompleta"**, ossia con dei **placeholder**:
	- `INSERT INTO score (event_id, student_id, score) VALUES (?,?,?)`
- Il DBMS **analizza, verifica e compila** tale query incompleta.
- Successivamente si possono **collegare a tale query dei parametri**.
- Quando il DBMS riceve questi parametri, **esegue la query completa** e restituisce i risultati.
	- Questa tecnica **risolve i problemi di SQL injection**;
	- può **migliorare le prestazioni** se la stessa query viene eseguita spesso dall'applicazione.

```mermaid
flowchart LR
  A["Client: query con placeholder ?"] --> B["DBMS: analisi, verifica,<br/>compilazione"]
  B --> C["Client: invio dei parametri"]
  C --> D["DBMS: esecuzione<br/>della query completa"]
  D --> E["Risultati al client"]
```

### 9.3 Prepared statement in JDBC
- `PreparedStatement` è una **classe figlia di `Statement`**;
	- deve essere creato **partendo da una connessione**.
- Passi:
	1. creazione dello statement a partire da una stringa con placeholder;
	2. inserimento dei valori;
	3. esecuzione dello statement;
	4. processamento del result set.

**Lettura**:
```java
PreparedStatement stmt = con.prepareStatement(
        "select Stipendio from Impiegato where Cognome = ?");
stmt.setString(1, "Bianchi");
ResultSet rs = stmt.executeQuery();
while (rs.next()) {
    int stipendio = rs.getInt(1);
    System.out.println("Stipendio = " + stipendio);
}
rs.close();
stmt.close();
```

**Scrittura**:
```java
String updateString =
        "update Impiegato set Stipendio = ? where Cognome = ?";
PreparedStatement updateSalary =
        con.prepareStatement(updateString);
updateSalary.setInt(1, 2500);
updateSalary.setString(2, "Bianchi");
int n = updateSalary.executeUpdate(); // n: Affected rows
updateSalary.close();
```
- I parametri si numerano **a partire da 1**; `executeQuery()` per le letture (restituisce un `ResultSet`), `executeUpdate()` per le scritture (restituisce il numero di righe coinvolte).

### 9.4 Stored procedure da JDBC: `CallableStatement`
- L'interfaccia **`CallableStatement` estende `PreparedStatement`** per invocare stored procedure.
- Il passaggio di parametri avviene **come per i prepared statement**.
- I parametri in **output** vanno registrati con `registerOutParameter()`.
- I parametri **INOUT** devono sia **ricevere un valore** sia **essere registrati**.
- Il valore dei parametri in output può essere recuperato con i metodi `getXXX()`.
- Le invocazioni (dei `getXXX()` sui parametri di output) devono avvenire **dopo aver processato le tabelle del result set**:
	- questo per garantire la **massima portabilità** verso qualsiasi DBMS.

```java
CallableStatement cs = con.prepareCall("{call proc(?,?,?)}");  // procedure escape string
cs.setString(1, "argument");
cs.setFloat(2, 1.);
cs.registerOutParameter(3, Types.NUMERIC);   // parametro 3: INOUT
cs.setFloat(3, 123.45);
ResultSet rs = cs.executeQuery();
while (rs.next()) {
    ...
}
float f = cs.getFloat(3);
```
- `"{call proc(?,?,?)}"` è la **procedure escape string** di JDBC.
