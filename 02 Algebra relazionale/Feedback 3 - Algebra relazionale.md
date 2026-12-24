---
tags: [basi-di-dati, algebra-relazionale, join, viste, quantificatori, feedback, ripasso]
fonte: feedback3_26271.pdf (Prof. V. de Nitto Personè)
---

# Feedback 3 — algebra relazionale (ripasso)

> [!info] Fonte
> Slides *"Feedback 3"* — Prof. Vittoria de Nitto Personè (classe a.a. 26/27, 22/12/26).
> Approfondisce: [[Algebra relazionale]] · [[SQL - Interrogazioni e aggiornamenti (DML)]] · altri feedback: [[Feedback 2 - Modello relazionale e vincoli]], [[Feedback 4 - Progettazione concettuale]] · [[00 Indice|Indice]]

## 1. Le domande poste alla classe
1. Considerando l'algebra relazionale, spiegare in modo chiaro e sintetico
   a. **cosa è**
   b. **quale obiettivo** ha
   c. **in quale «procedura» del DBMS** si colloca
2. Indicare **una** richiesta di chiarimento su Algebra Relazionale.

**Risposte**: 39 (feedback 1: 52; feedback 2: 49). Due schede non riportano il numero di partecipanti (la docente ha assunto 2+3).

| Domanda | NO | SI | Nota |
|---|---|---|---|
| a. cosa è | 9 | 30 | risposte spesso vaghe |
| b. obiettivo | **29** | 10 | |
| c. «procedura» del DBMS | 19 | 20 | |

## 2. Risposta corretta: l'algebra relazionale

> [!success] Algebra relazionale
> - **Cosa è**: è un **linguaggio di interrogazione dei dati**.
> - **Obiettivo**: **efficienza delle interrogazioni**.
> - **«Procedura» del DBMS**: **ottimizzazione della query**.

