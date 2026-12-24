---
tags: [basi-di-dati, transazioni, concorrenza, 2pl, timestamp, serializzabilita, esercizi]
fonte: EserciziTecn2627.pdf (Prof. V. de Nitto Personè)
---

# Esercizi — controllo della concorrenza

> [!info] Fonte
> Slides *"Esercizi sul controllo della concorrenza"* — Prof. Vittoria de Nitto Personè (22/12/26).
> Teoria: [[Gestione delle transazioni - Concorrenza]] (in particolare [[Gestione delle transazioni - Concorrenza#10.6 Locking a due fasi stretto (Strict 2PL)|2PL stretto]], [[Gestione delle transazioni - Concorrenza#12.1 Politica dello scheduler|regole TS]] e [[Gestione delle transazioni - Concorrenza#13. 2PL vs TS|2PL vs TS]]) · [[00 Indice|Indice]]

## 1. Esercizio 1: testo

Considerare le seguenti richieste ricevute da un gestore del controllo di concorrenza:

$$r_3(x)\ r_2(x)\ r_4(y)\ w_2(x)\ c_2\ r_6(y)\ r_1(x)\ c_1\ w_3(x)\ c_3\ w_4(y)\ c_4\ w_7(x)\ c_7\ w_6(y)\ c_6\ r_5(x)\ c_5$$

Indicare i possibili effetti del controllo della concorrenza, definendo **quali operazioni vengono eseguite e in quale ordine**, prodotti da controllori dei due tipi principali: **2PL stretto** e **Timestamp**.

Notazione: $c_i$ = commit di $t_i$, $a_i$ = abort (uccisione) di $t_i$.

---

## 2. Soluzione con 2PL stretto

### 2.1 Ipotesi
- **a)** quando una transazione viene bloccata a causa della mancata concessione di un lock, **le sue richieste "rinviate"** arrivano poi una dopo l'altra, quando il lock viene concesso;
- **b)** lo **stallo** viene immediatamente rilevato e viene risolto **uccidendo la transazione che ha formulato l'ultima delle richieste** che hanno causato lo stallo;
- **c)** ogni transazione uccisa per risolvere lo stallo viene **riavviata subito** ed è in grado di richiedere immediatamente **le azioni svolte in precedenza** (dopo però le concessioni di lock rese possibili dalla sua uccisione).

### 2.2 Svolgimento passo per passo
Le slide usano, per ogni risorsa, una tabella con *transazione in attesa*, *transazione su cui è bloccata*, *transazione uccisa*. Le motivazioni nella terza colonna sono un'*(integrazione)*.

| Richiesta | Esito | Perché | Operazioni eseguite |
|---|---|---|---|
| $r_3(x)\ r_2(x)\ r_4(y)$ | concesse | lock condivisi compatibili | $r_3(x)\ r_2(x)\ r_4(y)$ |
| $w_2(x)\ c_2$ | $t_2$ **in attesa** di $t_3$ | $t_3$ ha il lock condiviso su $x$; anche $c_2$ è rinviato | — |
| $r_6(y)$ | concessa | $y$ è bloccato solo in lettura da $t_4$ | $r_6(y)$ |
| $r_1(x)\ c_1$ | concesse | $x$ è bloccato solo in lettura | $r_1(x)\ c_1$ |
| $w_3(x)$ | $t_3$ in attesa di $t_2$ → **stallo** | $t_2$ attende $t_3$ e $t_3$ attende $t_2$ | **$a_3$** (ultima richiesta) |
| *(sblocco)* | $t_2$ ottiene il lock | l'uccisione di $t_3$ libera $x$ | $w_2(x)\ c_2$ |
| *(riavvio di $t_3$)* | concesse | $x$ è libero dopo $c_2$ | $r_3(x)\ w_3(x)\ c_3$ |
| $w_4(y)\ c_4$ | $t_4$ **in attesa** di $t_6$ | $t_6$ ha il lock condiviso su $y$ | — |
| $w_7(x)\ c_7$ | concesse | $x$ è libero | $w_7(x)\ c_7$ |
| $w_6(y)$ | $t_6$ in attesa di $t_4$ → **stallo** | $t_4$ attende $t_6$ e $t_6$ attende $t_4$ | **$a_6$** (ultima richiesta) |
| *(sblocco)* | $t_4$ ottiene il lock | l'uccisione di $t_6$ libera $y$ | $w_4(y)\ c_4$ |
| *(riavvio di $t_6$)* | concesse | $y$ è libero dopo $c_4$ | $r_6(y)\ w_6(y)\ c_6$ |
| $r_5(x)\ c_5$ | concesse | $x$ è libero | $r_5(x)\ c_5$ |

### 2.3 Code nei momenti di stallo

**Coda di $x$** all'arrivo di $w_3(x)$:

