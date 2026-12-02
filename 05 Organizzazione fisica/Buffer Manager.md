---
tags: [basi-di-dati, buffer, dbms, transazioni]
fonte: 4__Buffer_Manager.pdf (Prof. Alessandro Pellegrini); lect10BDorgFisica2627.pdf (Prof. V. de Nitto Personè)
---

# Buffer Manager

> [!info] Fonte
> Slides *"Buffer Manager"* — Prof. Alessandro Pellegrini (a.pellegrini@ing.uniroma2.it), §1–7.
> Slides *"Organizzazione fisica e gestione delle interrogazioni"* — Prof. Vittoria de Nitto Personè (a.a. 2026/27), §8.
> Collegamenti: [[Organizzazione fisica dei dati]] (architettura del DBMS) · [[Gestione delle transazioni - Affidabilità]] (uso di fix/unfix/force da parte del gestore dell'affidabilità) · [[00 Indice|Indice]]

---

## 1. Posizione nell'architettura del DBMS
Il **buffer manager** si trova tra l'**access file manager** (sopra) e il **disk manager** (sotto); interagisce con il **transaction manager** e il **security and recovery manager** (vedi [[Organizzazione fisica dei dati#1. Architettura di un DBMS]]).

## 2. Il buffer
- Il **buffer** (o **buffer pool**) è un'**area in memoria principale preallocata dal DBMS**.
- È **condivisa fra le transazioni**.
- Funziona come **sistema di caching** dei dati.
- Permette di **abbattere il divario nei tempi di accesso** tra memoria principale e secondaria:
  - in **lettura**, se la pagina è già presente nel buffer, non è necessario accedere alla memoria secondaria;
  - in **scrittura**, il gestore del buffer può decidere di **differire la scrittura fisica** (facendo attenzione all'**affidabilità**).

## 3. Architettura del buffer manager
```mermaid
flowchart LR
  subgraph BM[Buffer manager]
    BP[(Buffer pool)]
  end
  fix --> BM
  unfix --> BM
  use --> BM
  force --> BM
  BM -- "Create, delete, extend" --> DM[Disk manager]
  BM -- "Open, close" --> DM
  BM -- "Read" --> DM
  BM -- "Write" --> DM
  flush -.-> BP
  SC[Scheduler] <--> BM
  wx["w(x)"] --> SC
  rx["r(x)"] --> SC
```
- Il buffer manager riceve le primitive **fix, unfix, use, force** (e **flush**, interno);
- verso il **disk manager** invia: *create, delete, extend*; *open, close*; *read*; *write*;
- lo **scheduler** (che riceve le operazioni di lettura/scrittura delle transazioni `r(x)`, `w(x)`) interagisce con il buffer manager.

## 4. Il buffer pool
- Il buffer pool è organizzato in **frame**.
- Ciascun frame è **una pagina in memoria principale**, tipicamente pari alla **dimensione di un blocco**.
- Il buffer pool è gestito secondo le **stesse strategie delle memorie cache**:
  - **principio di località**;
  - **strategia di rimpiazzo a blocco**;
  - euristiche: **l'80% delle applicazioni accedono il 20% delle pagine**.

## 5. Il gestore del buffer: operazioni primitive
Il gestore del buffer offre agli altri componenti del DBMS alcune operazioni primitive:

| Primitiva | Significato |
|---|---|
| **fix** | caricamento di una pagina |
| **unfix** | rilascio di una pagina |
| **use** | utilizzo di una pagina nel buffer pool |
| **force** | trasferimento **sincrono** verso la memoria secondaria |
| **flush** | trasferimento **asincrono** verso la memoria secondaria |

### L'operazione fix
- Richiede il **caricamento di una pagina in un frame** del buffer.
- Per ciascun frame, il gestore del buffer mantiene:
  - l'informazione su **quale pagina** esso contiene;
  - **pin counter**: un contatore che indica **quante transazioni attualmente attive utilizzano la pagina** contenuta nel frame (inizialmente **zero**);
  - **dirty bit**: un bit il cui valore indica se la pagina contenuta nel frame è stata **modificata** o meno (inizialmente **falso**).

#### Algoritmo — la pagina P è richiesta mediante fix
1. Il gestore del buffer verifica se esiste un frame **F** nel buffer pool che **contiene già P**.
2. In caso **affermativo**, **incrementa il pin counter** di F.
3. In caso **negativo**:
   1. un frame **F'** viene selezionato per ospitare la pagina P secondo una determinata **strategia di rimpiazzo**;
   2. il pin counter della pagina viene impostato a **1**;
   3. se il **dirty bit** di F' è impostato (utilizzo di una strategia di **steal**), la pagina P' contenuta in F' è **scritta in memoria secondaria**;
   4. la pagina P viene **caricata da disco** e scritta in F'.
4. L'**indirizzo del frame** contenente P viene restituito.

### Le altre operazioni
- **Unfix**:
  - la transazione **rilascia** la pagina da un frame;
  - il **pin counter viene decrementato**.
- **Use**:
  - la transazione **modifica** il contenuto di una pagina;
  - il **dirty bit viene impostato a true**.
- **Force**:
  - trasferimento **sincrono** di una pagina verso la memoria secondaria;
  - la transazione **attende il completamento** dell'operazione per andare in **commit**.
- **Flush**:
  - trasferimento **asincrono** di una pagina verso la memoria secondaria;
  - eseguito quando il buffer manager **non è occupato** a servire altre richieste.

---

## 6. Politiche di rimpiazzo

### Strategia di base
- Il frame da rimpiazzare (la **vittima**) viene scelto tra quelli con **pin counter = 0**.
- Se non esiste alcun frame con pin counter = 0, la richiesta viene **messa in coda**, oppure la transazione viene **abortita**.
- È possibile implementare **altre politiche** di rimpiazzo.

### LRU (Least Recently Used)
- **Ordina le pagine per tempo di ultimo accesso** (utilizzando una **coda di priorità**).
- Viene sempre rimpiazzata la pagina **acceduta meno recentemente**.
- È una politica **costosa** (perché? → ad ogni accesso bisogna aggiornare la coda di priorità).

### Clock Approximation
- Viene mantenuto un "**orologio dell'ultimo utilizzo**" (i frame disposti in cerchio).
- "**La lancetta**" (**current**) si muove sull'orologio.
- I frame mantengono un booleano **referenced**.
- Quando il pin counter = 0, **referenced viene impostato a true** per indicare che il frame è un buon candidato per il rimpiazzo ma è stato usato di recente.
- Per scegliere la vittima, si controlla il frame puntato da current:
  - se **pin counter > 0** → si fa muovere current al frame successivo;
  - se **pin counter = 0 e referenced = true** → si imposta referenced a **false** e si incrementa current, per indicare che è passato un po' di tempo dall'ultimo uso;
  - se **pin counter = 0 e referenced = false** → il frame è **selezionato come vittima**.
- **Approssima LRU**, perché le pagine accedute di recente sono selezionate con **minore probabilità**.

### MRU (Most Recently Used)
- **Perché mai vorremmo usare una politica di questo tipo!?**
- Suggerimento: considerate la **scansione di un file di 1 milione di pagine**, ma abbiamo a disposizione soltanto **1000 frame**…
- **Sequential flooding**: con LRU, **ciascun accesso a pagina causa un'operazione di I/O** (la pagina che servirà di nuovo è proprio quella appena rimpiazzata).
- Consideriamo la seguente operazione:
$$\textit{studente} \bowtie_{\textit{idcorso}=\textit{id}} \textit{corso}$$
- Come possiamo implementarla? (nested loop)
```text
per ogni tupla s di studente:
    per ogni tupla c di corso:
        se s[idcorso] == c[id]:
            x = ⟨nome, cognome, idcorso, id, nomecorso⟩
            includi x nel result set
```
- Le tuple sono memorizzate in **file diversi**.
- Dopo che una pagina di *corso* è stata processata, **non servirà più per un po'**.
- Le ulteriori tuple in una pagina di *studente* vengono processate **dopo** che la relazione *corso* è stata processata completamente.
- Il **pin counter** permette di **mantenere la pagina di studente** e **scartare quella di corso** (la più recentemente usata) → MRU.

---

## 7. Strategie di steal e force
| Strategia | Significato |
|---|---|
| **steal** | permettiamo di scegliere la vittima **tra le pagine con dirty = true** |
| **no-steal** | se dirty = true, la pagina **non può** essere selezionata come vittima |
| **force** | **tutte** le pagine attive di una transazione sono scritte su memoria secondaria **al momento del commit** |
| **no-force** | le pagine di una transazione attiva sono scritte in memoria secondaria mediante un'operazione di **flush** (quando conviene) |

### Confronto
- **no-steal** e **force** sono le operazioni **più semplici per il recovery**:
  - **no-steal**: transazioni soggette a **rollback** possono essere **annullate facilmente** (nessuna loro modifica è finita su disco);
  - **force**: transazioni andate in **commit** vedono i dati scritti in maniera **persistente** su disco.
- Tuttavia:
  - **no-steal**: utilizzo **meno efficiente del buffer pool** (tante pagine attive presenti nel buffer);
  - **force**: le **operazioni di I/O tendono a crescere**.
- > Configurazione tipica dei DBMS: **steal, no-force** → consente un **utilizzo efficiente del buffer pool**.

---

## 8. Il punto di vista delle slides de Nitto Personè (gestione delle interrogazioni e del buffer)

> [!note] Fonte di questa sezione
> Slides *"Organizzazione fisica e gestione delle interrogazioni"* (lect10, Prof. V. de Nitto Personè). I contenuti si sovrappongono in parte alle §2–7; qui sono riportati la prospettiva e le differenze di terminologia (ad es. **setDirty** al posto di *use*, **no-steal** come messa in attesa).

### 8.1 Perché serve l'organizzazione fisica
Un **DBMS** è un sistema che gestisce **collezioni di dati**:
- **grandi**;
- **persistenti**;
- **condivise**;

garantendo **privatezza**, **affidabilità**, **efficienza**, **efficacia**.

- La **persistenza** richiede una gestione in **memoria secondaria**.
- La **grandezza** richiede che tale gestione sia **sofisticata**: non possiamo caricare tutto in memoria principale e poi riscaricare.

### 8.2 Livelli di schema e schema interno
```mermaid
flowchart TB
  U1((utente)) & U2((utente)) --> E1[Schema esterno]
  U3((utente)) --> E2[Schema esterno]
  U4((utente)) & U5((utente)) --> E3[Schema esterno]
  E1 & E2 & E3 --> L[Schema logico]
  L --> I[Schema interno]
  I --> BD[(BD)]
```
Il livello dello **schema interno** richiede:
- **strutture fisiche opportune**;
- un'**interazione fra memoria principale e secondaria** che **limiti il più possibile gli accessi alla memoria secondaria**.

### 8.3 Architettura: gestore degli accessi e delle interrogazioni, gestore delle transazioni
```mermaid
flowchart TB
  subgraph GAI[Gestore degli accessi e delle interrogazioni]
    direction TB
    Q[Gestore di interrogazioni e aggiornamenti] --> MA[Gestore dei metodi d'accesso]
    MA --> BUF[Gestore del buffer]
    BUF --> MS[Gestore della memoria secondaria]
  end
  subgraph GT[Gestore delle transazioni]
    direction TB
    T[Gestore delle transazioni]
    CC[Gestore della concorrenza]
    AF[Gestore dell'affidabilità]
  end
  MS --> MEM[(Memoria secondaria)]
  T --- CC
  T --- AF
  MA --- CC
  AF --- BUF
```

**Tecnologia delle basi di dati — argomenti**:
- gestione della **memoria secondaria e del buffer**;
- **organizzazione fisica dei dati** – indici (vedi [[Organizzazione fisica dei dati#7. File indicizzati]]);
- **controllo della affidabilità** (vedi [[Gestione delle transazioni - Affidabilità]]);
- **controllo della concorrenza**.

### 8.4 Il percorso di un'interrogazione
```mermaid
flowchart TB
  SQL([SQL]) --> GI[Gestore delle interrogazioni]
  GI -- "scansione, accesso diretto, ordinamento" --> MA[Gestore dei metodi d'accesso]
  MA -- "lettura «virtuale»" --> B[Gestore del buffer]
  B -- "lettura fisica" --> GMS[Gestore della memoria secondaria]
  GMS --> M[(Memoria secondaria)]
```
- **Gestore delle interrogazioni**: traduce le interrogazioni in una **forma interna** per **renderle più efficienti**, e le realizza in termini di **operazioni di livello più basso** (scansione, accesso diretto, ordinamento).
- **Gestore dei metodi d'accesso**: conoscendo i **dettagli della struttura fisica**, trasforma tali operazioni in **operazioni di lettura/scrittura in memoria secondaria**.
- Le operazioni sono però **"mediate" dal gestore del buffer**: il gestore dei metodi d'accesso esegue una lettura **"virtuale"**, il buffer esegue la **lettura fisica** solo se necessaria.

### 8.5 Il buffer
- **Area di memoria centrale**, gestita dal DBMS (**preallocata**) e **condivisa fra le transazioni**.
- Organizzato in **pagine** di dimensioni **pari o multiple di quelle dei blocchi** di memoria secondaria (**1 KB – 100 KB**).
- È **importantissimo** per via della **grande differenza di tempo di accesso** fra memoria centrale e memoria secondaria.

> [!important] Obiettivo del buffer
> **Ridurre il numero di accessi alla memoria secondaria**:
> - in **lettura**: se la pagina è **già presente** nel buffer non si accede al disco;
> - in **scrittura**: il gestore può decidere di **differire la scrittura fisica** (se compatibile con la **gestione dell'affidabilità**).

### 8.6 Funzioni del buffer manager
Intuitivamente il buffer manager:
- **riceve richieste di lettura e scrittura** (di pagine);
- le **esegue accedendo alla memoria secondaria solo quando indispensabile**, utilizzando invece il buffer quando possibile;
- esegue le primitive **fix, unfix, setDirty, force**.

Le primitive sono invocate dal **gestore dei metodi d'accesso** e dal **gestore dell'affidabilità** (che a sua volta riceve i comandi dal gestore delle transazioni ed è coordinato con il gestore della concorrenza).

| Primitiva | Significato (slides de Nitto Personè) | Corrispondente §5 |
|---|---|---|
| **fix** | richiesta di una pagina; richiede una **lettura solo se la pagina non è nel buffer** (**incrementa il contatore** associato alla pagina) | fix |
| **setDirty** | comunica al buffer manager che la **pagina è stata modificata** | use (imposta il dirty bit) |
| **unfix** | indica che la transazione ha **concluso l'utilizzo della pagina** (**decrementa il contatore** associato alla pagina) | unfix |
| **force** | trasferisce **in modo sincrono** una pagina in memoria secondaria (**su richiesta del gestore dell'affidabilità**) | force |

### 8.7 Esecuzione della fix
1. Cerca la pagina nel buffer:
	- se c'è, **restituisce l'indirizzo**;
	- altrimenti, cerca una **pagina libera** nel buffer (**contatore a zero**):
		- se la trova, opera lo **"scambio"**;
		- altrimenti, **due alternative**:
			- **"steal"**: selezione di una **"vittima"**, pagina occupata del buffer; i dati della vittima sono **scritti in memoria secondaria**; viene letta la pagina di interesse dalla memoria secondaria e si restituisce l'indirizzo;
			- **"no-steal"**: l'operazione viene **posta in attesa**.

> [!tip] Confronto con §5–§7
> Nelle slides di Pellegrini *steal/no-steal* riguardano la possibilità di scegliere come vittima una pagina **dirty**; qui la vittima nella politica *steal* è una pagina **occupata** (in uso), e con *no-steal* la richiesta resta in attesa che una pagina si liberi (cfr. la "messa in coda" della [[Buffer Manager#Strategia di base|strategia di base]]).