(Vedi [[Algebra relazionale#13. Equivalenza di espressioni]]: il DBMS cerca espressioni equivalenti ma meno costose.)

## 3. Richieste di chiarimento emerse

| Richiesta | N. | Dove |
|---|---|---|
| niente | 2 | |
| join a 3 con ridenominazione | 3 | [[#4. Join e ridenominazione (self-join)]] |
| doppia negazione e **join esplicito rispetto alla condizione where** | 2 | [[#5. Quantificatori]], [[SQL - Interrogazioni e aggiornamenti (DML)#5. Join esplicito]] |
| viste | 2 | [[#6. Viste]] |
| gestione dei valori nulli e logica a tre valori | | [[#8. Valori nulli e logica a tre valori]] |
| vari tipi di join; differenze tra i vari join | | [[Algebra relazionale#9. Join esterno]], [[Algebra relazionale#11. Prodotto cartesiano e theta-join]] |
| precedenza degli operatori | | |
| cardinalità del join | | [[#7. Cardinalità del join]] |
| da SQL a ottimizzazione (procedimento ed esempi) | | [[SQL - Interrogazioni e aggiornamenti (DML)#2. SQL e algebra relazionale]], [[Buffer Manager]] |

---

## 4. Join e ridenominazione (self-join)

Join e ridenominazione possono essere usati per svolgere operazioni complesse di ricerca **all'interno della stessa tabella** → **self-join**.

- **Senza ridenominazione**, il join naturale di una tabella su se stessa produrrebbe **la tabella stessa**.
- **Se prima del join si applica la ridenominazione**, si possono distinguere le colonne delle tabelle ed effettuare interrogazioni particolari.

### 4.1 Esempio: proprietari di almeno due appartamenti
- **Appartamenti**(<u>Interno, Scala, Condominio</u>, QuotaMillesimi, Proprietario)
- **Proprietari**(<u>CF</u>, Nome, Cognome, Indirizzo)
- vincolo: $\text{Appartamenti(Proprietario)} \subseteq \text{Proprietari(CF)}$

«Trovare nome e cognome dei proprietari di **almeno due appartamenti in scale diverse di uno stesso condominio**»

$$\pi_{\text{nome, cognome}}\big(\text{Proprietari} \bowtie_{CF=P} \text{Appartamenti} \bowtie_{CF=P1 \,\land\, C=C1 \,\land\, S \neq S1} \rho_{I1,S1,C1,QM1,P1 \leftarrow I,S,C,QM,P}(\text{Appartamenti})\big)$$

(iniziali degli attributi: I = Interno, S = Scala, C = Condominio, QM = QuotaMillesimi, P = Proprietario)

*(integrazione)* La copia ridenominata rappresenta il "secondo appartamento": stesso proprietario ($CF=P1$), stesso condominio ($C=C1$), scala diversa ($S \neq S1$).

### 4.2 Esempio: attori in almeno tre film dello stesso regista
- **Film**(<u>Titolo</u>, Regista, Anno, Genere)
- **HaRecitatoIn**(<u>Attore, Film</u>)
- vincolo: $\text{HaRecitatoIn(Film)} \subseteq \text{Film(Titolo)}$

«Trovare gli attori che hanno recitato in **almeno tre film dello stesso regista**»

> [!question] Le slide lasciano la soluzione aperta ("?")

**Una possibile soluzione** *(integrazione)*: serve una vista e due copie ridenominate (join a 3).

$$V := \pi_{\text{Attore, Film, Regista}}(\text{HaRecitatoIn} \bowtie_{\text{Film}=\text{Titolo}} \text{Film})$$
$$V_1 := \rho_{A1,F1,R1 \leftarrow \text{Attore, Film, Regista}}(V) \qquad V_2 := \rho_{A2,F2,R2 \leftarrow \text{Attore, Film, Regista}}(V)$$
$$\pi_{\text{Attore}}\big((V \bowtie_{\text{Attore}=A1 \,\land\, \text{Regista}=R1 \,\land\, \text{Film} \neq F1} V_1) \bowtie_{\text{Attore}=A2 \,\land\, \text{Regista}=R2 \,\land\, \text{Film} \neq F2 \,\land\, F1 \neq F2} V_2\big)$$

I tre film devono essere **a due a due diversi**: servono tutte e tre le disuguaglianze.

---

## 5. Quantificatori

> [!important]
> Tutte le interrogazioni **«uno a molti»** vanno **quantificate**.

**Studenti**(Matricola, Cognome, Nome, Data di nascita) — **Esami**(Studente, Voto, Corso): a uno studente corrispondono molti esami, a un esame un solo studente.

I quantificatori sono **esistenziali** o **universali**. «Gli studenti che hanno preso 30» **è ambiguo!**

| Interrogazione | Quantificatore |
|---|---|
| Gli studenti che hanno preso **solo** 30 | **universale** |
| Gli studenti che hanno preso **qualche** 30 | **esistenziale** |
| Gli studenti che **non hanno mai** preso 30 | **universale** |

### 5.1 Quantificatore universale: «solo 30»

> [!danger] Errore comune (e grave)
> $$\pi_{\text{Cognome}}\big(\text{Studenti} \bowtie_{\text{Studente}=\text{Matricola}} \sigma_{\text{voto}=30}(\text{Esami})\big)$$
> *(integrazione)* Questa espressione trova chi ha preso **qualche** 30 (esistenziale), non chi ha preso **solo** 30.

Soluzione corretta con la **differenza** (tutti *meno* chi ha almeno un voto diverso da 30):

$$\pi_{\text{Cognome}}(\text{Studenti}) - \pi_{\text{Cognome}}\big(\text{Studenti} \bowtie_{\text{Studente}=\text{Matricola}} \sigma_{\text{voto} <> 30}(\text{Esami})\big)$$

oppure

$$\pi_{\text{Cognome}}\big(\text{Studenti} \bowtie_{\text{Studente}=\text{Matricola}} \text{Esami}\big) - \pi_{\text{Cognome}}\big(\text{Studenti} \bowtie_{\text{Studente}=\text{Matricola}} \sigma_{\text{voto} <> 30}(\text{Esami})\big)$$

> [!note] Differenza tra le due versioni *(integrazione)*
> - La **prima** include anche gli studenti che **non hanno sostenuto esami**; la **seconda** parte da chi ha almeno un esame, quindi li esclude.
> - Proiettando sul solo Cognome, due studenti **omonimi** si confondono: è più sicuro fare la differenza sulla Matricola e recuperare il cognome dopo.

È lo stesso schema della doppia negazione in [[Algebra relazionale#12. Esempi di interrogazioni|Algebra relazionale, esempio e)]].

---

## 6. Viste

In algebra relazionale sono semplicemente **espressioni a cui viene dato un nome**:
$$V := E$$

- per **semplificare le espressioni**;
- come **meccanismo di protezione**;
- per l'**uso di programmi esistenti** nella ristrutturazione.

(Vedi [[Algebra relazionale#15. Architettura ANSI/SPARC e viste]].)

**Impiegati** (usata nei due esempi seguenti):

| Matricola | Nome | Stipendio |
|---|---|---|
| 7309 | Rossi | 45 |
| 5998 | Bianchi | 38 |
| 9553 | Neri | 35 |
| 5698 | Bruni | 42 |
| 4076 | Mori | 50 |
| 8123 | Lupi | 60 |

### 6.1 Impiegati che guadagnano più di Rossi

**Passo 1** — copia ridenominata:
$$S1 := \rho_{\text{Matr1, Nom1, Stip1} \leftarrow \text{Matricola, Nome, Stipendio}}(\text{Impiegati})$$
S1 ha le stesse sei ennuple di Impiegati, con attributi Matr1, Nom1, Stip1.

**Passo 2** — solo Rossi: $\sigma_{\text{Nom1}=\text{Rossi}}(S1)$

| Matr1 | Nom1 | Stip1 |
|---|---|---|
| 7309 | Rossi | 45 |

**Passo 3** — ogni impiegato viene affiancato a Rossi:

| Matricola | Nome | Stipendio | Matr1 | Nom1 | Stip1 |
|---|---|---|---|---|---|
| 7309 | Rossi | 45 | 7309 | Rossi | 45 |
| 5998 | Bianchi | 38 | 7309 | Rossi | 45 |
| 9553 | Neri | 35 | 7309 | Rossi | 45 |
| 5698 | Bruni | 42 | 7309 | Rossi | 45 |
| 4076 | Mori | 50 | 7309 | Rossi | 45 |
| 8123 | Lupi | 60 | 7309 | Rossi | 45 |

e la condizione del theta-join tiene solo chi ha Stipendio > Stip1:
$$S2 := \text{Impiegati} \bowtie_{\text{Stipendio} > \text{Stip1}} \big(\sigma_{\text{Nom1}=\text{Rossi}}(S1)\big)$$

| Matricola | Nome | Stipendio | Matr1 | Nom1 | Stip1 |
|---|---|---|---|---|---|
| 4076 | Mori | 50 | 7309 | Rossi | 45 |
| 8123 | Lupi | 60 | 7309 | Rossi | 45 |

**Passo 4** — $\pi_{\text{Nome}}(S2)$ → **Mori, Lupi**

### 6.2 Impiegati con lo stipendio massimo
Tutti gli impiegati **meno** quelli per cui esiste qualcuno che guadagna di più:

$$\pi_{\text{Matricola, Nome}}(\text{Impiegati}) - \pi_{\text{Matricola, Nome}}\Big(\sigma_{\text{Stipendio} < \text{Stip1}}\big(\text{Impiegati} \bowtie \rho_{\text{Matr1, Nom1, Stip1} \leftarrow \text{Matricola, Nome, Stipendio}}(\text{Impiegati})\big)\Big)$$

*(integrazione)* Dopo la ridenominazione non ci sono attributi in comune, quindi il join è un **prodotto cartesiano**. Il risultato è **(8123, Lupi)**.

---

## 7. Cardinalità del join

> [!abstract] Regole — $R_1(A,B)$, $R_2(B,C)$
> - **in generale**: $0 \le |R_1 \bowtie R_2| \le |R_1| \times |R_2|$
> - se **B è chiave in $R_2$**: $0 \le |R_1 \bowtie R_2| \le |R_1|$
> - se **B è chiave in $R_2$** ed esiste un **vincolo di integrità referenziale** fra B (in $R_1$) e $R_2$: $|R_1 \bowtie R_2| = |R_1|$

### 7.1 Esempio: Incidenti e Auto

$R_1$ = **Incidenti**(<u>Codice</u>, Data, ProvA, NumeroA, ProvB, NumeroB)

| Codice | Data | ProvA | NumeroA | ProvB | NumeroB |
|---|---|---|---|---|---|
| 34321 | 1/2/95 | TO | E39548 | MI | 39548K |
| 64521 | 5/4/96 | PR | 839548 | TO | E39548 |

$R_2$ = **Auto**(<u>Prov, Numero</u>, Cognome, Nome)

| Prov | Numero | Cognome | Nome |
|---|---|---|---|
| MI | 39548K | Rossi | Mario |
| TO | E39548 | Verdi | Giorgia |
| PR | 839548 | Neri | Luca |

**Caso 1 — Incidenti ⋈ Auto senza ridenominazione**: non ci sono attributi in comune, quindi si ottiene il prodotto cartesiano.

| Codice | Data | ProvA | NumeroA | ProvB | NumeroB | Prov | Numero | Cognome | Nome |
|---|---|---|---|---|---|---|---|---|---|
| 34321 | 1/2/95 | TO | E39548 | MI | 39548K | MI | 39548K | Rossi | Mario |
| 34321 | 1/2/95 | TO | E39548 | MI | 39548K | TO | E39548 | Verdi | Giorgia |
| 34321 | 1/2/95 | TO | E39548 | MI | 39548K | PR | 839548 | Neri | Luca |
| 64521 | 5/4/96 | PR | 839548 | TO | E39548 | MI | 39548K | Rossi | Mario |
| 64521 | 5/4/96 | PR | 839548 | TO | E39548 | TO | E39548 | Verdi | Giorgia |
| 64521 | 5/4/96 | PR | 839548 | TO | E39548 | PR | 839548 | Neri | Luca |

$$|R_1 \bowtie R_2| = |R_1| \times |R_2| = 2 \times 3 = 6$$

**Caso 2 — con ridenominazione** sulla chiave di Auto:
$$\rho_{\text{Prov, Numero} \leftarrow \text{ProvA, NumeroA}}(\text{Incidenti}) \bowtie \text{Auto}$$

| Codice | Data | Prov | Numero | ProvB | NumeroB | Cognome | Nome |
|---|---|---|---|---|---|---|---|
| 34321 | 1/2/95 | TO | E39548 | MI | 39548K | Verdi | Giorgia |
| 64521 | 5/4/96 | PR | 839548 | TO | E39548 | Neri | Luca |

(Prov, Numero) è chiave in $R_2$ ed esiste il vincolo di integrità referenziale: $|R_1 \bowtie R_2| = |R_1| = 2$.

---

## 8. Valori nulli e logica a tre valori

**Impiegati**

| Matricola | Cognome | Filiale | Età |
|---|---|---|---|
| 7309 | Rossi | Roma | 28 |
| 5998 | Neri | Milano | 45 |
| 9553 | Bruni | Milano | **NULL** |

$$\sigma_{\text{Età} > 40}(\text{Impiegati})$$

Le slide si fermano all'interrogazione. *(integrazione)* La condizione vale **falso** per Rossi, **vero** per Neri e **sconosciuto** (*unknown*) per Bruni; la selezione restituisce solo le ennuple per cui è **vera**, quindi il risultato è **solo Neri**. Nella logica a tre valori:

| A | B | A AND B | A OR B | NOT A |
|---|---|---|---|---|
| V | U | U | V | F |
| F | U | F | U | V |
| U | U | U | U | U |

Per includere anche i valori nulli si usa `IS NULL`: vedi [[Algebra relazionale#14. Selezione con valori nulli]].
