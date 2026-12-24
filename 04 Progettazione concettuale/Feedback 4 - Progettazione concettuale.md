---
tags: [basi-di-dati, progettazione, entity-relationship, generalizzazione, design-pattern, feedback, ripasso]
fonte: feedback4_2627.pdf (Prof. V. de Nitto Personè)
---

# Feedback 4 — progettazione concettuale (ripasso)

> [!info] Fonte
> Slides *"Feedback 4"* — Prof. Vittoria de Nitto Personè (classe a.a. 26/27, 22/12/26).
> Approfondisce: [[Progettazione concettuale - Metodologia e strategie]] · [[Modello ER esteso]] · [[Modello Entity-Relationship]] · altri feedback: [[Feedback 2 - Modello relazionale e vincoli]], [[Feedback 3 - Algebra relazionale]] · [[00 Indice|Indice]]

> [!tip] Notazione dei diagrammi
> **Rettangolo** = entità, **rombo** = associazione, **cerchio** = attributo (● = identificatore). Freccia spessa = generalizzazione **totale**, freccia tratteggiata = **parziale**.

## 1. Le domande poste alla classe
1. Considerando la progettazione concettuale, spiegare in modo chiaro e sintetico **il suo specifico obiettivo**.
2. Indicare una richiesta di chiarimento sulla progettazione concettuale.

| Feedback | Data | Risposte |
|---|---|---|
| 1 | 2/10 | 52 |
| 2 | 14/10 | 49 |
| 3 | 11/11 | 39 |
| **4** | **2/12** | **24** |

Esito della domanda 1: **NI: 14** (vaghi, imprecisi) — **SI: 10**.

## 2. L'obiettivo della progettazione concettuale

Risposte degli studenti riportate nelle slide (abbreviazioni sciolte):
- Serve a **tradurre** *(parola mancante nella slide)* i **requisiti informali** della realtà d'interesse in una **rappresentazione formale**. È **indipendente dal DBMS** scelto; il risultato è il **diagramma E-R**.
- Ha l'obiettivo di rappresentare in modo chiaro le informazioni ricavate dall'**analisi dei requisiti**.
- Consiste nell'analisi della realtà che ci interessa modellare in modo **indipendente da qualsiasi sistema informatico o DBMS**, concentrandosi sulle **informazioni da rappresentare** e sulle **relazioni** tra di esse.
- L'obiettivo è definire **che cosa** vuole essere rappresentato **senza specificare il come**. È una parte della progettazione in cui **non viene considerata l'efficienza**. Il modello più diffuso è l'E-R.
- Nel processo di sviluppo di un sistema informativo, **dopo la raccolta e l'analisi dei requisiti**, ha come obiettivo la **descrizione del contenuto informativo** del sistema, producendo in output uno schema che raccoglie le principali entità, i relativi attributi e le associazioni che intercorrono tra esse (lo **schema E-R**). In questa fase si **trascurano gli aspetti di efficienza**.

