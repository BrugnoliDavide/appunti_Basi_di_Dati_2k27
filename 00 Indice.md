---
tags: [basi-di-dati, indice, moc]
---

# Basi di dati — Indice degli appunti (slides 2k27)

Appunti ricavati dalle slides della cartella `sliedes2k27` (a.a. 2026/27), organizzati per argomento seguendo il percorso della progettazione e dell'uso di una base di dati.

```mermaid
flowchart LR
  R[Requisiti] --> C["Progettazione concettuale<br/>(modello E-R)"]
  C --> L["Progettazione logica<br/>(modello relazionale)"]
  L --> F["Progettazione fisica<br/>(file, indici, buffer)"]
  L -.->|verifica| N["Normalizzazione<br/>(forme normali)"]
  L --> Q["Linguaggi<br/>(algebra relazionale, SQL)"]
```

## 1. Modello relazionale
- [[Modello relazionale]] — modelli logici, relazioni, tabelle, NULL, vincoli di integrità, superchiavi/chiavi/chiave primaria, chiavi esterne, azioni compensative
- [[Feedback 2 - Modello relazionale e vincoli]] — ripasso: cos'è il modello relazionale, vincoli intra/inter-relazionali, K / SK / FK / PK, `CHECK`

## 2. Algebra relazionale
- [[Algebra relazionale]] — DDL/DML, selezione, proiezione, ridenominazione, operatori insiemistici, join (naturale, esterno, theta), prodotto cartesiano, esempi, doppia negazione, equivalenza, NULL, viste
- [[Feedback 3 - Algebra relazionale]] — ripasso: cos'è e a cosa serve l'algebra relazionale, self-join con ridenominazione, quantificatori (esistenziale/universale), viste, stipendio massimo, cardinalità del join, valori nulli

## 3. SQL
- [[SQL - Definizione dei dati (DDL)]] — storia, `CREATE TABLE`, vincoli, politiche di reazione (`cascade`, `set null`…), modifiche agli schemi, indici
- [[SQL - Interrogazioni e aggiornamenti (DML)]] — `SELECT`, `LIKE`, NULL, `distinct`, join espliciti ed esterni, `union`/`except`/`intersect`, query nidificate, `EXISTS`, query correlate, aggregati, `GROUP BY`/`HAVING`, `INSERT`/`DELETE`/`UPDATE`
- [[SQL avanzato - Trigger, permessi, procedure e isolamento]] *(Prof. Pellegrini)* — eventi temporizzati, `case`/`coalesce`, `CREATE INDEX` (MySQL), cursori, trigger (BEFORE/AFTER, row/statement-level, old/new), SQL States, permessi (`grant`/`revoke`, least privilege, need-to-know), stored procedure con transazioni, livelli di isolamento e anomalie, snapshot isolation, write skew, `SELECT … FOR UPDATE`, prepared statement e `CallableStatement` in JDBC

## 4. Progettazione concettuale
- [[Modello Entity-Relationship]] — sistema informativo, ciclo di vita, metodologia, modelli dei dati, entità, attributi, cardinalità, identificatori, associazioni (binarie, ricorsive, n-arie), entità deboli
- [[Modello ER esteso]] — IS-A, generalizzazioni/specializzazioni, esercizio, schema aziendale, dizionario dei dati, vincoli non esprimibili
- [[Progettazione concettuale - Metodologia e strategie]] — acquisizione e analisi dei requisiti, glossario, schemi notevoli (reificazione, part-of, instance-of, storicizzazione), strategie (top-down, bottom-up, inside-out, mista), qualità dello schema, esempio completo "Società di formazione"
- [[Feedback 4 - Progettazione concettuale]] — ripasso: obiettivo della progettazione concettuale, generalizzazione, esempio "centro benessere" (diete), design pattern (storicizzazione, evoluzione), scomposizione di una ternaria verificata sulle istanze

