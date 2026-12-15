---
tags: [basi-di-dati, transazioni, acid, affidabilita, log, recovery, checkpoint, dump]
fonte: lect11BDgestTransazioniAffidab2627.pdf (Prof. V. de Nitto Personè)
---

# Gestione delle transazioni — Affidabilità

> [!info] Fonte
> Slides *"Gestione delle transazioni — affidabilità"* — Prof. Vittoria de Nitto Personè (a.a. 2026/27).
> Collegamenti: [[Buffer Manager]] (primitive fix, unfix, force; politiche steal/force) · [[Organizzazione fisica dei dati#1. Architettura di un DBMS]] · [[SQL - Interrogazioni e aggiornamenti (DML)]] (istruzioni `update`) · [[Modello relazionale]] (vincoli di integrità) · [[00 Indice|Indice]]

---

## 1. Transazioni

> [!abstract] Transazione
> Parte di programma caratterizzata da un **inizio** (*begin-transaction*, `start transaction` in SQL), una **fine** (*end-transaction*, **non esplicitata in SQL**) e al cui interno deve essere eseguito **una e una sola volta** uno dei seguenti comandi:
> - `commit work` per **terminare correttamente**;
> - `rollback work` per **abortire** la transazione.

> [!abstract] Sistema transazionale
> Un **sistema transazionale (OLTP)** è in grado di definire ed eseguire transazioni per conto di un certo numero di **applicazioni concorrenti**.

### 1.1 Una transazione in SQL
Trasferimento di 10 dal conto 12345 al conto 55555 (`start transaction` è **opzionale**):
```sql
start transaction;            -- opzionale
update ContoCorrente
   set Saldo = Saldo - 10
 where NumeroConto = 12345;
update ContoCorrente
   set Saldo = Saldo + 10
 where NumeroConto = 55555;
commit work;
```

### 1.2 Una transazione con varie decisioni
La transazione decide se confermare o annullare in base al saldo risultante:
```sql
start transaction;
update ContoCorrente
   set Saldo = Saldo + 10 where NumConto = 12202;
update ContoCorrente
   set Saldo = Saldo - 10 where NumConto = 42177;
select Saldo into A
  from ContoCorrente
 where NumConto = 42177;
if (A >= 0) then commit work
            else rollback work;
```

### 1.3 Transazioni e programmi applicativi
Un **programma applicativo** può contenere **più transazioni**, eseguite in sequenza: ogni transazione è delimitata da `begin` ed `end` e racchiude le proprie **azioni**.
```mermaid
flowchart TB
  subgraph PA[Programma applicativo]
    direction TB
    subgraph T1[Transazione T1]
      b1[begin T1] --> a1[azioni] --> e1[end T1]
    end
    subgraph T2[Transazione T2]
      b2[begin T2] --> a2[azioni] --> e2[end T2]
    end
    e1 --> b2
  end
```

---

## 2. Proprietà ACID

Le transazioni godono delle proprietà **A**tomicità, **C**onsistenza, **I**solamento, **D**urabilità (persistenza).

### 2.1 Atomicità (A)
- Una transazione è una **unità atomica di elaborazione**.
- **Non può lasciare la base di dati in uno stato intermedio**:
	- un **guasto o un errore prima del commit** deve causare l'**annullamento (UNDO)** delle operazioni eventualmente svolte;
	- un **guasto o errore dopo il commit** non deve avere conseguenze; se necessario vanno **ripetute (REDO)** le operazioni.
- **Esito**:
	- **Commit** = caso "normale" e più frequente (es. `if (A>=0) then commit work`);
	- **Abort** (o **rollback**), es. `else rollback work`:
		- richiesto **dall'applicazione** = **suicidio**;
		- richiesto **dal sistema** (violazione dei vincoli, concorrenza, incertezza in caso di fallimento) = **omicidio**.

### 2.2 Consistenza (C)
- La transazione **rispetta i vincoli di integrità**.
- Conseguenza:
	- se lo **stato iniziale** è corretto,
	- anche lo **stato finale** è corretto.

**Stati di una base di dati**: l'insieme degli stati possibili è diviso in stati che **soddisfano i vincoli** e stati che **violano i vincoli**. Durante la transazione la base di dati può attraversare stati intermedi che violano i vincoli, ma lo stato iniziale e quello finale devono soddisfarli.
```mermaid
flowchart LR
  S1((S1)) --> S2((S2)) --> S3((S3)) --> S4((S4))
  S5((S5)) --> S6((S6)) --> S7((S7))
  subgraph OK[Soddisfano i vincoli]
    S1
    S4
    S7
  end
  subgraph KO[Violano i vincoli]
    S2
    S3
    S5
    S6
  end
```
*(rappresentazione schematica della figura delle slides: le sequenze di stati partono e terminano nella zona dei vincoli soddisfatti, passando eventualmente per stati intermedi che li violano)*

### 2.3 Isolamento (I)
- La transazione **non risente degli effetti delle altre transazioni concorrenti**:
	- l'esecuzione concorrente di una collezione di transazioni deve produrre un **risultato che si potrebbe ottenere con una esecuzione sequenziale**.
- Conseguenza: una transazione **non espone i suoi stati intermedi**;
	- altrimenti si potrebbe generare un **"effetto domino"**.
- Livelli di isolamento SQL (READ UNCOMMITTED … SERIALIZABLE), anomalie e snapshot isolation → [[SQL avanzato - Trigger, permessi, procedure e isolamento#8. Livelli di isolamento]].
- Come il DBMS garantisce l'isolamento (anomalie, serializzabilità, lock e 2PL, timestamp) → [[Gestione delle transazioni - Concorrenza]].

### 2.4 Durabilità o persistenza (D)
- Gli effetti di una transazione andata in **commit non vanno perduti** ("**durano per sempre**"), anche in presenza di guasti.
	- "**Commit**" significa **impegno**.

### 2.5 Quale modulo del DBMS garantisce ciascuna proprietà
```mermaid
flowchart TB
  subgraph GAI[Gestore degli accessi e delle interrogazioni]
    direction TB
    Q[Gestore di interrogazioni e aggiornamenti] --> MA[Gestore dei metodi d'accesso]
    MA --> BUF[Gestore del buffer]
    BUF --> MS[Gestore della memoria secondaria]
    MS --> M[(Memoria secondaria)]
  end
  subgraph GT[Gestore delle transazioni]
    direction TB
    T[Gestore delle transazioni]
    CC["Gestore della concorrenza — I"]
    AF["Gestore dell'affidabilità — A, D"]
  end
  T --- CC
  T --- AF
  MA --- CC
  AF --- BUF
  INT["Gestore dell'integrità a tempo di esecuzione — C"]
```

| Proprietà | Modulo responsabile |
|---|---|
| **A** – Atomicità | **Gestore dell'affidabilità** |
| **C** – Consistenza | **Gestore dell'integrità a tempo di esecuzione** (con il supporto del **compilatore del DDL**) |
| **I** – Isolamento | **Gestore della concorrenza** |
| **D** – Durabilità | **Gestore dell'affidabilità** |

---

## 3. Il controllore dell'affidabilità

### 3.1 Architettura
```mermaid
flowchart TB
  MA[Gestore dei metodi d'accesso] -- "fix, unfix" --> GA[Gestore dell'affidabilità]
  GT[Gestore delle transazioni] -- "begin, commit, abort" --> GA
  GA -- "fix, unfix, force (pagine BD e log)" --> GB[Gestore del buffer]
  GB -- "read, write" --> GMS[Gestore della memoria secondaria]
  GMS --> BD[(BD)]
  GMS --> LOG[(Log)]
```
Il gestore dell'affidabilità si pone **tra** il gestore dei metodi d'accesso / gestore delle transazioni e il **gestore del buffer** (vedi [[Buffer Manager#8.6 Funzioni del buffer manager]]); gestisce sia le pagine della **BD** sia quelle del **log**.

### 3.2 Compiti del gestore dell'affidabilità
1. Gestisce l'**esecuzione dei comandi transazionali**:
	- `start transaction` (**B**, begin);
	- `commit work` (**C**);
	- `rollback work` (**A**, abort).
2. **Riceve le richieste di accesso alle pagine** in lettura e in scrittura, che passa al gestore del buffer, e **genera altre richieste** di lettura e scrittura di pagine necessarie a garantire **robustezza e resistenza ai guasti**.
3. **Predispone i dati essenziali per i meccanismi di ripristino** dai guasti, in particolare azioni di **checkpoint** e di **dump**.
4. Realizza le **primitive di ripristino (recovery)** dopo i malfunzionamenti / guasti, dette rispettivamente **ripresa a caldo** (*warm restart*) e **ripresa a freddo** (*cold restart*).

> [!important] Per tutto questo **utilizza il log**.

### 3.3 Persistenza delle memorie
- **Memoria centrale**: **non è persistente**.
- **Memoria di massa**: è **persistente ma può danneggiarsi**.
- **Memoria stabile**: memoria che **non può danneggiarsi**:
	- è un'"**astrazione ideale**";
	- è perseguita attraverso la **ridondanza**:
		- dischi replicati (*mirrored*);
		- nastri;
		- …

---

## 4. Il log

> [!abstract] Log
> Il log è un **file sequenziale** gestito dal **controllore dell'affidabilità**, scritto in **memoria stabile**.
> È il **"diario di bordo"**: riporta **tutte le operazioni in ordine**.

### 4.1 Struttura del log
Esempio di log (il tempo scorre verso destra):

```mermaid
flowchart LR
  D[dump] --> B1["B(T1)"] --> B2["B(T2)"] --> CK1[CK] --> U1["U(T2,…)"] --> U2["U(T2,…)"] --> C2["C(T2)"] --> U3["U(T1,…)"] --> U4["U(T1,…)"] --> B3["B(T3)"] --> CK2[CK] --> U5["U(T3,…)"] --> U6["U(T3,…)"] --> X{{Crash}}
```

Tipi di record *(la notazione è quella usata negli esempi delle slides; i dettagli degli argomenti sono un'integrazione)*:

| Record | Significato |
|---|---|
| `B(T)` | begin della transazione T |
| `C(T)` | commit di T |
| `A(T)` | abort di T |
| `U(T, O, BS, AS)` | **update** dell'oggetto O da parte di T: *Before State* BS → *After State* AS |
| `I(T, O, AS)` | **insert** dell'oggetto O con valore AS *(integrazione: non ha before state)* |
| `D(T, O, BS)` | **delete** dell'oggetto O, che aveva valore BS *(integrazione: non ha after state)* |
| `CK(T1, …, Tn)` | **checkpoint**, con l'elenco delle transazioni attive |
| `dump` | momento in cui è stato fatto un dump |

> [!tip] *(integrazione)* Come si annullano/rifanno i record
> - **undo** di `U` → O = BS; di `I` → si cancella O; di `D` → si reinserisce O = BS.
> - **redo** di `U` → O = AS; di `I` → si reinserisce O = AS; di `D` → si cancella O.
> Coerente con l'esempio di §8.2.

### 4.2 Dump
- **Copia completa** ("di riserva", **backup**) della base di dati:
	- solitamente prodotta **mentre il sistema non è operativo** (**mutua esclusione**);
	- la copia è salvata in **memoria stabile**;
	- un **record di dump** nel log indica il momento in cui il dump è stato effettuato (e dettagli pratici: file, dispositivo, …).

### 4.3 Checkpoint
- Operazione che serve a **"fare il punto" della situazione**, semplificando le successive operazioni di ripristino:
	- ha lo scopo di **registrare quali transazioni sono attive** in un certo istante (e dualmente, di **confermare che le altre o non sono iniziate o sono finite**).
- Varie modalità; la **più semplice**:
	1. si **sospende l'accettazione di richieste** di ogni tipo (scrittura, inserimenti, …, commit, abort);
	2. si **trasferiscono in memoria di massa** (tramite **force**) **tutte le pagine sporche** relative a **transazioni andate in commit**;
	3. si **scrive nel log in modo sincrono** (**force**) un **record di checkpoint** (identificatori delle **transazioni in corso**);
	4. si **riprende l'accettazione** delle operazioni.

---

## 5. Esito di una transazione e regole per il log

### 5.1 Esito
- L'esito di una transazione è determinato **irrevocabilmente** quando viene **scritto il record di commit nel log in modo sincrono**, con una **force**:
	- un guasto **prima** di tale istante può portare (se necessario) a un **undo** di tutte le azioni, per ricostruire lo stato originario della base di dati;
	- un guasto **successivo** non deve avere conseguenze: lo stato finale della base di dati deve essere ricostruito, con **redo** (se necessario).
- I record di **abort** possono essere scritti in modo **asincrono**.

### 5.2 Undo e redo — idempotenza
Proprietà di **idempotenza**:
$$\text{undo}(\text{undo}(A)) = \text{undo}(A) \qquad \text{redo}(\text{redo}(A)) = \text{redo}(A)$$
*(integrazione)*: grazie all'idempotenza, se si verifica un guasto **durante** il ripristino, si può semplicemente ripetere il ripristino da capo.

### 5.3 Tre tipi di eventi da sequenziare
Tre tipi di eventi devono essere **sequenziati con opportune politiche**:
1. **scrittura dei record di transazione del log** su memoria stabile;
2. **scrittura dei dati su disco**;
3. **esecuzione dell'istruzione di commit** e memorizzazione del log.

```mermaid
flowchart LR
  subgraph MP[Memoria principale]
    direction TB
    LOG[Log] --- COM[3. Commit]
    COM --- DATI[Dati — Buffer]
  end
  LOG -- "1" --> MST[(Memoria stabile)]
  DATI -- "2" --> MSEC[(Memoria secondaria)]
```

### 5.4 Regole fondamentali per il log
Record di aggiornamento: `U(T, O, BS, AS)`.

> [!important] Write-Ahead-Log (WAL)
> Si scrive il **log (parte BS)** **prima** che nella **BD**.
> - **Consente di disfare le azioni**: per ogni aggiornamento viene reso disponibile **in modo affidabile il valore precedente** la scrittura.

> [!important] Commit-Precedenza
> Si scrive il **log (parte AS)** **prima del commit**.
> - **Consente di rifare le azioni**: consente di rifare le scritture di una transazione in commit le cui pagine modificate **non sono ancora state trascritte** dal buffer manager in memoria di massa.

**Quando scriviamo nella base di dati?** → tre modalità (§6).

---

## 6. Scrittura nel log e nella base di dati: le tre modalità

In tutte e tre le modalità il log contiene, in ordine, `B(T)`, `U(T,X,BS,AS)`, `U(T,Y,BS,AS)`, `C`; cambia **quando** avvengono le scritture nella BD `w(x)`, `w(y)`.

### 6.1 Modalità immediata
```mermaid
flowchart LR
  B["B(T)"] --> UX["U(T,X,BS,AS)"] --> WX["w(x)"] --> UY["U(T,Y,BS,AS)"] --> WY["w(y)"] --> C[C]
```
*(WAL & Commit-precedenza: ogni `w` segue il proprio record `U`; tutte le `w` precedono il commit)*
- La transazione scrive inizialmente il record **B(T)** nel log.
- Successivamente esegue le operazioni di aggiornamento scrivendo **prima il record di log** `U(T,O,BS,AS)` e **poi la pagina della base di dati**, che passa dal valore BS al valore AS.
- Le pagine della BD devono essere **effettivamente scritte** (autonomamente dal gestore del buffer o con esplicite richieste di force) **prima del commit**.

> [!important] Al commit tutte le pagine modificate sono **già state scritte** in memoria di massa ⟹ **No REDO**.

- Il DB contiene valori modificati per transazioni **committed e uncommitted**.
- ⟹ **Undo – no Redo**.

### 6.2 Modalità differita
```mermaid
flowchart LR
  B["B(T)"] --> UX["U(T,X,BS,AS)"] --> UY["U(T,Y,BS,AS)"] --> C[C] --> WY["w(y)"] --> WX["w(x)"]
```
- La scrittura dei record di log avviene **prima** delle scritture nella BD, che avvengono **dopo** la decisione di commit e la conseguente **scrittura sincrona del record di commit** sul log.

> [!important] Al commit le pagine modificate **NON sono ancora state scritte** in memoria di massa ⟹ **No UNDO**.

- Il DB **non contiene** valori modificati da transazioni **uncommitted**, ma **non è sicuro** che contenga i nuovi valori per quelle **committed**.
- In caso di **abort non occorre fare niente**.
- ⟹ **Redo – no Undo**.

### 6.3 Modalità mista
```mermaid
flowchart LR
  B["B(T)"] --> UX["U(T,X,BS,AS)"] --> WX["w(x)"] --> UY["U(T,Y,BS,AS)"] --> C[C] --> WY["w(y)"]
```
- Le scritture nella BD, **protette dalle opportune scritture sul log**, possono avvenire **in un qualsiasi momento** rispetto alla scrittura del record di commit sul log.
- La scrittura può avvenire in modalità **sia immediata che differita**.
- Consente al gestore del buffer di **ottimizzare le operazioni di flush** indipendentemente dal controllore dell'affidabilità.
- ⟹ **Undo e Redo**.

### 6.4 Confronto sull'esempio dump – CK – crash
Situazione delle 5 transazioni nell'esempio delle slides (il checkpoint CK forza su disco le pagine delle transazioni già in commit):

| Transazione | Andamento | Immediata | Differita | Mista |
|---|---|---|---|---|
| T1 | inizia e fa commit **prima** del CK | Niente | Niente | Niente |
| T2 | inizia **dopo** il CK, commit **prima** del crash | Niente | **Redo** | **Redo** |
| T3 | inizia **prima** del CK, commit **dopo** il CK | Niente | **Redo** | **Redo** |
| T4 | inizia **prima** del CK, **attiva** al crash | **Undo** | Niente | **Undo** |
| T5 | inizia **dopo** il CK, **attiva** al crash | **Undo** | Niente | **Undo** |
| | **Sintesi** | **Undo – no Redo** | **Redo – no Undo** | **Undo – Redo** |

### 6.5 Costi
- Tutti e tre gli schemi **rispettano le due regole fondamentali** e scrivono il **record di commit in modo sincrono**.
- Si differenziano per il **momento in cui scrivono le pagine della base di dati**.
- Il **costo delle scritture del log** è **paragonabile** al costo dell'aggiornamento della base di dati: l'uso di protocolli transazionali robusti introduce quindi un **notevole sovraccarico** per il sistema, ma **garantisce le proprietà acide**.

---

## 7. Guasti e modello fail-stop

### 7.1 Tipi di guasto
| Guasto | Cause | Effetti | Ripristino |
|---|---|---|---|
| **"Soft"** (di sistema) | errori di programma, crash di sistema, caduta di tensione | **perdita** del contenuto della **memoria centrale** (buffer); **conservazione** del contenuto della **memoria di massa** (BD e log) | **warm restart**, ripresa a caldo |
| **"Hard"** (di dispositivo) | guasti sui **dispositivi di memoria secondaria** | **perdita** del contenuto della **memoria di massa** (BD o parte); **conservazione** della **memoria stabile** (log) | **cold restart**, ripresa a freddo |

### 7.2 Modello "fail-stop"
```mermaid
flowchart LR
  N((Normal)) -- Fail --> S((Stop))
  R((Restart)) -- Fail --> S
  S -- Boot --> R
  R -- "Restart completato" --> N
```
- **Fail** → **Stop**: **arresto completo delle transazioni**.
- **Boot**: **ripristino del corretto funzionamento del SO**.
- **Restart**: **warm restart** o **cold restart** (un guasto durante il restart riporta in Stop).
- **Restart completato** → **Normal**: il sistema torna **disponibile per le transazioni**, con **buffer vuoto**.

---

## 8. Ripresa a caldo (warm restart)

### 8.1 Le quattro fasi
1. **Trovare l'ultimo checkpoint** (ripercorrendo il log **a ritroso**).
2. **Costruire gli insiemi UNDO** (transazioni da disfare) **e REDO** (transazioni da rifare).
3. **Ripercorrere il log all'indietro**, fino alla **più vecchia azione** delle transazioni in UNDO e REDO, **disfacendo** tutte le azioni delle transazioni in **UNDO**.
4. **Ripercorrere il log in avanti**, **rifacendo** tutte le azioni delle transazioni in **REDO**.

### 8.2 Esempio di warm restart
Log al momento del crash:

| # | Record |
|---|---|
| 1 | `B(T1)` |
| 2 | `B(T2)` |
| 3 | `U(T2, O1, B1, A1)` |
| 4 | `I(T1, O2, A2)` |
| 5 | `B(T3)` |
| 6 | `C(T1)` |
| 7 | `B(T4)` |
| 8 | `U(T3, O2, B3, A3)` |
| 9 | `U(T4, O3, B4, A4)` |
| 10 | `CK(T2, T3, T4)` |
| 11 | `C(T4)` |
| 12 | `B(T5)` |
| 13 | `U(T3, O3, B5, A5)` |
| 14 | `U(T5, O4, B6, A6)` |
| 15 | `D(T3, O5, B7)` |
| 16 | `A(T3)` |
| 17 | `C(T5)` |
| 18 | `I(T2, O6, A8)` |
| | **Crash** |

Andamento delle transazioni rispetto a CK e crash:

| Transazione | Prima del CK | Dopo il CK | Al crash |
|---|---|---|---|
| T1 | begin e **commit** (C) | — | conclusa |
| T2 | begin | in esecuzione | **attiva** |
| T3 | begin | **abort** (A) | conclusa con abort |
| T4 | begin | **commit** (C) | conclusa |
| T5 | — | begin e **commit** (C) | conclusa |

**Fase 1 — ricerca dell'ultimo checkpoint**: si ripercorre il log a ritroso fino a `CK(T2, T3, T4)`.

**Fase 2 — costruzione degli insiemi UNDO e REDO** (si parte dal checkpoint e si scorre il log in avanti):
0. UNDO = {T2, T3, T4} (le attive al checkpoint), REDO = {}
1. `C(T4)` → UNDO = {T2, T3}, REDO = {T4}
2. `B(T5)` → UNDO = {T2, T3, T5}, REDO = {T4}
3. `C(T5)` → UNDO = {T2, T3}, REDO = {T4, T5}

> [!note] T3 ha un record `A(T3)` ma resta in UNDO: una transazione **abortita** va comunque disfatta (le sue azioni potrebbero essere già state scritte nella BD).

**Fase 3 — UNDO** (si ripercorre il log **all'indietro** fino alla più vecchia azione di T2, T3, disfacendo le loro azioni):
4. `D(O6)` — undo di `I(T2, O6, A8)`
5. `O5 = B7` — undo di `D(T3, O5, B7)`
6. `O3 = B5` — undo di `U(T3, O3, B5, A5)`
7. `O2 = B3` — undo di `U(T3, O2, B3, A3)`
8. `O1 = B1` — undo di `U(T2, O1, B1, A1)`

**Fase 4 — REDO** (si ripercorre il log **in avanti**, rifacendo le azioni di T4, T5):
9. `O3 = A4` — redo di `U(T4, O3, B4, A4)`
10. `O4 = A6` — redo di `U(T5, O4, B6, A6)`

### 8.3 Atomicità e persistenza garantite dalla ripresa a caldo
- **A** — Le transazioni in corso all'istante del guasto lasciano la base di dati **nello stato iniziale o nello stato finale**, sulla base dell'**assenza o della presenza del relativo record di commit**.
- **D** — Le pagine presenti nel buffer relative a transazioni **completate con successo**, ma **non ancora trascritte** in memoria di massa, vengono effettivamente completate con una **scrittura in memoria di massa**.

---

## 9. Ripresa a freddo (cold restart)
Reagisce a un guasto che provoca il **deterioramento di una parte della base di dati**:
1. si accede al **più recente record di dump** e si **ricopia selettivamente la parte deteriorata** della BD;
2. a partire dal record di dump, si **ripercorre in avanti il log**, applicando, relativamente alla parte deteriorata della base di dati, sia le **azioni sulla BD** sia le **azioni di commit e abort** (ottimizzazione: **solo commit**), riportandosi in tal modo alla **situazione precedente il verificarsi del guasto**;
3. si esegue una **ripresa a caldo** → garantisce **persistenza e atomicità** relativamente all'istante di guasto.

```mermaid
flowchart LR
  G{{Guasto hard}} --> D["Ripristino della parte deteriorata dal dump"]
  D --> F["Ripercorrere il log in avanti dal record di dump"]
  F --> W["Ripresa a caldo"]
  W --> OK((Normal))
```