(Vedi [[Progettazione concettuale - Metodologia e strategie#1. Collocazione nella metodologia]].)

## 3. Richieste di chiarimento emerse

| Richiesta | N. | Dove |
|---|---|---|
| niente | 10 | |
| design pattern | 3 | [[#6. Design pattern]] |
| generalizzazione | 3 | [[#4. Generalizzazione]] |
| storicizzazione ed evoluzione di un concetto | 3 | [[#6.2 Storicizzazione di entità]], [[#6.3 Evoluzione di concetto]] |
| storicizzazione | 3 | [[#6.2 Storicizzazione di entità]] |
| esempio di associazione ternaria ambigua | 2 | [[#7. Trasformazione di associazioni da n-arie a binarie]] |

---

## 4. Generalizzazione

- Nella progettazione concettuale, dall'analisi dei requisiti, può risultare che alcuni concetti (entità) risultino **simili o casi particolari**.
- Emerge quindi la necessità di evidenziare **sottoclassi** di alcune classi.

> [!abstract] Gerarchia concettuale
> È il **legame logico** tra un'entità **padre** $E$ ed alcune entità **figlie** $E_1, E_2, \dots, E_n$ dove:
> - $E$ è la **generalizzazione** di $E_1, E_2, \dots, E_n$;
> - $E_1, E_2, \dots, E_n$ sono **specializzazioni** di $E$;
> - ogni **proprietà** di $E$ è significativa per $E_1, E_2, \dots, E_n$;
> - una istanza di $E_k$ **è** anche istanza di $E$ (e di tutte le sue generalizzazioni);
> - una istanza di $E$ **può** essere una istanza di $E_k$.

```mermaid
flowchart BT
  E1[E1] --> E[E]
  E2[E2] --> E
  D["…"] --> E
  EN[En] --> E
```

- **totale**: ogni istanza dell'entità padre **deve** far parte di **una** delle entità figlie;
- **esclusiva**: ogni istanza dell'entità padre **deve** far parte di **una sola** delle entità figlie.

*(integrazione)* Letta alla lettera, la seconda frase descrive una generalizzazione totale **ed** esclusiva; l'esclusività da sola richiede **al più** una figlia (vedi [[Modello ER esteso#2. Generalizzazione e specializzazione]]).

### 4.1 Esempio: Persona, Lavoratore, Studente

```mermaid
flowchart BT
  P[Persona] ---|"(1,1)"| N{Nascita}
  N ---|"(0,N)"| C[Città]
  CF(("● Codice fiscale")) --- P
  NO((Nome)) --- P
  ET((Età)) --- P
  L[Lavoratore] --> P
  S[Studente] --> P
  ST((Stipendio)) --- L
```
Lavoratore e Studente **ereditano** le proprietà di Persona: codice fiscale, nome, età e la partecipazione a *Nascita*.

---

## 5. Esempio guidato: il centro benessere

### 5.1 Requisiti

> [!example] Testo (1)
> Un centro benessere offre ai propri clienti dei programmi di dieta personalizzati. A partire dal 2027 ha scelto di fornire ai propri esperti dietologi un sw per la gestione dei programmi alimentari dei clienti. A seguito di una lunga e tediosa intervista con i medici ed il proprietario del centro benessere, sono stati raccolti i seguenti requisiti:
>
> *Ci interessa suddividere gli alimenti in 7 gruppi fondamentali: 1) carne, pesci e uova; 2) latte e derivati; 3) cereali e derivati, tuberi; 4) legumi; 5) grassi e oli da condimento; 6) ortaggi e frutta fonti di vitamina A; 7) ortaggi e frutta fonti di vitamina B. I gruppi hanno una descrizione dettagliata e una lista di alimenti, tenendo conto che un alimento può essere solo in un gruppo fondamentale. Per ogni alimento, identificato dal proprio nome, vogliamo sapere quale è l'apporto energetico (in kilocalorie), i grammi di proteine, di lipidi (grassi), e di glucidi (carboidrati) per 100 gr. di prodotto. Vogliamo inoltre sapere i grammi (molto spesso frazioni di grammo) di vitamine per ciascun alimento e, per ogni vitamina, la sua descrizione.*

> [!example] Testo (2)
> *I medici, per i quali dobbiamo tenere le informazioni principali (ad esempio, nome cognome e codice fiscale) devono avere la possibilità di creare una dieta personalizzata per ciascun cliente scegliendo per ogni pasto principale della giornata (colazione, pranzo e cena) gli alimenti consigliati (o obbligatori, in caso di dieta ferrea). La dieta viene suddivisa sui sette giorni della settimana e ogni giorno può avere alimenti diversi in quantità.*

Occorrerà rispondere almeno alle seguenti interrogazioni:
- la **media delle calorie** per ciascun gruppo alimentare;
- gli **alimenti del lunedì** di tutte le diete prescritte dal dott. Davide (di cui conosciamo l'identificatore);
- la **quantità di lipidi** per ciascuna dieta.

### 5.2 I sette gruppi: generalizzazione totale ed esclusiva
Dalla frase *"suddividere gli alimenti in 7 gruppi fondamentali"*:

```mermaid
flowchart BT
  NO(("● Nome")) --- G[GRUPPO ALIMENTARE]
  DE((Descrizione)) --- G
  C["CARNE …"] ==> G
  L["LATTE …"] ==> G
  CE["CEREALI …"] ==> G
  LE[LEGUMI] ==> G
  GR["GRASSI …"] ==> G
  OA["ORTAGGI … A"] ==> G
  OB["ORTAGGI … B"] ==> G
```

### 5.3 Gruppo e alimento: part-of
*"I gruppi hanno […] una lista di alimenti, tenendo conto che un alimento può essere solo in un gruppo fondamentale"* → pattern **Part-of**, con cardinalità (1,1) dal lato di ALIMENTO:

```mermaid
flowchart LR
  G[GRUPPO ALIMENTARE] ---|"(1,n)"| A{Appartiene}
  A ---|"(1,1)"| AL[ALIMENTO]
  NG(("● Nome")) --- G
  DG((Descrizione)) --- G
  NA(("● Nome")) --- AL
  K((Kcal)) --- AL
  P((Proteine)) --- AL
  GL((Glucidi)) --- AL
  GS((Grassi)) --- AL
```
Proteine, glucidi e grassi sono espressi in **grammi per 100 gr di prodotto**.

### 5.4 Alimento e vitamina
*"Vogliamo inoltre sapere i grammi (molto spesso frazioni di grammo) di vitamine per ciascun alimento e, per ogni vitamina, la sua descrizione"*:

```mermaid
flowchart LR
  AL[ALIMENTO] ---|"(0,n)"| C{Contiene}
  C ---|"(1,n)"| V[VITAMINA]
  M((Milligrammi)) --- C
  NV(("● Nome")) --- V
  DV((Descrizione)) --- V
```
- La quantità dipende dalla **coppia** alimento-vitamina: è quindi un **attributo dell'associazione**.
- Poiché si tratta di frazioni di grammo, l'unità scelta è **milligrammi per 100 gr di prodotto**.

### 5.5 Medici, clienti e diete
Medico e cliente sono concetti **simili o casi particolari** di persona → generalizzazione (**totale**, freccia piena nella slide):

```mermaid
flowchart TB
  CF(("● CF")) --- P[PERSONA]
  N((Nome)) --- P
  CO((Cognome)) --- P
  M[MEDICO] ==> P
  C[CLIENTE] ==> P
  M ---|"(0,n)"| PR{Prescrive}
  PR ---|"(1,n)"| C
  PR ---|"(1,1)"| D[DIETA]
  ID(("● ID")) --- D
```
*Prescrive* è una **ternaria**: ogni dieta è prescritta da un solo medico a un solo cliente. (Nella slide l'etichetta dell'attributo centrale di PERSONA è coperta; *Nome* si ricava dai requisiti.)

> [!note] Cosa manca *(integrazione)*
> Le slide si fermano qui: non modellano la **composizione della dieta** (giorno, pasto, alimento, quantità, consigliato/obbligatorio), necessaria per rispondere alla seconda e alla terza interrogazione.

---

## 6. Design pattern

- **Soluzioni progettuali a problemi comuni**.
- Largamente usati nell'**ingegneria del software**.

| Pattern | Varianti | Dettagli |
|---|---|---|
| **Reificazione** | di attributo di entità | [[Progettazione concettuale - Metodologia e strategie#7.1 Reificazione di attributo di entità]] |
| | di relazione binaria e di un suo attributo | [[Progettazione concettuale - Metodologia e strategie#7.3 Reificazione di associazione binaria e di un suo attributo]] |
| | di relazione ternaria | [[Progettazione concettuale - Metodologia e strategie#7.4 Reificazione di relazione ternaria]] |
| **Part-of** | | [[Progettazione concettuale - Metodologia e strategie#7.6 Part-of]] |
| **Instance-of** | | [[Progettazione concettuale - Metodologia e strategie#7.7 Instance-of]] |
| **Storicizzazione ed evoluzione** di concetto | | [[Progettazione concettuale - Metodologia e strategie#7.9 Storicizzazione di concetto]], [[Progettazione concettuale - Metodologia e strategie#7.10 Evoluzione di concetto]] |

### 6.1 Generalizzazione nei design pattern
Nei design pattern la generalizzazione è stata usata per:
- **caso particolare** (manager di impiegato, medico e cliente di persona, ecc.);
- **storicizzazione** (di entità: software; di relazione: impiego corrente e passato);
- **evoluzione** (di entità: progetto accettato).

### 6.2 Storicizzazione di entità

```mermaid
flowchart BT
  PI(("● P. IVA")) --- A[ANAGRAFICO AZIENDA]
  DI(("● Data inizio validità")) --- A
  N((Nome)) --- A
  I((Indirizzo)) --- A
  T((Telefono)) --- A
  C((Capitale)) --- A
  S[ANAGRAFICO STORICO] ==> A
  CR[ANAGRAFICO CORRENTE] ==> A
  DF((Data fine validità)) --- S
```
- L'identificatore è **composto**: P. IVA + Data inizio validità. La stessa azienda può quindi avere più versioni dei propri dati anagrafici.
- La generalizzazione è **totale**; solo lo storico ha la *Data fine validità*.

> [!warning] Vincolo aziendale
> `Anagrafico corrente` contiene **una sola tupla per ogni azienda** (`P. IVA` è **chiave** in `Anagrafico corrente`).

### 6.3 Evoluzione di concetto

```mermaid
flowchart BT
  D(("● Data")) --- F[FESTA]
  C(("● Codice")) --- F
  P((Preventivo)) --- F
  O((OspitiAttesi)) --- F
  FS[FESTA SVOLTA] -.->|"IS-A"| F
  CO((Costo)) --- FS
  NP((NumeroPartecipanti)) --- FS
```
- L'identificatore di FESTA è composto da **Data + Codice**.
- La specializzazione è **parziale** (freccia vuota): non tutte le feste si sono già svolte. Quando la festa si svolge, al *preventivo* e agli *ospiti attesi* si aggiungono il *costo* effettivo e il *numero di partecipanti*.

---

## 7. Trasformazione di associazioni da n-arie a binarie

Schema di partenza (vedi [[Modello Entity-Relationship#Trasformazione di associazioni: da n-arie a binarie|la trattazione generale]]):

```mermaid
flowchart LR
  P["PROGETTO<br/>(● Nome)"] ---|"(1,n)"| L{Lavora}
  L ---|"(1,n)"| S["SEDE<br/>(● Città)"]
  L ---|"(1,1)"| I["IMPIEGATO<br/>(● Matricola)"]
```

Poiché IMPIEGATO partecipa con **(1,1)**, la ternaria può essere scomposta. La scelta giusta dipende dai **vincoli reali**, e si verifica sulle istanze:

$$\text{Lavora} = \{(p_1, s_5, i_7),\ (p_1, s_3, i_2),\ (p_2, s_5, i_8)\}$$

Qui $p_1$ ha **due sedi** ($s_5$, $s_3$) e $s_5$ ospita **due progetti** ($p_1$, $p_2$).

### 7.1 Caso 1
**Il progetto ha una sola sede e l'impiegato lavora su un solo progetto.**

```mermaid
flowchart LR
  P[PROGETTO] ---|"(1,1)"| A{Afferisce}
  A ---|"(1,n)"| S[SEDE]
  P ---|"(1,n)"| L{Lavora}
  L ---|"(1,1)"| I[IMPIEGATO]
```
- Lavora = $(p_1, i_7),\ (p_1, i_2),\ (p_2, i_8)$ ✓
- Afferisce = $(p_1, s_5),\ (p_1, s_3),\ (p_2, s_5)$ ✗ — $p_1$ comparirebbe **due volte**, ma partecipa con (1,1): **istanza non rappresentabile**.

### 7.2 Caso 2
**La sede ha un solo progetto e l'impiegato lavora su una sola sede.**

```mermaid
flowchart LR
  P[PROGETTO] ---|"(1,n)"| A{Afferisce}
  A ---|"(1,1)"| S[SEDE]
  S ---|"(1,n)"| L{Lavora}
  L ---|"(1,1)"| I[IMPIEGATO]
```
- Lavora = $(s_5, i_7),\ (s_3, i_2),\ (s_5, i_8)$ ✓
- Afferisce = $(p_1, s_3),\ (p_1, s_5),\ (p_2, s_5)$ ✗ — $s_5$ comparirebbe **due volte**, ma partecipa con (1,1): **istanza non rappresentabile**.

### 7.3 Caso 3
**L'impiegato lavora in un solo progetto e in una sola sede.**

```mermaid
flowchart LR
  P[PROGETTO] ---|"(1,n)"| A{Afferisce}
  A ---|"(1,1)"| I[IMPIEGATO]
  I ---|"(1,1)"| L{Lavora}
  L ---|"(1,n)"| S[SEDE]
```
- Afferisce = $(p_1, i_7),\ (p_1, i_2),\ (p_2, i_8)$ ✓
- Lavora = $(s_5, i_7),\ (s_3, i_2),\ (s_5, i_8)$ ✓

> [!important] Conclusione *(integrazione)*
> Solo il **caso 3** rappresenta l'istanza data senza perdere informazione: ricomponendo le due binarie su IMPIEGATO, che è (1,1) in entrambe, si riottengono esattamente le tre terne. I casi 1 e 2 sono corretti **solo se** la realtà rispetta anche il vincolo aggiuntivo (una sola sede per progetto, o un solo progetto per sede).
