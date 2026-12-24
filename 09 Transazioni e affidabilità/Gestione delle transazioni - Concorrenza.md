---
tags: [basi-di-dati, transazioni, concorrenza, serializzabilita, lock, 2pl, timestamp, isolamento]
fonte: lect12BDgestTransazioniConcorr2627.pdf (Prof. V. de Nitto Personè)
---

# Gestione delle transazioni — Concorrenza

> [!info] Fonte
> Slides *"Gestione delle transazioni — concorrenza"* — Prof. Vittoria de Nitto Personè (a.a. 2026/27).
> Collegamenti: [[Gestione delle transazioni - Affidabilità]] (transazioni, ACID, commit/abort, log) · [[Gestione delle transazioni - Affidabilità#2.3 Isolamento (I)]] · [[SQL avanzato - Trigger, permessi, procedure e isolamento#8. Livelli di isolamento]] (livelli di isolamento in MySQL/InnoDB, snapshot isolation) · [[Buffer Manager]] · [[Organizzazione fisica dei dati#1. Architettura di un DBMS]] · [[Esercizi - Controllo della concorrenza]] · [[00 Indice|Indice]]

Argomenti della parte "Tecnologia delle basi di dati": gestione della memoria secondaria e del buffer, organizzazione fisica dei dati (indici), controllo dell'affidabilità e — in questa nota — **controllo della concorrenza**.

---

## 1. Il gestore della concorrenza nell'architettura del DBMS

```mermaid
flowchart TB
  GI["Gestore di interrogazioni<br/>e aggiornamenti"] --> GMA["Gestore dei<br/>metodi d'accesso"]
  GT["Gestore delle<br/>transazioni"] --> GC(["Gestore della<br/>concorrenza"])
  GT --> GA["Gestore della<br/>affidabilità"]
  GMA --> GB["Gestore<br/>del buffer"]
  GC --- GMA
  GA --- GB
  GB --> GMS["Gestore della<br/>memoria secondaria"]
  GMS --> MS[("Memoria<br/>secondaria")]
```

A sinistra il **gestore degli accessi e delle interrogazioni**, a destra il **gestore delle transazioni**; il **gestore della concorrenza** è il modulo evidenziato.

### 1.1 Vista semplificata (ignorando buffer e affidabilità)

```mermaid
flowchart TB
  MA["Gestore dei metodi d'accesso"] -->|"read, write"| GC["Gestore della concorrenza"]
  GT["Gestore delle transazioni"] -->|"begin, commit, abort"| GC
  GC <--> TL[("Tabella dei lock")]
  GC -->|"read, write<br/>(non tutte e in ordine ev. diverso)"| GMS["Gestore della memoria secondaria"]
  GMS --> BD[("BD")]
```

### 1.2 Ruolo dello scheduler
- Ha il compito di garantire l'**isolamento** (la **I** di ACID).
- **Accoglie** una transazione e le **assegna un identificatore unico**.
- **Chiede al buffer manager** del DBMS di leggere/scrivere sul DB secondo una **particolare sequenza**.

---

## 2. Perché serve il controllo di concorrenza

Un DBMS deve servire **diverse applicazioni** e rispondere a **più richieste** provenienti da utenti diversi.
- **Unità di misura del carico** applicativo di un DBMS: numero di **transazioni per secondo (tps)** — 10, 100 o 1000 tps per sistemi informativi bancari o finanziari, sistemi di gestione di carte di credito o sistemi di prenotazione delle grandi compagnie aeree.
- È **impensabile un'esecuzione seriale**!

> [!warning] Problema
> **Anomalie** causate dall'esecuzione concorrente, che quindi va **governata**.

### 2.1 Esempi

**Prenotazione di un posto:**

| Esecuzione | Sequenza | Esito |
|---|---|---|
| concorrente | T1: trova posto, T2: trova posto; T1: alloca posto; T2: alloca posto | viene dato il posto **a entrambe** |
| seriale | T1: trova posto, T1: alloca posto; T2: trova posto, T2: alloca posto | assegna il posto alla T1 |
| seriale | T2: trova posto, T2: alloca posto; T1: trova posto, T1: alloca posto | assegna il posto alla T2 |

**Calcolo su una variabile:**

| T1 | T2 |
|---|---|
| `x = x + x;` | `x = x**2;` |
| `x = x + 2` | `x = x + 2` |

- Esecuzione **concorrente** $S = [T1{:}\ x=x+x;\ T2{:}\ x=x^2;\ T1{:}\ x=x+2;\ T2{:}\ x=x+2]$: per $x=5$ dà $x = 104$ ($5 \to 10 \to 100 \to 102 \to 104$).
- Esecuzioni **seriali**: $S_1 = T_1T_2$: per $x=5 \to x=146$; $S_2 = T_2T_1$: per $x=5 \to x=56$.

Il risultato concorrente non coincide con quello di **nessuna** esecuzione seriale.

---

## 3. Le anomalie

Le transazioni concorrenti possono causare: **perdita di aggiornamento**, **lettura sporca**, **letture inconsistenti**, **aggiornamento fantasma**, **inserimento fantasma**.

> [!note] NB
> Lettura/scrittura dei **dati** = lettura/scrittura dei corrispondenti **blocchi/pagine**.

Notazione: `bot` = begin of transaction; $r_i(A,x)$ = la transazione $t_i$ legge $A$ nella variabile locale $x$; $w_i(A,x)$ = scrive in $A$ il valore di $x$.

### 3.1 Perdita di aggiornamento (lost update)
Avviene quando si hanno **due scritture (w-w)** sullo stesso dato: nell'esecuzione concorrente **una delle due viene persa**.

| $t_1$ | $t_2$ | |
|---|---|---|
| bot | | $A = 4000$ |
| $r_1(A,x)$ | | |
| $x = x - 1000$ | bot | |
| | $r_2(A,x)$ | |
| | $x = x - 1000$ | |
| $w_1(A,x)$ | | |
| commit | $w_2(A,x)$ | |
| | commit | $A = 3000$ **!!!** (dovrebbe essere 2000) |

### 3.2 Lettura sporca (dirty read)
Avviene quando una transazione **legge un dato aggiornato (r-w) da una transazione che successivamente andrà in abort**.

| $t_1$ | $t_2$ |
|---|---|
| bot | |
| $r_1(A,x)$ | |
| $x = x + 1$ | |
| $w_1(A,x)$ | bot |
| | $r_2(A,x)$ |
| | $x = x + 2$ |
| | $w_2(A,x)$ |
| **abort** | commit |

Il calcolo di $A$ da parte di $t_2$ si basa su un **input errato**!

> [!warning]
> La soluzione potrebbe essere abortire la transazione che ha letto lo stato "sporco" → **violeremmo la durabilità** ($t_2$ ha già fatto commit).

### 3.3 Letture inconsistenti (non-repeatable read)
**Più letture dello stesso dato** nel contesto della stessa transazione (r-w). Bisogna garantire che la transazione trovi **esattamente lo stesso valore**, senza risentire dell'effetto di altre transazioni.

| $t_1$ | $t_2$ | |
|---|---|---|
| bot | | |
| $r_1(A,x)$ | | $A = 4000$ |
| | bot | |
| | $r_2(A,x)$ | |
| | $x = x + 1$ | |
| | $w_2(A,x)$ | |
| | commit | |
| $r_1(A,x)$ | | $A = 4001$ **!!!** |
| commit | | |

### 3.4 Aggiornamento fantasma (ghost update)
(r-w) Quando una transazione esegue operazioni di **lettura su dati**, in istanti successivi, **coinvolti da un vincolo**.

Vincolo: $A + B = 1000$; $t_1$ e $t_2$ **in situazione di isolamento** portano a un risultato corretto!

| $t_1$ | $t_2$ |
|---|---|
| bot | |
| $r_1(A,y)$ | bot |
| | $r_2(A,y)$ |
| | $y = y - 100$ |
| | $r_2(B,z)$ |
| | $z = z + 100$ |
| | $w_2(A,y)$ |
| | $w_2(B,z)$ |
| | commit |
| $r_1(B,z)$ | |
| $s = y + z$ | |
| commit | |

$t_1$ legge il **vecchio** $A$ e il **nuovo** $B$: $s = 1100$ **!!!** — **non coerente con il vincolo**!

### 3.5 Inserimento fantasma (phantom)
Riguarda un **valore aggregato** da tutti gli elementi che soddisfano un **predicato**. Se il valore è calcolato due volte e tra il I e il II calcolo **viene inserito un elemento** (che soddisfa il predicato), la transazione ottiene **due risultati diversi**! (r-w)

| $t_1$ | $t_2$ |
|---|---|
| bot | bot |
| "legge gli stipendi degli impiegati del dip A e calcola la media" | |
| | "inserisce un impiegato in A" |
| | commit |
| "legge gli stipendi degli impiegati del dip A e calcola la media" | |
| commit | |

### 3.6 Riepilogo dei conflitti alla base delle anomalie

| Anomalia | Tipo di conflitto |
|---|---|
| Perdita di aggiornamento | W-W |
| Lettura sporca | R-W (o W-W) con abort |
| Letture inconsistenti | R-W |
| Aggiornamento fantasma | R-W |
| Inserimento fantasma | R-W su dato "nuovo" |

---

## 4. Livelli di isolamento in SQL:1999 (e JDBC)

Ogni livello (dall'alto in basso, sempre più restrittivo) **elimina** l'anomalia elencata immediatamente sopra di esso e tutte le precedenti:

| Anomalia | Conflitto | Livello che la evita (a partire da) |
|---|---|---|
| Perdita di aggiornamento | W-W | `read uncommitted` |
| Lettura sporca | R-W (o W-W) con abort | `read committed` |
| Letture inconsistenti | R-W | `repeatable read` |
| Aggiornamento fantasma | R-W | `repeatable read` |
| Inserimento fantasma | R-W su dato "nuovo" | `serializable` |

Come si realizzano questi livelli è spiegato in [[#11. Livelli di isolamento in pratica]]. Per la sintassi MySQL e lo snapshot isolation vedi [[SQL avanzato - Trigger, permessi, procedure e isolamento#8. Livelli di isolamento]].

---

## 5. Transazioni e schedule

> [!abstract] Transazione (formalizzazione)
> Una **transazione** è una **sequenza di azioni di lettura e scrittura**.
> Esempio: transazione $t_1 : r_1(x)\ r_1(y)\ w_1(x)\ w_1(y)$

> [!abstract] Schedule
> Sequenza di **operazioni di I/O** relative a un **insieme di transazioni**.
> Uno schedule è **seriale** se una transazione **termina prima che la successiva inizi**.

- $S_2 : r_0(x)\ r_0(y)\ w_0(x)\ r_1(y)\ r_1(x)\ w_1(y)\ r_2(x)\ r_2(y)\ r_2(z)\ w_2(z)$ — **seriale**;
- $S_1 : r_1(x)\ r_2(z)\ w_1(x)\ w_2(z)$ — questo schedule **NON** è seriale.

> [!important] Ipotesi semplificativa: commit-proiezione
> Consideriamo la **commit-proiezione**: tutte le transazioni vanno a buon fine e **ignoriamo le transazioni che vanno in abort**, rimuovendo tutte le loro azioni dallo schedule.

**Notazione semplificata:** $T_1:\ r(A)\ r(B)\ w(A)\ w(B)\ c$ (dove $c$ = commit). Un esempio di schedule:
$$r_1(A)\ w_1(A)\ r_2(A)\ w_2(A)\ r_1(B)\ w_1(B)\ c_1\ r_2(B)\ w_2(B)\ c_2$$

### 5.1 Controllo di concorrenza: obiettivo
**Obiettivo:** individuare opportune **condizioni da imporre agli schedule** per garantire che l'esecuzione delle corrispondenti transazioni sia **corretta** (evitare le anomalie).
- **Scheduler**: un sistema che **accetta o rifiuta (o riordina)** le operazioni richieste dalle transazioni.
- **Schedule serializzabile**: uno schedule è serializzabile **se e solo se** è **equivalente** ad uno schedule seriale — richiede una **nozione di equivalenza** fra schedule.

---

## 6. Serializzabilità

La proprietà di **isolamento**: ogni transazione esegue **come se non ci fosse concorrenza**.

> [!abstract] Schedule serializzabile
> L'esecuzione di uno schedule (commit-proiezione) $S_i$ è **corretta** quando produce lo **stesso risultato** prodotto da un qualunque schedule **seriale** $S_j$ delle stesse transazioni. In questo caso diremo che lo schedule $S_i$ è **serializzabile**.

**Questione:** cosa vuol dire «produrre lo stesso risultato»? Diverse risposte hanno dato origine a **diversi criteri di serializzabilità**.

### 6.1 Esempio con due transazioni su A e B
$t_1$: aggiunge 100 ad $A$ e a $B$; $t_2$: raddoppia $A$ e $B$. Valori iniziali $A = B = 25$.

**Schedule seriale $s_1 = t_1\,t_2$**

| $t_1$ | $t_2$ | A | B |
|---|---|---|---|
| bot; $r_1(A,t)$; $t := t+100$; $w_1(A,t)$ | | 125 | 25 |
| $r_1(B,t)$; $t := t+100$; $w_1(B,t)$; commit | | 125 | 125 |
| | bot; $r_2(A,s)$; $s := s\cdot 2$; $w_2(A,s)$ | 250 | 125 |
| | $r_2(B,s)$; $s := s\cdot 2$; $w_2(B,s)$; commit | 250 | 250 |

**Schedule seriale $s_2 = t_2\,t_1$**

| $t_2$ | $t_1$ | A | B |
|---|---|---|---|
| bot; $r_2(A,s)$; $s := s\cdot 2$; $w_2(A,s)$ | | 50 | 25 |
| $r_2(B,s)$; $s := s\cdot 2$; $w_2(B,s)$; commit | | 50 | 50 |
| | bot; $r_1(A,t)$; $t := t+100$; $w_1(A,t)$ | 150 | 50 |
| | $r_1(B,t)$; $t := t+100$; $w_1(B,t)$; commit | 150 | 150 |

**Schedule concorrente $s_3$ — serializzabile**

| $t_1$ | $t_2$ | A | B |
|---|---|---|---|
| bot; $r_1(A,t)$; $t := t+100$; $w_1(A,t)$ | bot | 125 | 25 |
| | $r_2(A,s)$; $s := s\cdot 2$; $w_2(A,s)$ | 250 | 25 |
| $r_1(B,t)$; $t := t+100$; $w_1(B,t)$; commit | | 250 | 125 |
| | $r_2(B,s)$; $s := s\cdot 2$; $w_2(B,s)$; commit | 250 | 250 |

$s_3$ è **serializzabile** (stesso risultato di $s_1$).

**Schedule $s_4$ — non serializzabile**

| $t_1$ | $t_2$ | A | B |
|---|---|---|---|
| bot; $r_1(A,t)$; $t := t+100$; $w_1(A,t)$ | bot | 125 | 25 |
| | $r_2(A,s)$; $s := s\cdot 2$; $w_2(A,s)$ | 250 | 25 |
| | $r_2(B,s)$; $s := s\cdot 2$; $w_2(B,s)$; commit | 250 | 50 |
| $r_1(B,t)$; $t := t+100$; $w_1(B,t)$; commit | | 250 | 150 |

$s_4$ **non è serializzabile**: $(250, 150)$ non è il risultato né di $s_1$ $(250,250)$ né di $s_2$ $(150,150)$.

### 6.2 Studio della serializzabilità
- La garanzia di serializzabilità va **a scapito del livello di concorrenza** possibile tra transazioni che accedono alle stesse risorse.
- In compenso, sarà possibile definire con precisione i **compromessi tra throughput e isolamento**.

### 6.3 Serializzabilità ed equivalenza tra schedule
- La definizione generale di serializzabilità si basa sulla nozione di **equivalenza tra due schedule**.
- Uno schedule è serializzabile se e solo se è **equivalente a uno schedule seriale**.
- A **diverse definizioni** della relazione di equivalenza corrispondono **diversi livelli di serializzabilità**.
- Definizione di **algoritmi/protocolli** per garantire i diversi livelli di serializzabilità.

**Idea base:** individuare **classi di schedule serializzabili** che siano **sottoclassi** degli schedule possibili, siano serializzabili e la cui proprietà di serializzabilità sia **verificabile a costo basso**.

```mermaid
flowchart LR
  subgraph TUTTI["Schedule"]
    subgraph SER["Schedule serializzabili"]
      SE["Schedule seriali"]
    end
  end
```

### 6.4 Possibili sistemi per il controllo della concorrenza
- Controllo basato su **View Equivalence**;
- Controllo basato su **Conflict Equivalence**;
- Controllo di concorrenza basato su **lock**: protocollo **Two Phase Locking (2PL)**, **shared lock**;
- Controllo di concorrenza basato su **timestamp**;
- Gestione dei **deadlock**.

---

## 7. View-serializzabilità (VSR)

> [!abstract] Relazione legge-da e scrittura finale
> - $r_i(x)$ **legge-da** $w_j(x)$ in uno schedule $S$ **sse** $w_j(x)$ precede $r_i(x)$ e **non** vi è $w_k(x)$ fra $w_j(x)$ e $r_i(x)$.
> - $w_i(x)$ in uno schedule $S$ è **scrittura finale** se è l'**ultima scrittura** dell'oggetto $x$ in $S$.

> [!abstract] View-equivalenza
> - Schedule **view-equivalenti** ($S_i \approx_V S_j$): hanno le **stesse relazioni legge-da** e le **stesse scritture finali**.
> - Uno schedule è **view-serializzabile** se è view-equivalente a un qualche schedule seriale.
> - L'insieme degli schedule view-serializzabili è indicato con **VSR**.

### 7.1 Esempi
- $S_3 : w_0(x)\ r_2(x)\ r_1(x)\ w_2(x)\ w_2(z)$
- $S_4 : w_0(x)\ r_1(x)\ r_2(x)\ w_2(x)\ w_2(z)$ — **seriale**

$S_3$ è view-equivalente allo schedule seriale $S_4$ → **view-serializzabile**.

- $S_5 : w_0(x)\ r_1(x)\ w_1(x)\ r_2(x)\ w_1(z)$
- $S_6 : w_0(x)\ r_1(x)\ w_1(x)\ w_1(z)\ r_2(x)$ — **seriale**

$S_5$ è view-equivalente allo schedule seriale $S_6$ → **view-serializzabile**.

### 7.2 Esempi di schedule con anomalie
| Schedule | Anomalia |
|---|---|
| $S_7 : r_1(x)\ r_2(x)\ w_1(x)\ w_2(x)$ | perdita di aggiornamento |
| $S_8 : r_1(x)\ r_2(x)\ w_2(x)\ r_1(x)$ | letture inconsistenti |
| $S_9 : r_1(x)\ r_1(y)\ r_1(z)\ r_2(y)\ w_2(y)\ w_2(z)\ r_1(z)$ | aggiornamento fantasma |

$S_7$, $S_8$, $S_9$ **non sono view-serializzabili**.

### 7.3 Complessità
- La verifica della view-equivalenza di **due dati schedule**: **lineare**.
- **Decidere** sulla view-serializzabilità di uno schedule: problema **NP-completo**.

> [!warning] Problema
> Non è utilizzabile in pratica.
> **Soluzione:** definire una condizione di equivalenza **più ristretta**, che pur non coprendo tutti i casi coperti dall'equivalenza di vista, sia utilizzabile nella pratica (complessità inferiore).

---

## 8. Conflict-serializzabilità (CSR)

> [!abstract] Conflitto
> Due azioni consecutive in uno schedule sono **in conflitto** se, **scambiando il loro ordine**, il comportamento di almeno una delle transazioni coinvolte può cambiare.
> Un'azione $a_h$ è in conflitto con $a_l$ se:
> - $h \neq l$ (appartengono a transazioni diverse);
> - operano sullo **stesso oggetto**;
> - **almeno una** delle due azioni è una **scrittura**.
>
> Due casi: conflitto **read-write** (*rw* o *wr*) e conflitto **write-write** (*ww*).

- $w_1(A)\ w_2(A)$: due scritture sullo stesso dato; scambiandone l'ordine **cambia il valore finale** di $A$.
- $r_1(A)\ w_2(A)$: lettura e scrittura sullo stesso dato; scambiandone l'ordine, $t_1$ **legge valori diversi** di $A$ (prima e dopo la scrittura da parte di $t_2$, rispettivamente).

> [!abstract] Conflict-equivalenza
> - Schedule **conflict-equivalenti** ($S_i \approx_C S_j$): includono le **stesse operazioni** e ogni coppia di operazioni **in conflitto** compare **nello stesso ordine** in entrambi.
> - La conflict-equivalence è **condizione sufficiente** per la serializzabilità.
> - $S_i$ può essere trasformato in $S_j$ mediante una sequenza di **scambi (swap) tra azioni non in conflitto** tra loro.
> - Uno schedule è **conflict-serializzabile** se è conflict-equivalente ad un qualche schedule seriale.
> - L'insieme degli schedule conflict-serializzabili è indicato con **CSR**.

### 8.1 Esempio di trasformazione tramite swap
$S = r_1(A)\ w_1(A)\ r_2(A)\ w_2(A)\ r_1(B)\ w_1(B)\ r_2(B)\ w_2(B)$ **è conflict-serializzabile**:

| Passo | Schedule | Scambio |
|---|---|---|
| 0 | $r_1(A)\ w_1(A)\ r_2(A)\ w_2(A)\ r_1(B)\ w_1(B)\ r_2(B)\ w_2(B)$ | $w_2(A) \leftrightarrow r_1(B)$ |
| 1 | $r_1(A)\ w_1(A)\ r_2(A)\ r_1(B)\ w_2(A)\ w_1(B)\ r_2(B)\ w_2(B)$ | $r_2(A) \leftrightarrow r_1(B)$ |
| 2 | $r_1(A)\ w_1(A)\ r_1(B)\ r_2(A)\ w_2(A)\ w_1(B)\ r_2(B)\ w_2(B)$ | $w_2(A) \leftrightarrow w_1(B)$ |
| 3 | $r_1(A)\ w_1(A)\ r_1(B)\ r_2(A)\ w_1(B)\ w_2(A)\ r_2(B)\ w_2(B)$ | $r_2(A) \leftrightarrow w_1(B)$ |
| 4 | $r_1(A)\ w_1(A)\ r_1(B)\ w_1(B)\ r_2(A)\ w_2(A)\ r_2(B)\ w_2(B)$ | **seriale** $t_1\,t_2$ |

### 8.2 CSR e VSR
$r_1(x)\ w_2(x)\ w_1(x)\ w_3(x)$ **è in VSR** (view-equivalente a $r_1(x)\ w_1(x)\ w_2(x)\ w_3(x)$) ma **non è in CSR** (il conflitto $r_1(x)\ w_2(x)$ impone $t_1 \to t_2$, il conflitto $w_2(x)\ w_1(x)$ impone $t_2 \to t_1$).

$$\text{Seriali} \subset \text{CSR} \subset \text{VSR} \subset \text{Schedule}$$

```mermaid
flowchart LR
  subgraph S["Schedule"]
    subgraph V["Schedule VSR"]
      subgraph C["Schedule CSR"]
        SE["Schedule seriali"]
      end
    end
  end
```

### 8.3 Verifica: grafo dei conflitti
Per mezzo del **grafo dei conflitti** (o di precedenza):
- un **nodo** per ogni transazione $t_i$;
- un **arco orientato** da $t_i$ a $t_j$ se c'è almeno un conflitto fra un'azione $a_i$ e un'azione $a_j$ tale che $a_i$ **precede** $a_j$.

> [!important] Teorema
> Uno schedule è in **CSR** se e solo se il grafo dei conflitti è **aciclico**.

**Esempio di grafo di precedenza:**
$$S = w_3(A)\ w_2(C)\ r_1(A)\ w_1(B)\ r_1(C)\ w_2(A)\ r_4(A)\ w_4(D)$$

Conflitti: $w_3(A)$–$r_1(A)$, $w_3(A)$–$w_2(A)$, $w_3(A)$–$r_4(A)$, $w_2(C)$–$r_1(C)$, $r_1(A)$–$w_2(A)$, $w_2(A)$–$r_4(A)$.

```mermaid
flowchart LR
  t3((t3)) --> t1((t1))
  t3 --> t2((t2))
  t3 --> t4((t4))
  t2 -->|"w2(C) r1(C)"| t1
  t1 -->|"r1(A) w2(A)"| t2
  t2 --> t4
```

Il grafo contiene il **ciclo** $t_1 \to t_2 \to t_1$ (evidenziato in rosso nelle slide) → $S$ **non è in CSR**.

### 8.4 Controllo della concorrenza in pratica
- La conflict-serializzabilità è **più rapidamente verificabile** (tempo lineare), ma **inutilizzabile in pratica**.
- La tecnica sarebbe efficiente se potessimo **conoscere il grafo dall'inizio**, ma così non è: uno scheduler deve operare **"incrementalmente"**, cioè a ogni richiesta di operazione decidere se eseguirla subito oppure fare qualcos'altro; **non è praticabile** mantenere il grafo, aggiornarlo e verificarne l'aciclicità a ogni richiesta di operazione.
- Inoltre, la tecnica si basa sull'ipotesi di **commit-proiezione**.
- In pratica si utilizzano tecniche che:
	- **garantiscono la conflict-serializzabilità senza dover costruire il grafo**;
	- **non richiedono l'ipotesi della commit-proiezione**.

---

## 9. Controllo di concorrenza basato su lock

**Idea (locking):** proteggere le operazioni di lettura e scrittura tramite l'esecuzione di opportune **primitive** (`read lock`, `write lock` e `unlock`).

Lo **scheduler (lock manager)** riceve dalle transazioni $T_1, T_2, \dots, T_n$ una sequenza di richieste di esecuzione di tali primitive e **ne determina la correttezza** mediante l'ispezione di un'opportuna **struttura dati**.

Obiettivo: definire un **protocollo che garantisca a priori la conflict-serializzabilità**.

> [!abstract] Vincoli del locking
> - Tutte le **letture** sono precedute da `r_lock` (**lock condiviso**, *shared*) e seguite da `unlock`.
> - Tutte le **scritture** sono precedute da `w_lock` (**lock esclusivo**) e seguite da `unlock`.

**Osservazioni:**
- Le regole di precedenza **non sono strette**: possibile **ritardo** tra l'esecuzione di un lock (di lettura o scrittura) e l'esecuzione della corrispondente operazione.
- In alcuni sistemi è disponibile un **unico tipo di lock** (lock esclusivo).
- Quando una transazione **prima legge e poi scrive** un oggetto, può:
	- richiedere subito un lock esclusivo;
	- chiedere prima un lock condiviso e poi uno esclusivo (**lock upgrade**).

### 9.1 Gestione dei lock
- **Trasformare le transazioni aggiungendo i comandi di lock**, sulla base della conoscenza delle assegnazioni precedenti, in modo da garantire la serializzabilità.
- **Memorizzare** tali assegnazioni in una **tabella di lock**.

Esempio: $T_1$ e $T_2$ chiedono $w_i(A) \dots r_j(A) \dots$; lo scheduler, consultando la *lock table*, invia alla base di dati
$$l_i(A) \dots w_i(A) \dots u_i(A) \dots l_j(A) \dots r_j(A) \dots u_j(A) \dots$$

**Tabella dei lock** (esempio):

| Data item | Lista lock | Lista d'attesa |
|---|---|---|
| A | [t1, r] [t2, r] | [t3, w] |
| B | [t4, w] | [t5, w] [t6, r] |
| … | … | … |

### 9.2 Tabella dei conflitti (politica con shared lock)
Ogni cella indica **esito / nuovo stato** della risorsa.

| Richiesta \ Stato | free | r_locked | w_locked |
|---|---|---|---|
| `r_lock` | OK / r_locked | OK / r_locked | **NO** / w_locked |
| `w_lock` | OK / w_locked | **NO** / r_locked | **NO** / w_locked |
| `unlock` | error | OK / depends | OK / free |

- **NO = conflitto**: se la risorsa non è concessa, la transazione richiedente è **posta in attesa**, fino a quando la risorsa non diventa disponibile.
- Il lock condiviso (*shared lock*) consente a più $t$ di accedere in lettura.
- `unlock` **libera** la risorsa solo se non vi sono altre transazioni che operano in lettura su di essa ("depends").
- Si usa un **contatore** per tener conto del numero di transazioni che bloccano in lettura una risorsa.

### 9.3 Transazioni ben formate e schedule legali
> [!abstract] Regola #1 — Transazione ben formata
> Ogni azione $p(A)$ (lettura o scrittura di $A$) deve essere contenuta in una **"sezione critica"** definita da una coppia di lock:
> $$T_i:\ \dots\ l_i(A)\ \dots\ w_i(A)\ \dots\ u_i(A)\ \dots$$
> Le transazioni sono in genere **automaticamente ben formate** (lock/unlock inseriti in modo trasparente all'applicazione).

> [!abstract] Regola #2 — Schedule legale
> Ogni coppia lock–unlock in uno schedule deve essere **esclusiva**:
> $$S = \dots\ l_i(A)\ \dots\dots\ u_i(A)\ \dots \quad \text{(non ci sono altri } l_j(A) \text{ in mezzo)}$$

**Esempio:**
$$S = l_1(A)\ l_1(B)\ r_1(A)\ w_1(B)\ l_2(B)\ u_1(A)\ u_1(B)\ r_2(B)\ w_2(B)\ u_2(B)\ l_3(B)\ r_3(B)\ u_3(B)$$
- La transazione $t_1$ è **ben formata** ($r_1(A)$ e $w_1(B)$ sono dentro le rispettive coppie lock/unlock), analogamente per le altre.
- Lo schedule **non è legale**: $l_2(B)$ compare **tra** $l_1(B)$ e $u_1(B)$.

### 9.4 Le due regole non bastano
Riprendiamo lo schedule **non serializzabile** $s_4$ (vedi [[#6.1 Esempio con due transazioni su A e B]]) aggiungendo i lock:

| $t_1$ | $t_2$ | A | B |
|---|---|---|---|
| bot; $l_1(A)\,r_1(A)$; $A := A+100$; $w_1(A)\,u_1(A)$ | bot | 125 | 25 |
| | $l_2(A)\,r_2(A)$; $A := A\cdot 2$; $w_2(A)\,u_2(A)$ | **250** | 25 |
| | $l_2(B)\,r_2(B)$; $B := B\cdot 2$; $w_2(B)\,u_2(B)$; commit | 250 | 50 |
| $l_1(B)\,r_1(B)$; $B := B+100$; $w_1(B)\,u_1(B)$; commit | | 250 | **150** |

$$l_1(A)r_1(A)w_1(A)u_1(A)\,l_2(A)r_2(A)w_2(A)u_2(A)\,l_2(B)r_2(B)w_2(B)u_2(B)\,l_1(B)r_1(B)w_1(B)u_1(B)$$

> [!warning]
> Le transazioni sono ben formate e lo schedule è legale, eppure il risultato (250, 150) **non è serializzabile**: le due regole **non sono sufficienti** a garantire la serializzabilità!!

---

## 10. Locking a due fasi (2PL)

> [!abstract] Regola #3 — 2PL
> In ogni transazione **tutte le richieste di lock precedono tutti gli unlock**:
> $$T_i:\ \dots\ \underbrace{l_i(A)\ \dots}_{\text{no unlock}}\ \dots\ \underbrace{u_i(A)\ \dots}_{\text{no lock}}$$
> Una transazione, **dopo aver rilasciato un lock, non può acquisirne altri**.

- Usato da **quasi tutti i sistemi**.
- Garantisce **"a priori" la conflict-serializzabilità**.
- Basato su due regole: **"proteggere"** tutte le letture e scritture con lock; un **vincolo sulle richieste e i rilasci** dei lock.

Il numero di lock ottenuti da $T_i$ nel tempo cresce nella **fase crescente** (*growing phase*) e decresce nella **fase calante** (*shrinking phase*):

```mermaid
flowchart LR
  G["Growing phase<br/>(solo acquisizioni di lock)"] --> P["Punto di lock<br/>(massimo numero di lock)"] --> SH["Shrinking phase<br/>(solo rilasci)"]
```

### 10.1 Esempio: lo schedule precedente viola il 2PL
Nello schedule di [[#9.4 Le due regole non bastano]], $t_1$ esegue $u_1(A)$ e **poi** $l_1(B)$: lock dopo un unlock → **non è 2PL**.

### 10.2 Esempio: uso di 2PL
| $t_1$ | $t_2$ | A | B |
|---|---|---|---|
| bot | bot | 25 | 25 |
| $l_1(A)\,r_1(A)$; $A := A+100$; $w_1(A)$ | | 125 | |
| $l_1(B)\,u_1(A)\,r_1(B)$ | | | |
| $B := B+100$ | $l_2(A)\,r_2(A)$ | | |
| $w_1(B)\,u_1(B)$; commit | $A := A\cdot 2$; $w_2(A)$ | 250 | 125 |
| | $l_2(B)\,u_2(A)\,r_2(B)$; $B := B\cdot 2$ | | |
| | $w_2(B)\,u_2(B)$; commit | | 250 |

$$l_1(A)r_1(A)w_1(A)\,l_1(B)u_1(A)\,r_1(B)\,l_2(A)r_2(A)w_2(A)\,w_1(B)u_1(B)\,l_2(B)u_2(A)r_2(B)w_2(B)u_2(B)$$

> [!tip]
> $t_1$ acquisisce $l_1(B)$ **prima** di rilasciare $A$: il **2PL previene il ghost update senza annullare la concorrenza** (il risultato 250, 250 coincide con lo schedule seriale $t_1\,t_2$).

### 10.3 2PL e CSR
> [!important]
> Ogni schedule **2PL** è anche **conflict-serializzabile**, ma non necessariamente viceversa.

$r_1(x)\ w_1(x)\ r_2(x)\ w_2(x)\ r_3(y)\ w_1(y)$ **non è in 2PL** ma **è in CSR**: grafo dei conflitti $t_3 \to t_1 \to t_2$ (aciclico). *(integrazione)* Non è 2PL perché $t_1$ deve rilasciare il lock su $x$ prima di $r_2(x)$ e poi dovrebbe acquisire il lock su $y$ per $w_1(y)$.

```mermaid
flowchart LR
  t3((t3)) -->|"r3(y) w1(y)"| t1((t1))
  t1 -->|"w1(x) r2(x)"| t2((t2))
```

$$\text{Seriali} \subset \text{2PL} \subset \text{CSR} \subset \text{VSR} \subset \text{Schedule}$$

### 10.4 2PL e anomalie
| Il 2PL **risolve** | Il 2PL **non risolve** |
|---|---|
| perdita di aggiornamento | lettura sporca |
| aggiornamento fantasma | inserimento fantasma |
| letture inconsistenti | |

### 10.5 Concorrenza e fallimento di transazioni
Le transazioni **possono fallire** (niente più "commit-proiezione"); rischio di:
- **rollback a cascata** ("effetto domino"): se $t_i$ ha letto un dato scritto da $t_k$ e $t_k$ fallisce → anche $t_i$ deve fallire;
- **letture sporche**: se $t_i$ ha letto un dato scritto da $t_k$ e $t_k$ fallisce, ma nel frattempo $t_i$ è andata in commit, allora abbiamo l'anomalia.

**Come evitarli:**
- letture sporche: **NO commit** fino al commit di tutte le transazioni da cui ha letto → schedule **recuperabili** (*recoverable*);
- rollback a cascata: **NO lettura** di dati scritti da transazioni che **non sono ancora andate in commit**.

### 10.6 Locking a due fasi stretto (Strict 2PL)
> [!abstract] 2PL stretto
> Condizione aggiuntiva: **i lock possono essere rilasciati solo dopo il commit o l'abort**.

- Supera la necessità dell'ipotesi di **commit-proiezione** (ed **elimina il rischio di letture sporche**).
- Questa versione di 2PL viene usata nei **sistemi commerciali**.
- E l'**inserimento fantasma**?? → **lock di predicato**: impediamo anche la **scrittura di nuovi oggetti che soddisfino il predicato**.

---

## 11. Livelli di isolamento in pratica

- Finora abbiamo trattato l'isolamento definito dalla nozione di **serializability**, che comporta **limitazioni nel grado di concorrenza** ottenibile.
- Nella pratica, **applicazioni diverse hanno esigenze di isolamento diverse**.
- **Idea:** accettare un livello di isolamento **inferiore** a serializability — livelli inferiori a "serializable" comportano la **ricomparsa di anomalie**.
- È quindi possibile definire **diversi livelli di isolamento**: ogni transazione può scegliere il livello **compatibile con la propria semantica**.

### 11.1 Tipi di transazioni
- **read-only**: non possono modificare né il contenuto né lo schema della base di dati e vengono gestite con i soli **lock condivisi** (read lock);
- **read-write** (default).

### 11.2 Come si realizzano i livelli
- Le **scritture** sono **sempre in 2PL stretto** (e quindi si evita sempre la **perdita di aggiornamento**).
- `read uncommitted`, `read committed`, `repeatable read` consentono di **rinunciare, per le sole operazioni di lettura**, ad alcuni requisiti di isolamento → **migliori prestazioni**, ma **possibilità di inconsistenze**.
- `serializable` (**default**) garantisce **tutti** i requisiti di isolamento.

| Livello | Realizzazione | Effetto |
|---|---|---|
| `read uncommitted` (utile per transazioni in sola lettura) | la transazione **non chiede lock** e **non osserva i lock esclusivi** | poiché è read-only, non produce informazioni scorrette; può presentare **tutte le anomalie** (tranne la perdita di aggiornamento) |
| `read committed` | richiede **lock condiviso** in lettura (e rispetta gli altri) ma **lo rilascia subito** (no 2PL) | poiché le scritture rispettano il 2PL stretto, **non può leggere dati intermedi**: evita, oltre alla perdita di aggiornamento, le **letture sporche**; **non** evita le altre anomalie |
| `repeatable read` | è applicato **2PL stretto** ma **solo a livello di tupla** | evita **tutte le anomalie ad eccezione dell'inserimento fantasma** (non impedisce l'inserimento di nuove tuple) |
| `serializable` | **2PL stretto e lock di predicato** | garantisce **tutti** i requisiti di isolamento |

```mermaid
flowchart LR
  subgraph S["Schedule"]
    subgraph V["VSR"]
      subgraph C["CSR"]
        subgraph P["2PL"]
          SE["Seriali"]
        end
      end
    end
  end
```

---

## 12. Controllo di concorrenza basato su timestamp (TS)

- **Tecnica alternativa al 2PL**.
- **Timestamp**: identificatore che definisce un **ordinamento totale** sugli eventi di un sistema.
- Le transazioni sono quindi naturalmente **ordinate secondo l'ordine di arrivo**.
- Le transazioni **eseguono liberamente**.
- A ogni operazione r/w, lo scheduler controlla che i timestamp delle transazioni coinvolte **non violino l'ordinamento seriale**: se lo violano, **le uccide**.

Lo scheduler mantiene **due contatori per ogni oggetto** $x$:
- $RTM(x)$ = il timestamp $ts$ **più grande** fra i $ts$ delle transazioni che hanno letto $x$ (**ultima lettura** di $x$);
- $WTM(x)$ = il timestamp $ts$ della transazione che ha eseguito l'**ultima scrittura** di $x$.

### 12.1 Politica dello scheduler
Lo scheduler riceve richieste di letture e scritture, con indicato il timestamp della transazione:

> [!abstract] Regole TS
> 1. **read(x, ts)**: se $ts < WTM(x)$ la richiesta è **respinta** e la transazione viene **uccisa**; altrimenti la richiesta è accolta e $RTM(x) = \max\{RTM(x),\ ts\}$.
> 2. **write(x, ts)**: se $ts < WTM(x)$ **o** $ts < RTM(x)$ la richiesta è **respinta** e la transazione viene **uccisa**; altrimenti la richiesta è accolta e $WTM(x) = ts$.
> 3. Funziona sotto l'ipotesi di **commit-proiezione**.

### 12.2 Esempio
Stato iniziale: $RTM(x) = 7$, $WTM(x) = 4$.

| Richiesta | Risposta | Nuovo valore |
|---|---|---|
| read(x, 6) | ok | — |
| read(x, 8) | ok | $RTM(x) = 8$ |
| read(x, 9) | ok | $RTM(x) = 9$ |
| write(x, 8) | **no**, $t_8$ uccisa | — |
| write(x, 11) | ok | $WTM(x) = 11$ |
| read(x, 10) | **no**, $t_{10}$ uccisa | — |

### 12.3 TS e anomalie
Ciascuna anomalia è evitata da una delle tre regole:
- **Letture inconsistenti** → regola **1**: la seconda $r_1(A,x)$ ha $ts_1 < WTM(A) = ts_2$ (perché $t_2$ ha scritto $A$ nel frattempo) → $t_1$ viene uccisa.
- **Aggiornamento fantasma** → regola **1**: $r_1(B,z)$ ha $ts_1 < WTM(B) = ts_2$ → $t_1$ viene uccisa.
- **Perdita di aggiornamento** → regola **2**: $w_1(A,x)$ arriva dopo $r_2(A,x)$, quindi $ts_1 < RTM(A) = ts_2$ → $t_1$ viene uccisa.
- **Lettura sporca** → regola **3**: occorre **"bufferizzare" le scritture fino al commit**; $r_2(A,x)$ viene messa **in attesa** finché $t_1$ non termina (vedi [[#3.2 Lettura sporca (dirty read)]]).

### 12.4 Limiti di TS
- Comporta l'**uccisione di un gran numero di transazioni**.
- Opera sotto l'assunzione di **commit-proiezione** → per superarla bisogna **bufferizzare le scritture**, effettuarle e trascriverle in memoria di massa **solo dopo il commit**; le **letture** da parte di altre transazioni dei dati memorizzati nel buffer e in attesa di commit vengono a loro volta **messe in attesa del commit** della transazione scrivente (meccanismi di attesa analoghi a quelli del **2PL stretto**).

### 12.5 TS multiversione
Mantenere **diverse versioni** degli oggetti nella BD: ogni volta che una transazione scrive, la vecchia copia **non viene persa**, ma ne viene creata una nuova.

- $RTM(x)$: unico timestamp di lettura;
- $WTM_n(x)$: ts della transazione che per ultima ha aggiornato $x = x_n$;
- $WTM_k(x)$, con $k < n$: ts delle transazioni corrispondenti ad aggiornamenti precedenti; $x_k$ il corrispondente valore.

> [!abstract] Regole TS multiversione
> - **read(x, ts)**: è **sempre accettata**; il valore letto è $x_n$ se $ts > WTM_n(x)$, altrimenti è $x_i$ con $WTM_i(x) \le ts < WTM_{i+1}(x)$.
> - **write(x, ts)**: se $ts < WTM_n(x)$ o $ts < RTM(x)$ la transazione viene **uccisa**; altrimenti la richiesta è accettata e $WTM_{n+1}(x) = ts$.

---

## 13. 2PL vs TS

**Sono incomparabili:**

| Caso | Schedule |
|---|---|
| in TS ma **non** in 2PL | $r_1(x)\ w_2(x)\ r_3(x)\ r_1(y)\ w_2(y)$ |
| in 2PL ma **non** in TS | $r_2(x)\ w_2(x)\ r_1(x)\ w_1(x)$ |
| in TS **e** in 2PL | $r_1(x)\ r_2(y)\ w_2(y)\ w_1(x)\ r_2(x)\ w_2(x)$ |

*(integrazione)* Nel primo, 2PL fallisce perché $t_1$ dovrebbe rilasciare $x$ prima di $w_2(x)$ e poi acquisire $y$; nel secondo, TS uccide $t_1$ perché $r_1(x)$ arriva dopo $w_2(x)$ con $ts_1 < ts_2$.

```mermaid
flowchart LR
  subgraph TUTTI["Tutti gli schedule"]
    subgraph V["VSR"]
      subgraph C["CSR"]
        TS["TS"]
        subgraph PL["2PL"]
          SE["Seriali"]
        end
      end
    end
  end
```

TS e 2PL sono due sottoinsiemi **sovrapposti** (né l'uno contiene l'altro) di CSR; nella figura delle slide gli schedule **seriali** stanno dentro 2PL e sono attraversati dall'insieme TS (*(integrazione)* uno schedule seriale è in TS solo se l'ordine delle transazioni rispetta quello dei timestamp).

### 13.1 Confronto lock vs timestamp

| | 2PL | Metodo TS |
|---|---|---|
| **Transazioni rifiutate** | Attesa | Uccise e riavviate |
| **Ordine** | Imposto dai conflitti | Imposto da TS |
| **Attesa esito** | Incremento tempo di blocco | Condizioni di attesa |
| **Problemi** | Deadlock | Restart molto lento (> tempo attesa 2PL) |

- **Timestamp** è superiore in genere quando le transazioni sono **read only**, o quando è **raro** che transazioni concorrenti leggano e scrivano lo stesso elemento.
- **Locking** è superiore nelle situazioni di **alto conflitto** perché:
	- certamente il locking **ritarda** le transazioni quando sono in attesa di lock e può anche portare a **rollback in caso di deadlock**;
	- ma la **probabilità di rollback** è di molto superiore nel caso di timestamp, dando luogo a **ritardi medi molto superiori** che nel locking.

### 13.2 Commenti
- **2PL** può causare **deadlock**.
- **TS** non provoca deadlock ma costringe a un **alto numero di restart**.
- Le **ripartenze** sono di solito **più costose delle attese** → **conviene il 2PL**.
- I DBMS commerciali utilizzano **varianti** di queste tecniche che cercano di limitarne gli inconvenienti, specie dal punto di vista delle prestazioni.

---

## 14. Lock management

Il **lock manager** (lm) offre le seguenti funzioni:
- `r_lock(t, x, errcode, timeout)`
- `w_lock(t, x, errcode, timeout)`
- `unlock(t, x)`

dove `errcode` $= 0$ se la richiesta è soddisfatta, $\neq 0$ se non è soddisfatta; `timeout` è l'**attesa massima nella coda**.

- Se una richiesta **non può essere soddisfatta**, la transazione è messa in una **coda associata alla risorsa** e il processo deve **attendere**.
- Quando una risorsa è **rilasciata**, il lm assegna la risorsa alla **prima transazione nella coda**.
- Se un **timeout scade** → la transazione può richiedere un **rollback** o richiedere **di nuovo il lock**.