## 5. Organizzazione fisica (Prof. Pellegrini)
- [[Organizzazione fisica dei dati]] — architettura DBMS, memoria, pagine e record, heap/ordinati/hash file, modello di costo, indici, B⁺-tree
- [[Buffer Manager]] — buffer pool, fix/unfix/use/force/flush, politiche di rimpiazzo (LRU, clock, MRU), steal/force; visione de Nitto Personè: percorso di un'interrogazione (gestore interrogazioni → metodi d'accesso → buffer → memoria secondaria), primitive fix/unfix/setDirty/force

## 6. Progetto
- [[Esercitazione finale - Report di progetto (esempio voli)]] — esempio completo di report: analisi dei requisiti, E-R, progettazione logica (volumi, operazioni, costi), progettazione fisica (tabelle, indici, trigger, stored procedure)
- [[Guida al progetto - passo passo]] — spiegazione di ogni sezione del report (cosa fare, come e perché) sull'esempio dei voli: conti dei volumi e dei costi, scelte di ristrutturazione, livelli di isolamento, implementazione (script SQL e client Java), checklist finale
- [[Esempio di codice del progetto - Airport (JDBC e stored procedure)]] *(Prof. Pellegrini)* — codice d'esempio completo: schema MariaDB, stored procedure transazionali con tre livelli di isolamento (`book_seat`, `change_gate`, `issue_manifest`), letture bloccanti e ordine dei lock, `SIGNAL`/`RESIGNAL`, grant `EXECUTE`, client JDBC (connection pool, DAO, DTO, retry sui deadlock, più result set), demo concorrente ed esercizi

## 7. Progettazione logica
- [[Progettazione logica - Ristrutturazione dello schema E-R]] — carico applicativo, tavola dei volumi e degli accessi, analisi delle ridondanze, eliminazione delle generalizzazioni (tre possibilità), partizionamento/accorpamento di entità e relationship, identificatori primari
- [[Progettazione logica - Traduzione nel modello relazionale]] — traduzione di entità forti, attributi multivalore, associazioni molti a molti, con card max 1 (obbligatorie e opzionali), uno a uno, ricorsive, ternarie, entità deboli (anche in cascata), ordine di traduzione di uno schema E-R

## 8. Normalizzazione
- [[Normalizzazione]] — forme normali, anomalie (inserimento, cancellazione, aggiornamento), dipendenze funzionali (banali e non), forma normale di Boyce e Codd, decomposizione senza perdita, conservazione delle dipendenze, normalizzazione e progettazione E-R

## 9. Transazioni e affidabilità
- [[Gestione delle transazioni - Affidabilità]] — transazioni in SQL, proprietà ACID, gestore dell'affidabilità, memoria stabile, log (dump, checkpoint), WAL e commit-precedenza, modalità immediata/differita/mista, guasti e modello fail-stop, ripresa a caldo (con esempio) e a freddo
- [[Gestione delle transazioni - Concorrenza]] — anomalie (perdita di aggiornamento, lettura sporca, letture inconsistenti, aggiornamento/inserimento fantasma), schedule e serializzabilità, VSR e CSR, grafo dei conflitti, lock e tabella dei conflitti, 2PL e 2PL stretto, lock di predicato, livelli di isolamento SQL:1999, timestamp (anche multiversione), 2PL vs TS, lock manager
- [[Esercizi - Controllo della concorrenza]] — esercizio svolto passo per passo con 2PL stretto (stalli, uccisioni, riavvii) e con timestamp, confronto del livello di concorrenza, esercizio su schedule VSR/CSR

---

> [!tip] Come usare questi appunti in Obsidian
> - Le formule sono in LaTeX (`$…$`), i diagrammi in **Mermaid**: entrambi sono resi nativamente da Obsidian (modalità lettura/anteprima).
> - Usa la vista **Grafo** per vedere i collegamenti tra gli argomenti e il pannello **Struttura** (outline) per navigare dentro ogni nota.
> - I tag (`#basi-di-dati`, `#sql`, …) sono nel frontmatter di ogni nota.