| t in attesa | t su cui è bloccata | t uccisa |
|---|---|---|
| 2 | 3 | |
| 3 | 2 | **3** |

**Coda di $y$** all'arrivo di $w_6(y)$:

| t in attesa | t su cui è bloccata | t uccisa |
|---|---|---|
| 4 | 6 | |
| 6 | 4 | **6** |

```mermaid
flowchart LR
  subgraph X["Stallo su x"]
    t2((t2)) -->|"attende"| t3((t3))
    t3 -->|"attende"| t2
  end
  subgraph Y["Stallo su y"]
    t4((t4)) -->|"attende"| t6((t6))
    t6 -->|"attende"| t4
  end
```

### 2.4 Schedule risultante
$$r_3(x)\ r_2(x)\ r_4(y)\ r_6(y)\ r_1(x)\ c_1\ \mathbf{a_3}\ w_2(x)\ c_2\ r_3(x)\ w_3(x)\ c_3\ w_7(x)\ c_7\ \mathbf{a_6}\ w_4(y)\ c_4\ r_6(y)\ w_6(y)\ c_6\ r_5(x)\ c_5$$

**2 transazioni abortite** ($t_3$ e $t_6$).

---

## 3. Soluzione con Timestamp

### 3.1 Ipotesi
- **a)** l'**identificatore** della transazione corrisponde al **timestamp** (quindi $t_i$ è più giovane di $t_j$ sse $i > j$);
- **b)** ogni transazione uccisa viene **riavviata subito** (con un **timestamp opportuno**) ed è in grado di richiedere immediatamente le azioni svolte in precedenza.

> [!note] Timestamp di riavvio
> Una transazione $t_i$ riavviata riceve un timestamp della forma $k.i$: per esempio $t_2$ riparte come $4.2$. *(integrazione)* $k$ è il timestamp più alto già incontrato, così la transazione riavviata risulta più giovane di tutte quelle arrivate prima di lei, ma più vecchia della successiva ($4 < 4.2 < 6$).

### 3.2 Svolgimento passo per passo

| Richiesta | Controllo | Esito | Operazioni eseguite |
|---|---|---|---|
| $r_3(x)$ | — | ok, $RTM(x)=3$ | $r_3(x)$ |
| $r_2(x)$ | — | ok, $RTM(x)=\max\{3,2\}=3$ | $r_2(x)$ |
| $r_4(y)$ | — | ok, $RTM(y)=4$ | $r_4(y)$ |
| $w_2(x)$ | $2 < RTM(x)=3$ | $t_2$ **uccisa**, riparte come $4.2$; $RTM(x)=WTM(x)=4.2$ | $a_2\ r_{4.2}(x)\ w_{4.2}(x)\ c_{4.2}$ |
| $r_6(y)$ | — | ok, $RTM(y)=6$ | $r_6(y)$ |
| $r_1(x)$ | $1 < WTM(x)=4.2$ | $t_1$ **uccisa**, riparte come $6.1$; $RTM(x)=6.1$ | $a_1\ r_{6.1}(x)\ c_{6.1}$ |
| $w_3(x)$ | $3 < RTM(x)=6.1$ | $t_3$ **uccisa**, riparte come $6.3$; $RTM(x)=WTM(x)=6.3$ | $a_3\ r_{6.3}(x)\ w_{6.3}(x)\ c_{6.3}$ |
| $w_4(y)$ | $4 < RTM(y)=6$ | $t_4$ **uccisa**, riparte come $6.4$; $RTM(y)=WTM(y)=6.4$ | $a_4\ r_{6.4}(y)\ w_{6.4}(y)\ c_{6.4}$ |
| $w_7(x)$ | $7 > 6.3$ | ok, $WTM(x)=7$ | $w_7(x)\ c_7$ |
| $w_6(y)$ | $6 < RTM(y)=6.4$ | $t_6$ **uccisa**, riparte come $7.6$; $RTM(y)=WTM(y)=7.6$ | $a_6\ r_{7.6}(y)\ w_{7.6}(y)\ c_{7.6}$ |
| $r_5(x)$ | $5 < WTM(x)=7$ | $t_5$ **uccisa**, riparte come $7.6.5$; $RTM(x)=7.6.5$ | $a_5\ r_{7.6.5}(x)\ c_{7.6.5}$ |

### 3.3 Evoluzione dei contatori

**Risorsa $x$**

| RTM | WTM | t uccisa |
|---|---|---|
| 3 | | 2 |
| 4.2 | 4.2 | 1 |
| 6.1 | | 3 |
| 6.3 | 6.3 | |
| | 7 | 5 |
| 7.6.5 | | |

**Risorsa $y$**

| RTM | WTM | t uccisa |
|---|---|---|
| 4 | | |
| 6 | | 4 |
| 6.4 | 6.4 | 6 |
| 7.6 | 7.6 | |

