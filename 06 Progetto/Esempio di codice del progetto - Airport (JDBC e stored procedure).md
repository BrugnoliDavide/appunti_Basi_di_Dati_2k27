---
tags: [basi-di-dati, progetto, esempio, codice, jdbc, mariadb, transazioni, stored-procedure]
fonte: final-example (codice d'esempio "Airport", Prof. Pellegrini)
---

# Esempio di codice del progetto — "Airport" (JDBC + stored procedure transazionali)

> [!info] Fonte
> Cartella `sliedes2k27/final-example`: progetto Java + MariaDB scritto dal Prof. Pellegrini come **esempio di codice** per il progetto d'esame. Non è un report ma il codice vero: schema SQL, stored procedure, grant, dati d'esempio, client Java con DAO e connection pool, demo concorrente ed esercizi.
> Collegamenti: [[Guida al progetto - passo passo]] · [[Esercitazione finale - Report di progetto (esempio voli)]] · [[SQL avanzato - Trigger, permessi, procedure e isolamento]] · [[Gestione delle transazioni - Concorrenza]] · [[Gestione delle transazioni - Affidabilità]] · [[00 Indice|Indice]]

> [!important] Cosa insegna questo esempio
> 1. **Ogni operazione = una stored procedure che possiede la propria transazione** (imposta il livello di isolamento, fa `START TRANSACTION`, `COMMIT`/`ROLLBACK`).
> 2. Il **livello di isolamento si sceglie e si motiva per ogni procedura**: qui se ne usano tre diversi (REPEATABLE READ, READ UNCOMMITTED, SERIALIZABLE).
> 3. L'utente applicativo ha **solo `EXECUTE`** sulle procedure (least privilege).
> 4. Il client Java è strutturato a strati: **config → pool → DAO → DTO → Main**, senza credenziali nel codice.

---

## 1. Struttura del progetto

```text
final-example/
├── README.md                 istruzioni, output atteso, esercizi
├── build.sh / run.sh         compilazione ed esecuzione senza IDE
├── reset.sh                  ricarica i dati d'esempio (03_seed.sql)
├── config/db.properties.example   modello del file di connessione
├── lib/mariadb-java-client-3.5.11.jar   driver JDBC
├── sql/
│   ├── 01_schema.sql         database e tabelle
│   ├── 02_procedures.sql     le 3 stored procedure
│   ├── 03_seed.sql           dati d'esempio
│   └── 04_grants.sql         privilegi dell'utente applicativo
└── src/it/uniroma2/pellegrini/db/
    ├── Main.java             demo concorrente (3 scenari)
    ├── config/ConnectionPoolFactory.java
    ├── pool/SimpleConnectionPool.java
    ├── dao/                  BookingDao, FlightDao (interfacce)
    │   ├── JdbcBookingDao, JdbcFlightDao (implementazioni)
    │   ├── ProcedureCaller   (connessione, retry, traduzione errori)
    │   └── exceptions/       DataAccessException e sottoclassi
    └── dto/                  record Java (input/output dei DAO)
```

```mermaid
flowchart TD
  M["Main<br/>(demo, thread)"] --> D1["BookingDao / FlightDao<br/>(interfacce)"]
  D1 --> D2["JdbcBookingDao / JdbcFlightDao"]
  D2 --> PC["ProcedureCaller<br/>(retry + traduzione errori)"]
  PC --> P["SimpleConnectionPool<br/>(DataSource)"]
  P --> DB[("MariaDB<br/>database airport")]
  CF["ConnectionPoolFactory"] -->|"legge config/db.properties"| P
  D2 -. "usa" .-> DTO["DTO (record)"]
```

| Procedura | Livello di isolamento | Cosa fa |
|---|---|---|
| `book_seat` | **REPEATABLE READ** | legge la disponibilità → conta le prenotazioni → inserisce una prenotazione |
| `change_gate` | **READ UNCOMMITTED** | aggiorna il gate di un volo e registra l'evento nel log |
| `issue_manifest` | **SERIALIZABLE** | chiude il check-in restituendo **tre result set** (volo, passeggeri, storico), poi registra la chiusura nel log |

---

## 2. Setup e compilazione

Prerequisiti: **Java 16+** (servono i `record`), **MariaDB 10.6+**.

1. Come amministratore crea schema, procedure e dati:
   ```sh
   mariadb -u root -p < sql/01_schema.sql
   mariadb -u root -p < sql/02_procedures.sql
   mariadb -u root -p < sql/03_seed.sql
   ```
2. Crea l'utente applicativo (password scelta da te) e assegna i grant:
   ```sql
   CREATE USER 'airport_app'@'localhost' IDENTIFIED BY '<your-password>';
   ```
   ```sh
   mariadb -u root -p < sql/04_grants.sql
   ```
3. Copia `config/db.properties.example` in `config/db.properties` e cambia la password. Si può indicare un altro file con `-Dairport.config=/percorso/file`.

> [!warning] Grant e procedure
> Ogni volta che si ricarica `02_procedures.sql` bisogna **riassegnare i grant**: eliminare una procedura (`DROP PROCEDURE`) elimina anche i privilegi associati.

> [!warning] Credenziali
> `config/db.properties` è ignorato da git. Le credenziali **non devono mai** comparire nel codice sorgente.

File di configurazione:

```properties
db.url=jdbc:mariadb://localhost:3306/airport
db.user=airport_app
db.password=CHANGE_ME
# Connessioni fisiche del pool (volutamente meno dei thread della demo)
db.pool.maxSize=4
# Secondi massimi di attesa di una connessione libera
db.pool.maxWaitSeconds=30
```

Compilazione ed esecuzione (su Windows nel classpath si usa `;` al posto di `:`):

```sh
./build.sh   # javac --release 16 -Xlint:all -d out -cp "lib/*" -sourcepath src src/it/uniroma2/pellegrini/db/Main.java
./run.sh     # java -cp "out:lib/*" it.uniroma2.pellegrini.db.Main
```

`-sourcepath` fa compilare a `javac` tutte le classi raggiungibili da `Main`. La demo **modifica** i dati: prima di rieseguirla si ricaricano i dati d'esempio (`mariadb -u root -p airport < sql/03_seed.sql`, oppure `reset.sh <utente> <password>`).

---

## 3. Schema della base di dati (`01_schema.sql`)

Database `airport`, `CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci`, tutte le tabelle `ENGINE = InnoDB` (serve per transazioni, lock di riga e chiavi esterne). Lo script fa `DROP DATABASE IF EXISTS airport` e ricrea tutto.

```mermaid
flowchart LR
  AP[airports] -->|"origin (FK)"| FL[flights]
  AP -->|"destination (FK)"| FL
  FL -->|"flight_id (FK)"| BK[bookings]
  PA[passengers] -->|"passenger_id (FK)"| BK
  FL -->|"flight_id (FK)"| EV[flight_events]
```

| Tabella | Colonne | Vincoli |
|---|---|---|
| `airports` | `code CHAR(3)` (codice IATA, es. `'FCO'`), `name VARCHAR(100)`, `city VARCHAR(100)` | PK `code` |
| `flights` | `id INT AUTO_INCREMENT`, `flight_number VARCHAR(8)`, `origin CHAR(3)`, `destination CHAR(3)`, `departure DATETIME`, `gate VARCHAR(4)`, `capacity INT` | PK `id`; FK `origin`, `destination` → `airports(code)`; `CHECK (capacity > 0)`; `CHECK (origin <> destination)` |
| `passengers` | `id INT AUTO_INCREMENT`, `first_name`, `last_name VARCHAR(50)`, `passport_no VARCHAR(20)` | PK `id`; `UNIQUE (passport_no)` |
| `bookings` | `id INT AUTO_INCREMENT`, `flight_id INT`, `passenger_id INT`, `booked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | PK `id`; `UNIQUE (flight_id, passenger_id)`; FK → `flights`, `passengers` |
| `flight_events` | `id INT AUTO_INCREMENT`, `flight_id INT`, `event_type VARCHAR(20)`, `details VARCHAR(255)`, `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | PK `id`; `INDEX (flight_id, event_type)`; FK → `flights` |

Tutte le colonne sono `NOT NULL`. I vincoli hanno **nomi espliciti** (`pk_…`, `fk_…`, `uq_…`, `ck_…`), utili per leggere i messaggi d'errore.

```sql
CREATE TABLE bookings (
    id           INT       NOT NULL AUTO_INCREMENT,
    flight_id    INT       NOT NULL,
    passenger_id INT       NOT NULL,
    booked_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_bookings PRIMARY KEY (id),
    -- Un passeggero ha al massimo un posto su un dato volo.
    -- Questo indice (flight_id, ...) è anche quello bloccato da book_seat.
    CONSTRAINT uq_bookings_flight_passenger UNIQUE (flight_id, passenger_id),
    CONSTRAINT fk_bookings_flight    FOREIGN KEY (flight_id)    REFERENCES flights (id),
    CONSTRAINT fk_bookings_passenger FOREIGN KEY (passenger_id) REFERENCES passengers (id)
) ENGINE = InnoDB;

CREATE TABLE flight_events (
    id         INT          NOT NULL AUTO_INCREMENT,
    flight_id  INT          NOT NULL,
    event_type VARCHAR(20)  NOT NULL,
    details    VARCHAR(255) NOT NULL,
    created_at TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_flight_events PRIMARY KEY (id),
    -- Usato da book_seat / issue_manifest per cercare l'evento MANIFEST_ISSUED.
    INDEX ix_flight_events_flight_type (flight_id, event_type),
    CONSTRAINT fk_flight_events_flight FOREIGN KEY (flight_id) REFERENCES flights (id)
) ENGINE = InnoDB;
```

> [!tip] Indici con doppio scopo
> L'indice `UNIQUE (flight_id, passenger_id)` realizza la regola "un posto per passeggero per volo" **e** fornisce l'intervallo di indice su cui `book_seat` prende i *next-key lock* (§5.1). L'indice `(flight_id, event_type)` rende veloce la ricerca dell'evento `MANIFEST_ISSUED` e limita i lock a quell'intervallo. Ogni indice è motivato da un'operazione o da una regola, come chiede la [[Guida al progetto - passo passo#5.3 Indici]].

---

## 4. Dati d'esempio (`03_seed.sql`)

Lo script cancella prima le tabelle **figlie** e poi le **padri** (per le chiavi esterne), quindi riporta gli `AUTO_INCREMENT` a 1 (InnoDB usa `max(id)+1` su tabelle vuote).

```sql
DELETE FROM flight_events;
DELETE FROM bookings;
DELETE FROM flights;
DELETE FROM passengers;
DELETE FROM airports;
ALTER TABLE flight_events AUTO_INCREMENT = 1;
ALTER TABLE bookings      AUTO_INCREMENT = 1;
```

**Aeroporti**

| code | name | city |
|---|---|---|
| FCO | Leonardo da Vinci-Fiumicino | Rome |
| MXP | Malpensa | Milan |
| LHR | Heathrow | London |
| CDG | Charles de Gaulle | Paris |

**Voli** (id espliciti perché la demo usa i voli 1 e 2)

| id | flight_number | origin | destination | departure | gate | capacity |
|---|---|---|---|---|---|---|
| 1 | AZ2024 | FCO | LHR | 2027-01-15 07:30:00 | B12 | **5** (aereo piccolo: contesa!) |
| 2 | AZ0350 | FCO | CDG | 2027-01-15 09:45:00 | C03 | 180 |

**Passeggeri**: 30 informatici famosi. Gli id 1–20 sono i passeggeri "normali", gli id **21–30** sono i **passeggeri in ritardo** dello scenario 3.

| id | Nome | Passaporto | id | Nome | Passaporto |
|---|---|---|---|---|---|
| 1 | Ada Lovelace | GB1000001 | 16 | Michael Stonebraker | US1000016 |
| 2 | Alan Turing | GB1000002 | 17 | Peter Chen | US1000017 |
| 3 | Grace Hopper | US1000003 | 18 | Shafi Goldwasser | US1000018 |
| 4 | Edsger Dijkstra | NL1000004 | 19 | Ken Thompson | US1000019 |
| 5 | Barbara Liskov | US1000005 | 20 | Radia Perlman | US1000020 |
| 6 | Edgar Codd | GB1000006 | 21 | Charles Babbage | GB1000021 |
| 7 | Jim Gray | US1000007 | 22 | Hedy Lamarr | AT1000022 |
| 8 | Donald Knuth | US1000008 | 23 | Claude Shannon | US1000023 |
| 9 | Margaret Hamilton | US1000009 | 24 | John von Neumann | HU1000024 |
| 10 | Tony Hoare | GB1000010 | 25 | Kristen Nygaard | NO1000025 |
| 11 | Niklaus Wirth | CH1000011 | 26 | Ole-Johan Dahl | NO1000026 |
| 12 | Frances Allen | US1000012 | 27 | Adele Goldberg | US1000027 |
| 13 | John McCarthy | US1000013 | 28 | Dennis Ritchie | US1000028 |
| 14 | Leslie Lamport | US1000014 | 29 | Bjarne Stroustrup | DK1000029 |
| 15 | Corrado Bohm | IT1000015 | 30 | Guido van Rossum | NL1000030 |

---

## 5. Le stored procedure (`02_procedures.sql`)

> [!abstract] Regole comuni a tutte le procedure
> - **Ogni procedura possiede la sua transazione**: imposta il livello di isolamento, la avvia, fa commit o rollback. Il chiamante **non** deve avere una transazione aperta (in JDBC: lasciare `autoCommit = true`), altrimenti `SET TRANSACTION` fallisce.
> - **Ordine dei lock**: ogni procedura tocca **per prima** la riga di `flights`. Acquisire i lock nello stesso ordine ovunque **previene i deadlock** tra le procedure.
> - **Errori applicativi** con SQLSTATE di classe `'45'` ("unhandled user-defined exception"), come suggerisce lo standard SQL.

Codici d'errore usati:

| Codice | Significato | Sollevato da |
|---|---|---|
| SQLSTATE `45001` | volo pieno | `book_seat` |
| SQLSTATE `45002` | volo inesistente | tutte |
| SQLSTATE `45003` | check-in chiuso (manifest già emesso) | `book_seat`, `issue_manifest` |
| SQLSTATE `23000`, errore `1062` | passeggero già prenotato (violazione `UNIQUE`) | `book_seat` |
| errore `1452` | violazione di chiave esterna | `change_gate` (convertito in 45002) |

Gestore d'errore usato ovunque: su **qualsiasi** errore annulla l'intera transazione e **rilancia l'errore originale** (`RESIGNAL`), così il client JDBC riceve il vero SQLSTATE e il vero messaggio.

```sql
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
    ROLLBACK;
    RESIGNAL;
END;
```

> [!tip] `SET TRANSACTION` senza `SESSION`/`GLOBAL`
> `SET TRANSACTION ISOLATION LEVEL …` senza `SESSION` o `GLOBAL` vale **solo per la prossima transazione**: il livello non "contamina" la connessione, che poi torna nel pool e verrà riusata da altri.

### 5.1 `book_seat` — REPEATABLE READ con letture bloccanti

Prenota un posto **senza mai superare la capienza** (niente *overbooking*). È una transazione **leggi–controlla–scrivi**: legge capienza e numero di prenotazioni, le confronta, poi inserisce. Entrambe le letture sono **letture bloccanti**:
- `SELECT … FOR UPDATE` sulla riga del volo **serializza tutte le prenotazioni concorrenti sullo stesso volo** (fa da "mutex" sul volo);
- `SELECT … LOCK IN SHARE MODE` su `bookings` prende i **next-key lock** sull'intervallo di indice del volo, così nessuna prenotazione *fantasma* può comparire prima del `COMMIT`.

Senza letture bloccanti due transazioni potrebbero vedere entrambe "4 posti su 5 occupati" e inserire entrambe: **perdita di aggiornamento** → overbooking (vedi [[Gestione delle transazioni - Concorrenza#3.1 Perdita di aggiornamento (lost update)]] e [[SQL avanzato - Trigger, permessi, procedure e isolamento#8. Livelli di isolamento|livelli di isolamento e SELECT … FOR UPDATE]]).

```sql
CREATE PROCEDURE book_seat(IN  p_flight_id    INT,
                           IN  p_passenger_id INT,
                           OUT p_booking_id   INT,
                           OUT p_seats_left   INT)
BEGIN
    DECLARE v_capacity INT DEFAULT NULL;
    DECLARE v_closed   INT;
    DECLARE v_booked   INT;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
    START TRANSACTION;

    SELECT capacity INTO v_capacity
      FROM flights
     WHERE id = p_flight_id
       FOR UPDATE;

    IF v_capacity IS NULL THEN
        SIGNAL SQLSTATE '45002' SET MESSAGE_TEXT = 'Flight not found';
    END IF;

    -- Il check-in è chiuso quando è stato emesso il manifest (vedi issue_manifest).
    SELECT COUNT(*) INTO v_closed
      FROM flight_events
     WHERE flight_id = p_flight_id AND event_type = 'MANIFEST_ISSUED'
      LOCK IN SHARE MODE;

    IF v_closed > 0 THEN
        SIGNAL SQLSTATE '45003' SET MESSAGE_TEXT = 'Check-in is closed';
    END IF;

    SELECT COUNT(*) INTO v_booked
      FROM bookings
     WHERE flight_id = p_flight_id
      LOCK IN SHARE MODE;

    IF v_booked >= v_capacity THEN
        SIGNAL SQLSTATE '45001' SET MESSAGE_TEXT = 'Flight is full';
    END IF;

    INSERT INTO bookings (flight_id, passenger_id)
    VALUES (p_flight_id, p_passenger_id);

    SET p_booking_id = LAST_INSERT_ID();
    SET p_seats_left = v_capacity - v_booked - 1;

    COMMIT;
END //
```

Punti da notare:
- `v_capacity` parte da `NULL`: se il volo non esiste la `SELECT … INTO` non trova righe e resta `NULL` → errore `45002`.
- Il controllo sulla capienza è fatto **nella procedura** e non con un trigger come nel [[Esercitazione finale - Report di progetto (esempio voli)|report d'esempio]]: così si possono usare le letture bloccanti (`FOR UPDATE`), che nel trigger non erano utilizzabili.
- La violazione di `UNIQUE (flight_id, passenger_id)` (errore 1062) passa dal gestore generico e arriva al client come "già prenotato".
- I parametri `OUT` restituiscono l'id generato (`LAST_INSERT_ID()`) e i posti rimasti.

### 5.2 `change_gate` — READ UNCOMMITTED per una transazione di sole scritture

Sposta un volo a un nuovo gate e registra l'evento. È una transazione **di sole scritture** (`UPDATE` + `INSERT`) che devono essere **atomiche**. Non fa letture consistenti (non bloccanti), quindi **non può mai osservare dati sporchi**: il livello più debole ed economico è sicuro.

> [!important] I livelli di isolamento governano solo le LETTURE
> L'`UPDATE` prende comunque un **lock esclusivo di riga**: aspetta (ed è atteso da) le `book_seat` concorrenti sullo stesso volo. READ UNCOMMITTED non toglie i lock in scrittura.

```sql
CREATE PROCEDURE change_gate(IN p_flight_id INT,
                             IN p_new_gate  VARCHAR(4))
BEGIN
    -- Errore 1452 = violazione di chiave esterna: l'evento si riferisce a un
    -- volo inesistente. Un handler specifico ha precedenza su quello generico.
    DECLARE EXIT HANDLER FOR 1452
    BEGIN
        ROLLBACK;
        SIGNAL SQLSTATE '45002' SET MESSAGE_TEXT = 'Flight not found';
    END;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
    START TRANSACTION;

    UPDATE flights
       SET gate = p_new_gate
     WHERE id = p_flight_id;

    -- Nessun controllo di esistenza (sarebbe una lettura): se il volo non
    -- esiste l'UPDATE non tocca nulla e questo INSERT viola la chiave
    -- esterna, che l'handler 1452 trasforma in 'Flight not found'.
    INSERT INTO flight_events (flight_id, event_type, details)
    VALUES (p_flight_id, 'GATE_CHANGE', CONCAT('New gate: ', p_new_gate));

    COMMIT;
END //
```

Trucco: l'esistenza del volo **non viene letta**, ma verificata dalla **chiave esterna** di `flight_events`. Un handler per un codice d'errore specifico (`1452`) ha la precedenza sull'handler generico `SQLEXCEPTION`.

### 5.3 `issue_manifest` — SERIALIZABLE e più result set

Chiude il check-in e restituisce il manifest come **tre result set**: (1) il volo, (2) i passeggeri, (3) lo storico degli eventi. Poi registra un evento `MANIFEST_ISSUED`: da quel momento `book_seat` rifiuta nuove prenotazioni.

**Perché SERIALIZABLE.** La procedura legge (volo, prenotazioni) e poi **scrive in base a ciò che ha letto** ("check-in chiuso, N passeggeri"). In REPEATABLE READ le sue `SELECT` semplici leggerebbero uno **snapshot senza prendere lock**, e potrebbe accadere:
1. `book_seat` verifica "nessun manifest" e inserisce una prenotazione (non ancora confermata);
2. `issue_manifest` legge le prenotazioni dal suo snapshot: la nuova manca;
3. entrambe fanno commit.

Il passeggero risulta prenotato, ma il manifest che ha chiuso il check-in non lo elenca. Nessuna delle due transazioni ha visto la scrittura dell'altra: **nessun ordine seriale spiega il risultato** (anomalia di serializzazione, simile al *write skew*, vedi [[SQL avanzato - Trigger, permessi, procedure e isolamento#8.8 Snapshot Isolation|snapshot isolation e write skew]]).

In SERIALIZABLE InnoDB trasforma **ogni `SELECT` semplice in una lettura bloccante condivisa**: la prima `SELECT` aspetta qualsiasi `book_seat` che tiene la riga del volo, e nessuna prenotazione può essere aggiunta finché il manifest non fa commit.

> [!warning] Più lock condivisi = più deadlock
> I lock condivisi rendono i deadlock più probabili (es. due `issue_manifest` concorrenti sullo stesso volo). InnoDB ne abortisce una (errore **1213**) e il lato Java la **riprova** (§6.4).

```sql
CREATE PROCEDURE issue_manifest(IN p_flight_id INT)
BEGIN
    DECLARE v_flights    INT;
    DECLARE v_closed     INT;
    DECLARE v_passengers INT;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
    START TRANSACTION;

    -- Prima la riga del volo (ordine dei lock): lock condiviso in SERIALIZABLE.
    SELECT COUNT(*) INTO v_flights FROM flights WHERE id = p_flight_id;
    IF v_flights = 0 THEN
        SIGNAL SQLSTATE '45002' SET MESSAGE_TEXT = 'Flight not found';
    END IF;

    SELECT COUNT(*) INTO v_closed
      FROM flight_events
     WHERE flight_id = p_flight_id AND event_type = 'MANIFEST_ISSUED';
    IF v_closed > 0 THEN
        SIGNAL SQLSTATE '45003' SET MESSAGE_TEXT = 'Check-in is closed';
    END IF;

    SELECT COUNT(*) INTO v_passengers FROM bookings WHERE flight_id = p_flight_id;

    -- Result set 1: il volo.
    SELECT f.flight_number, o.city AS origin, d.city AS destination,
           f.departure, f.gate, f.capacity
      FROM flights f
      JOIN airports o ON o.code = f.origin
      JOIN airports d ON d.code = f.destination
     WHERE f.id = p_flight_id;

    -- Result set 2: i passeggeri.
    SELECT b.id AS booking_id, p.id AS passenger_id,
           CONCAT(p.first_name, ' ', p.last_name) AS full_name, p.passport_no
      FROM bookings b
      JOIN passengers p ON p.id = b.passenger_id
     WHERE b.flight_id = p_flight_id
     ORDER BY p.last_name, p.first_name;

    -- Result set 3: lo storico degli eventi.
    SELECT created_at, event_type, details
      FROM flight_events
     WHERE flight_id = p_flight_id
     ORDER BY id;

    INSERT INTO flight_events (flight_id, event_type, details)
    VALUES (p_flight_id, 'MANIFEST_ISSUED', CONCAT('Passengers: ', v_passengers));

    COMMIT;
END //
```

Note: `airports` è unita **due volte** con alias diversi (`o` per l'origine, `d` per la destinazione). Una `SELECT` senza `INTO` dentro una procedura produce un **result set** restituito al client.

### 5.4 Confronto dei tre livelli scelti

| Procedura | Tipo di transazione | Livello | Perché non un livello più debole | Perché non uno più forte |
|---|---|---|---|---|
| `book_seat` | leggi–controlla–scrivi | REPEATABLE READ + `FOR UPDATE` / `LOCK IN SHARE MODE` | READ UNCOMMITTED leggerebbe prenotazioni non confermate (che potrebbero essere annullate) | le letture bloccanti esplicite bastano; SERIALIZABLE bloccherebbe tutte le letture |
| `change_gate` | solo scritture | READ UNCOMMITTED | — (è già il più debole) | non fa letture consistenti: un livello più forte non cambierebbe nulla |
| `issue_manifest` | legge e poi scrive in base a ciò che legge | SERIALIZABLE | in REPEATABLE READ legge da uno snapshot senza lock → manifest incompleto | — |

---

## 6. Privilegi (`04_grants.sql`)

> [!abstract] Least privilege
> L'applicazione può **solo eseguire le procedure**. Non ha accesso diretto alle tabelle: le procedure girano con i privilegi del loro *definer* (`SQL SECURITY DEFINER`, il default), quindi sono l'**unica "porta" verso i dati**. Vedi [[SQL avanzato - Trigger, permessi, procedure e isolamento#6.5 Principle of Least Privilege]].

```sql
-- Prima crea l'utente scegliendo una password (mai committarla!):
--   CREATE USER 'airport_app'@'localhost' IDENTIFIED BY '<your-password>';
GRANT EXECUTE ON PROCEDURE airport.book_seat      TO 'airport_app'@'localhost';
GRANT EXECUTE ON PROCEDURE airport.change_gate    TO 'airport_app'@'localhost';
GRANT EXECUTE ON PROCEDURE airport.issue_manifest TO 'airport_app'@'localhost';
```

---

## 7. Il client Java

### 7.1 Configurazione: `ConnectionPoolFactory`

Costruisce il pool leggendo un file `.properties` esterno, così **nessuna credenziale compare nel codice**. Classe `final` con costruttore privato (factory statica, non istanziabile). Ogni chiave è obbligatoria: se manca o è vuota → `IllegalStateException("Missing configuration key: …")`; se il file non si legge, il messaggio suggerisce di copiare `db.properties.example`.

```java
public static SimpleConnectionPool createPool(Path configFile) {
    Properties config = load(configFile);
    return new SimpleConnectionPool(
            required(config, "db.url"),
            required(config, "db.user"),
            required(config, "db.password"),
            Integer.parseInt(required(config, "db.pool.maxSize")),
            Duration.ofSeconds(Long.parseLong(required(config, "db.pool.maxWaitSeconds"))));
}
```

### 7.2 Connection pool: `SimpleConnectionPool`

Un pool **minimale e didattico** su connessioni JDBC semplici; implementa `DataSource` e `AutoCloseable`.

- Al massimo `maxSize` connessioni in uso contemporaneamente: un **`Semaphore`** (equo, *first come first served*); chi arriva dopo aspetta al massimo `maxWait`, poi riceve `SQLTimeoutException("No connection available within …")`.
- Le connessioni fisiche sono aperte **pigramente** (solo quando servono) e tenute in una coda di connessioni libere (`ConcurrentLinkedQueue`).
- Il chiamante riceve un **proxy** (`java.lang.reflect.Proxy`): il suo `close()` **restituisce** la connessione al pool invece di chiuderla.
- Al prestito la connessione viene **validata** con `isValid(2)`: se è rotta (es. uccisa dal server) viene scartata e se ne apre una nuova. Il pool giudica la salute reale della connessione, non il tipo delle eccezioni che vi sono passate.
- Se l'apertura fallisce il permesso del semaforo viene **rilasciato** ("never lose a slot").

```java
public Connection getConnection() throws SQLException {
    if (closed) throw new SQLException("Pool is closed");
    acquirePermit();
    try {
        Connection physical = idle.poll();
        if (physical == null || !physical.isValid(VALIDATION_TIMEOUT_SECONDS)) {
            closeQuietly(physical);   // rotta (es. uccisa dal server): scartala
            physical = DriverManager.getConnection(url, user, password);
            physicalOpened.incrementAndGet();
        }
        return proxyFor(physical);
    } catch (SQLException | RuntimeException e) {
        permits.release();            // mai perdere un posto
        throw e;
    }
}
```

Alla restituzione (`giveBack`), se il chiamante ha lasciato una transazione aperta (`autoCommit = false`) il pool fa `rollback()` e rimette `autoCommit = true`; se qualcosa fallisce la connessione viene scartata; in ogni caso il permesso viene rilasciato (`finally`).

Il proxy (`ReturnOnClose`, un `InvocationHandler`):
- `close()` è **idempotente**: la prima volta restituisce la connessione, le successive non fanno nulla;
- dopo la restituzione ogni altro metodo lancia `SQLException("Connection already returned to the pool")`: impedisce i bug di *use after return*;
- `isClosed()` è vero se restituita o chiusa fisicamente;
- le eccezioni del metodo reale vengono "sbucciate" da `InvocationTargetException` e rilanciate come la `SQLException` originale.

Volutamente **assenti** (i pool reali come HikariCP li hanno): reset completo dello stato di sessione, rimozione delle connessioni inattive, rilevamento dei *leak*, metriche. I metodi di `DataSource` non necessari lanciano `SQLFeatureNotSupportedException`.

### 7.3 DAO: interfacce e implementazioni JDBC

Pattern **DAO** (*Data Access Object*): il resto del programma vede solo interfacce, senza `SQLException` né JDBC.

```java
public interface BookingDao {
    /** Prenota un posto, in modo atomico e senza overbooking.
     *  @throws FlightFullException, FlightNotFoundException,
     *          CheckInClosedException, AlreadyBookedException, DataAccessException */
    BookingResult bookSeat(BookingRequest request);
}

public interface FlightDao {
    void changeGate(GateChange change);          // FlightNotFoundException
    FlightManifest issueManifest(int flightId);  // FlightNotFoundException, CheckInClosedException
}
```

Chiamata di una procedura con parametri `IN` e `OUT` tramite `CallableStatement` (vedi [[SQL avanzato - Trigger, permessi, procedure e isolamento#9. Prepared statement|prepared statement e CallableStatement]]):

```java
private static final String CALL_BOOK_SEAT = "{call book_seat(?, ?, ?, ?)}";

public BookingResult bookSeat(BookingRequest request) {
    return caller.call(connection -> {
        try (CallableStatement cs = connection.prepareCall(CALL_BOOK_SEAT)) {
            cs.setInt(1, request.flightId());
            cs.setInt(2, request.passengerId());
            cs.registerOutParameter(3, Types.INTEGER);
            cs.registerOutParameter(4, Types.INTEGER);
            cs.execute();
            return new BookingResult(cs.getInt(3), cs.getInt(4));
        }
    });
}
```

`changeGate` è uguale, con `{call change_gate(?, ?)}` e `return null` (nessun risultato).

**Lettura di più result set** (`issue_manifest`):
- `execute()` restituisce `true` se il primo risultato è un `ResultSet`;
- `getMoreResults()` chiude il `ResultSet` corrente e passa al risultato successivo, restituendo di nuovo `true` se è un `ResultSet`;
- un risultato che non è un `ResultSet` è un *update count* (la `CALL` stessa ne produce uno alla fine); i risultati sono finiti quando `getMoreResults()` è `false` **e** `getUpdateCount()` è `-1`.

```java
int resultSetIndex = 0;
boolean isResultSet = cs.execute();
while (isResultSet || cs.getUpdateCount() != -1) {
    if (isResultSet) {
        try (ResultSet rs = cs.getResultSet()) {
            switch (resultSetIndex) {
                case 0 -> flight = readFlight(rs);
                case 1 -> passengers = readPassengers(rs);
                case 2 -> events = readEvents(rs);
                default -> throw new SQLException("Unexpected extra result set");
            }
        }
        resultSetIndex++;
    }
    isResultSet = cs.getMoreResults();
}
if (resultSetIndex != 3) throw new SQLException("Expected 3 result sets, got " + resultSetIndex);
```

Le colonne si leggono **per nome** (`rs.getString("flight_number")`), e le date con `rs.getObject("departure", LocalDateTime.class)`.

### 7.4 `ProcedureCaller`: connessione, retry e traduzione degli errori

Codice comune ai DAO: prende una connessione dal pool, esegue la chiamata, **riprova** i fallimenti transitori e **traduce** le `SQLException` in eccezioni non controllate con un significato.

```java
<T> T call(SqlWork<T> work) {
    for (int attempt = 1; ; attempt++) {
        // close() NON chiude una connessione del pool: la restituisce.
        try (Connection connection = dataSource.getConnection()) {
            return work.execute(connection);
        } catch (SQLException e) {
            if (!isTransient(e) || attempt == MAX_ATTEMPTS) {
                throw translate(e);
            }
            // La procedura ha già annullato l'intera transazione: richiamarla è sicuro.
        }
    }
}
```

- `SqlWork<T>` è un'interfaccia funzionale `T execute(Connection) throws SQLException` (permette di passare una lambda).
- **Errori transitori** (si riprova, fino a `MAX_ATTEMPTS = 3`): `1213` deadlock rilevato; `1020` "Record has changed since last read" (MariaDB con `innodb_snapshot_isolation`). Riprovare è sicuro perché la procedura ha già fatto `ROLLBACK`.
- **Traduzione** degli errori:

| Condizione | Eccezione Java |
|---|---|
| SQLSTATE `45001` | `FlightFullException` |
| SQLSTATE `45002` | `FlightNotFoundException` |
| SQLSTATE `45003` | `CheckInClosedException` |
| errore `1062` | `AlreadyBookedException` |
| qualsiasi altro | `DataAccessException("Database error: …")` |

Tutte le eccezioni estendono `DataAccessException extends RuntimeException`, che **nasconde i dettagli JDBC** a chi usa i DAO.

### 7.5 DTO (record Java)

| Record | Campi | Ruolo |
|---|---|---|
| `BookingRequest` | `flightId`, `passengerId` | input di `bookSeat`; id devono essere positivi |
| `BookingResult` | `bookingId`, `seatsLeft` | riempito dai parametri `OUT` |
| `GateChange` | `flightId`, `newGate` | input di `changeGate`; gate non vuoto e lungo al massimo 4 (`flights.gate` è `VARCHAR(4)`) |
| `FlightSummary` | `flightNumber`, `origin`, `destination`, `departure`, `gate`, `capacity` | result set 1 |
| `ManifestEntry` | `bookingId`, `passengerId`, `fullName`, `passportNo` | una riga del result set 2 |
| `FlightEvent` | `createdAt`, `type`, `details` | una riga del result set 3 |
| `FlightManifest` | `flight`, `passengers`, `events` | assemblato dai tre result set; copie difensive immutabili (`List.copyOf`) |

La **validazione dell'input** avviene nel costruttore compatto del record, prima ancora di contattare il database (es. `if (flightId <= 0 …) throw new IllegalArgumentException(…)`).

### 7.6 `Main`: la demo concorrente

`Main` è la **composition root**: l'unico punto che conosce le classi concrete. Apre il pool in un try-with-resources, crea i DAO e un `ExecutorService` con **20 thread** (più thread che connessioni del pool, 4). Alla fine ferma i thread **prima** di chiudere il pool e stampa quante chiamate sono state servite da quante connessioni fisiche.

Per massimizzare la contesa (`runAllAtOnce`) tutti i task vengono sottomessi e attendono un **`CountDownLatch`**, poi vengono liberati insieme. Ogni task restituisce un esito testuale ("booked", "rejected (flight full)", …) e alla fine si stampa un riepilogo con i conteggi.

| Scenario | Cosa succede | Risultato atteso |
|---|---|---|
| 1 — overbooking | 20 passeggeri (1–20) prenotano in contemporanea il volo 1 da **5 posti** | esattamente **5** prenotati, 15 rifiutati (volo pieno); l'ordine cambia a ogni esecuzione |
| 2 — misto | 20 prenotazioni sul volo 2 + un cambio di gate ogni 4 passeggeri (`D4`, `D8`, …, `D20`) | `booked=20, gate changed=5`, senza aggiornamenti persi né deadlock |
| 3 — chiusura check-in | passeggeri in ritardo 21–30 arrivano uno ogni 5 ms; a metà (dopo 20 ms) parte `issue_manifest` | `booked=5, manifest issued=1, rejected (check-in closed)=5`; chi è salito compare nel manifest → **"consistent"** |

Ultima riga: `--- Pool: 56 procedure calls served by 4 physical connections` (20 + 25 + 11 chiamate).

Output d'esempio (estratto):

```text
=== Scenario 1: 20 passengers, flight 1 with 5 seats ===
[pool-1-thread-18] passenger 18: booking #1, 4 seats left
[pool-1-thread-6 ] passenger  6: rejected, flight is full
--- Summary: {booked=5, rejected (flight full)=15}

=== Scenario 3: late bookings while check-in closes on flight 2 ===
[pool-1-thread-11] manifest issued for flight 2: 25 passengers, check-in closed
[pool-1-thread-7 ] passenger 26: rejected, check-in is closed
--- Late passengers booked: 5, on the manifest: 5 -> consistent

--- Manifest of AZ0350, Rome -> Paris, departure 2027-01-15T09:45, gate D20 (25/180 seats)
```

Verifica dello stato del database:

```sql
SELECT flight_id, COUNT(*) FROM bookings GROUP BY flight_id;  -- 5 e 20 + i ritardatari
SELECT * FROM flight_events;   -- 5 cambi di gate + MANIFEST_ISSUED con lo stesso conteggio
SELECT id, gate FROM flights;  -- ultimo gate confermato
```

---

## 8. Esercizi proposti dal professore

1. Rimuovere `FOR UPDATE` e `LOCK IN SHARE MODE` da `book_seat`, ricaricare `02_procedures.sql` e `04_grants.sql` ed eseguire la demo più volte. Cosa succede al volo 1? (Nei test del professore finisce con circa **6–8 prenotazioni per 5 posti**.)
2. Perché READ UNCOMMITTED sarebbe sbagliato per `book_seat`?
3. Bloccare la riga del volo **dopo** aver inserito la prenotazione: `book_seat` e `change_gate` potrebbero andare in deadlock?
4. Impostare `db.pool.maxSize=1`. Il risultato cambia? E il tempo di esecuzione?
5. Durante la demo, uccidere una connessione da una sessione di root (`SHOW PROCESSLIST;` poi `KILL <id>;`). Cosa succede alla chiamata che la stava usando, e cosa fa il pool la volta dopo che presta quella connessione?
6. Togliere la chiamata a `close()` (il try-with-resources) in `ProcedureCaller`. Cosa succede, e dopo quante chiamate?
7. Osservare l'attesa sui lock con due terminali `mariadb`: (1) `START TRANSACTION; SELECT * FROM flights WHERE id = 1 FOR UPDATE;` nel primo; (2) `CALL change_gate(1, 'Z9');` nel secondo; (3) `COMMIT;` nel primo.
8. Serve davvero SERIALIZABLE? Dopo aver ricaricato i dati, in un terminale simulare una `book_seat` in corso:
   ```sql
   START TRANSACTION;
   SELECT capacity FROM flights WHERE id = 2 FOR UPDATE;
   SELECT COUNT(*) FROM flight_events
    WHERE flight_id = 2 AND event_type = 'MANIFEST_ISSUED' LOCK IN SHARE MODE;
   INSERT INTO bookings (flight_id, passenger_id) VALUES (2, 30);
   ```
   In un altro terminale `CALL issue_manifest(2);` (resta in attesa), poi `COMMIT;` nel primo. Guido van Rossum compare nel manifest? Ripetere con `issue_manifest` in REPEATABLE READ e confrontare il manifest con `SELECT * FROM bookings` e con l'evento `MANIFEST_ISSUED`: in alcune esecuzioni REPEATABLE READ mostra **zero passeggeri** anche se la prenotazione è confermata.

### 8.1 Spunti di soluzione *(integrazione)*

| # | Risposta sintetica |
|---|---|
| 1 | Senza letture bloccanti, in REPEATABLE READ ogni transazione legge il conteggio dal proprio snapshot: più transazioni vedono "posti liberi" e inseriscono tutte → **perdita di aggiornamento**/fantasma, overbooking. |
| 2 | Leggerebbe prenotazioni **non confermate** (lettura sporca): se quelle transazioni fanno rollback, un passeggero viene rifiutato per un posto che in realtà è libero. Inoltre senza lock il problema dell'esercizio 1 resta. |
| 3 | Sì: `book_seat` terrebbe il lock su `bookings` e chiederebbe quello su `flights`, mentre `change_gate` tiene `flights` (UPDATE) — l'ordine dei lock non sarebbe più lo stesso → **attesa circolare**. Per questo tutte le procedure toccano prima `flights`. |
| 4 | Il risultato logico non cambia (la correttezza dipende dai lock nel DBMS, non dal numero di connessioni); il tempo aumenta perché le chiamate vengono eseguite una alla volta e i thread aspettano il semaforo. |
| 5 | La chiamata in corso fallisce con una `SQLException` non transitoria → `DataAccessException`; la transazione lato server viene annullata. Al prestito successivo `isValid()` rileva la connessione morta, il pool la scarta e ne apre una nuova. |
| 6 | Le connessioni non tornano mai al pool: i permessi del semaforo si esauriscono dopo `maxSize` (4) chiamate, poi le richieste attendono `maxWaitSeconds` e falliscono con `SQLTimeoutException`. |
| 7 | `change_gate` resta bloccata sul lock esclusivo della riga finché il primo terminale non fa `COMMIT`: anche in READ UNCOMMITTED le scritture prendono lock. |
| 8 | In SERIALIZABLE `issue_manifest` aspetta il lock e poi vede la prenotazione: Guido van Rossum è nel manifest. In REPEATABLE READ legge da uno snapshot: la prenotazione può mancare (anomalia di serializzazione descritta in §5.3). |

---

## 9. Cosa riusare nel proprio progetto

> [!tip] Checklist ricavata dall'esempio
> - Script SQL separati e numerati: **schema → procedure → dati → grant**; lo schema si può ricreare da zero.
> - Vincoli con nome, `CHECK` per le regole semplici, `UNIQUE` per le regole "al massimo uno", indici motivati dalle procedure.
> - Ogni procedura: `EXIT HANDLER` con `ROLLBACK; RESIGNAL;`, `SET TRANSACTION ISOLATION LEVEL …` (non di sessione), `START TRANSACTION`, `COMMIT`.
> - Livello di isolamento **scelto e motivato per ciascuna procedura** (commento nel codice + riga nel report), con letture bloccanti dove serve.
> - Stesso **ordine dei lock** in tutte le procedure; retry lato client sui deadlock (1213).
> - Errori applicativi con `SIGNAL SQLSTATE '45xxx'`, tradotti nel client in eccezioni specifiche.
> - Utente applicativo con **solo `GRANT EXECUTE`** sulle procedure; credenziali in un file di configurazione fuori dal controllo di versione.
> - Client JDBC: `CallableStatement`, parametri `OUT`, più result set, `autoCommit` lasciato a `true`, try-with-resources per chiudere sempre statement e connessioni.