Una cella vuota indica che il contatore non è cambiato in quel passo; la transazione uccisa è quella respinta a causa dei valori presenti in quel momento.

### 3.4 Schedule risultante
$$r_3(x)\ r_2(x)\ r_4(y)\ \mathbf{a_2}\ r_{4.2}(x)\ w_{4.2}(x)\ c_{4.2}\ r_6(y)\ \mathbf{a_1}\ r_{6.1}(x)\ c_{6.1}\ \mathbf{a_3}\ r_{6.3}(x)\ w_{6.3}(x)\ c_{6.3}$$
$$\mathbf{a_4}\ r_{6.4}(y)\ w_{6.4}(y)\ c_{6.4}\ w_7(x)\ c_7\ \mathbf{a_6}\ r_{7.6}(y)\ w_{7.6}(y)\ c_{7.6}\ \mathbf{a_5}\ r_{7.6.5}(x)\ c_{7.6.5}$$

---

## 4. Confronto: livello di concorrenza

Il **livello di concorrenza** si legge dalla sequenza con cui le transazioni si alternano, considerando solo le esecuzioni andate a buon fine.

| Controllore | Alternanza delle transazioni | Transazioni abortite |
|---|---|---|
| Richieste originarie | $t_3\ t_2\ t_4\ t_2\ t_6\ t_1\ t_3\ t_4\ t_7\ t_6\ t_5$ | — |
| **2PL stretto** | $t_2\ t_4\ t_1\ t_2\ t_3\ t_7\ t_4\ t_6\ t_5$ | **2** ($t_3$, $t_6$) |
| **Timestamp** | $t_2\ t_1\ t_3\ t_4\ t_7\ t_6\ t_5$ | **quasi tutte!!** (*integrazione*: 6 su 7, si salva solo $t_7$) |

> [!important] Conclusione
> Con il **timestamp** il livello di concorrenza è **0**: ogni transazione compare una sola volta, cioè le esecuzioni valide sono di fatto **seriali**. Con il **2PL stretto** resta un po' di concorrenza ($t_2$ e $t_4$ si alternano con altre) e gli abort sono solo due. È un caso ad **alto conflitto**, in cui il locking è superiore (vedi [[Gestione delle transazioni - Concorrenza#13.1 Confronto lock vs timestamp]]).

---

## 5. Esercizio 2: schedule VSR e CSR

**Testo.** Siano date le seguenti 3 transazioni:

- $t_1:\ r_1(x)\ r_1(y)\ w_1(y)$
- $t_2:\ r_2(x)\ w_2(x)$
- $t_3:\ r_3(x)\ r_3(z)\ w_3(z)$

Determinare (se esistono) uno schedule, **non seriale**, **view-serializzabile** ed uno schedule, **non seriale**, **conflict-serializzabile** delle transazioni considerate.

### 5.1 Svolgimento (integrazione)
Le slide riportano solo il testo; la soluzione seguente è un'*(integrazione)*.

**Conflitti possibili.** $y$ è usato solo da $t_1$ e $z$ solo da $t_3$; su $x$ l'unica scrittura è $w_2(x)$. Restano quindi due sole coppie in conflitto:
- $r_1(x)$ – $w_2(x)$
- $r_3(x)$ – $w_2(x)$

**Uno schedule non seriale:**
$$S = r_1(x)\ r_3(x)\ r_1(y)\ w_1(y)\ r_2(x)\ w_2(x)\ r_3(z)\ w_3(z)$$

$r_1(x)$ e $r_3(x)$ precedono $w_2(x)$, quindi il grafo dei conflitti è:

```mermaid
flowchart LR
  t1((t1)) -->|"r1(x) w2(x)"| t2((t2))
  t3((t3)) -->|"r3(x) w2(x)"| t2
```

- Il grafo è **aciclico** → $S$ è in **CSR**, equivalente allo schedule seriale $t_1\ t_3\ t_2$.
- Poiché $\text{CSR} \subset \text{VSR}$ (vedi [[Gestione delle transazioni - Concorrenza#8.2 CSR e VSR]]), $S$ è **anche view-serializzabile**: lo stesso schedule risponde a entrambe le domande. Verifica diretta: tutte le letture leggono i valori iniziali e le scritture finali sono $w_1(y)$, $w_2(x)$, $w_3(z)$, come in $t_1\ t_3\ t_2$.

> [!tip] Osservazione
> Tra $t_1$ e $t_2$ c'è una sola coppia in conflitto, lo stesso tra $t_3$ e $t_2$, e nessuna tra $t_1$ e $t_3$: il grafo non può mai contenere un ciclo. **Ogni** schedule di queste tre transazioni è quindi in CSR, e non ne esiste uno in VSR ma non in CSR.
