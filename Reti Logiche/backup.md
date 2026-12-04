# BACKUP CONVERSIONE PDF -> MARKDOWN
Progresso conversione. File analizzati vengono appesi qui sotto man mano.

## STATO AVANZAMENTO
- [x] 00_INTRO_2025.pdf
- [x] 01_Algebra_Di_Boole.pdf
- [x] 02_Reti_Combinatorie.pdf
- [x] 03_Mappe_di_Karnaugh.pdf
- [x] 04_QMC_singola_uscita.pdf
- [x] 05_QMC_multipla_uscita.pdf
- [x] 06_Multilivello.pdf
- [x] 07_Aritmetica.pdf
- [x] 08_Bistabili.pdf
- [x] 08_Bistabili_new.pdf
- [x] 09_FSM_intro.pdf
- [x] 10_FSM_Ottimizzazione_CS.pdf
- [x] 11_FSM_Ottimizzazione_NCS.pdf
- [x] 12_Contatori.pdf
- [x] 13_LogicheProgrammabili_new2.pdf

---

# Reti Logiche — Introduzione
### Prof. Gianluca Palermo

**Corsi di Studio interessati:**

| Corso di Studi | Track | Da | A | Semestre | Teledidattica | Insegnamento |
|---|---|---|---|---|---|---|
| Ing. Ind-Inf (1 liv.)(ord. 270) - MI (358) Ingegneria Informatica | I3I | PAR | ZZZZ | 1 | N | 085877 - RETI LOGICHE |
| Ing. Ind-Inf (1 liv.)(ord. 270) - MI (358) Ingegneria Informatica | II3 | PAR | ZZZZ | 1 | N | 085877 - RETI LOGICHE |
| Ing. Ind-Inf (Mag.)(ord. 270) - MI (474) Telecommunication Engineering - Ingegneria delle Telecomunicazioni | Tutti | PAR | ZZZZ | 1 | N | 085877 - RETI LOGICHE |
| Ing. Ind-Inf (1 liv.)(ord. 96/23) - MI (531) Ingegneria Informatica | I3I | PAR | ZZZZ | 1 | N | 085877 - RETI LOGICHE |
| Ing. Ind-Inf (1 liv.)(ord. 96/23) - MI (531) Ingegneria Informatica | II3 | PAR | ZZZZ | 1 | N | 085877 - RETI LOGICHE |
| Ing. Ind-Inf (Mag.)(ord. 96/23) - MI (560) Telecommunication Engineering | Tutti | PAR | ZZZZ | 1 | N | 085877 - RETI LOGICHE |

---

## Informazioni Generali

- **Prof. Gianluca Palermo**
- **Email:** gianluca.palermo@polimi.it — subject: `RL - <oggetto>`
- **Phone:** (+39 02 2399) 3552
- **Research:**
  - Embedded and HPC Systems
  - Accelerating SW for Molecular Docking in Drug Discovery applications targeting novel HPC architectures

*(Immagini: foto del prof. Palermo davanti a un supercomputer; ritagli stampa su Coronavirus/Exscalate4CoV, supercalcolo per screening farmaci)*

---

## Ricevimento

- **Ufficio**
  - DEIB - Dipartimento di Elettronica, Informazione e Bioingegneria
  - Edificio 20 – 1° Piano – Stanza 124
  - Orario: Mercoledì 9:00 – 10:00
- **Microsoft Teams:** Interazione Asincrona o Ricevimenti Remoti

*(Immagine: mappa del campus con edificio evidenziato; schema corridoio ufficio)*

---

## Altre informazioni

**Didattica:**
- Teoria - 30 ore + Esercitazioni - 20 ore (circa)
  - Ing. Antonio Miele - antonio.miele@polimi.it
  - Ing. Roberto Rocco – roberto.rocco@polimi.it

**Orari e Aule:**

| Data | Dove | Note |
|---|---|---|
| Lunedì | — | — |
| Martedì | 20.S.1 | RETI LOGICHE (dal 16/09/2025 al 23/12/2025), ore ~10:00–13:00 |
| Mercoledì | T.2.1 | RETI LOGICHE (dal 17/09/2025 al 17/12/2025), ore ~13:00–15:00 |

**Testi Consigliati:**
- C. Bolchini, C. Brandolese, F. Salice, D. Sciuto, *"Reti logiche"* – Apogeo
  - (ITA) F. Fummi, M.G. Sami, C. Silvano, *"Progettazione digitale"* - McGraw Hill
  - (EN) R. Katz, G. Borriello, *"Contemporary Logic Design"* – Pearson Education
  - (EN) C.H. Roth Jr., L.L. Kinney, *"Fundamentals of Logic Design"* 7th edition

**Slide delle lezioni e Materiale Vario:** WEBEEP
(085877 - RETI LOGICHE (PALERMO GIANLUCA) [2024-25])

---

## WEBEEP

Punto di sincronizzazione del corso.

- **Introduzione → Schedule del corso:** Date, Topic, Materiale, Video
- **Bacheca:** Annunci, Forum
- **Materiali:** Slides, Esami Passati, Altro Materiale, Esercizi
- **Registrazioni:** Non usato (le registrazioni sono linkate nella Schedule)

---

## Obiettivi del Corso

Metodologie e tecniche di progetto (di base) per la realizzazione di circuiti di elaborazione digitale.

> **SINTESI E PROGETTAZIONE DI RETI LOGICHE**

---

## Cos'è una rete logica

È un circuito composto da un insieme di porte logiche interconnesse tra di loro per realizzare una data funzionalità.

**Porte logiche:** `and`, `or`, `not`, …, `nand`, `nor`, …

**Esempio di rete logica:**

```
a ──┬───[AND]───┐
    │      ▲    │
    │  (a negato in ingresso alla porta AND inferiore, tramite bolla su a)
    ├────────────┼──[OR]── out
b ──┼───[AND]───┘
c ──┘
```
Schema descritto: ingressi `a`, `b`, `c`; una porta AND riceve `a` (negato) e `b`; un'altra porta AND riceve `b` e `c`; le due uscite AND vanno in OR producendo `out`.

---

## Sintesi logica

Trasformazione della specifica comportamentale di un sistema nel corrispondente circuito logico.

```
specifica → [ traduzione ] → rete logica → [ ottimizzazione ] → rete logica
              \_______________ sintesi logica _______________/
```

- **Specifica comportamentale del sistema:** attività eseguita manualmente dal progettista
- **Sintesi come ottimizzazione della rete logica:** metriche di ottimizzazione (dimensioni, prestazioni)
- **Automazione del processo di sintesi**

---

## Flusso di progettazione dei sistemi digitali

Esempio guida: "Il modulo deve eseguire la selezione di una tra due linee dati in ingresso in base ad un segnale di controllo" (MUX 2:1).

1. **Livello comportamentale**
   - Descrizione funzionale del sistema e definizione dei vincoli non funzionali
   - *(Rappresentazione: blocco MUX con ingressi a→0, b→1, selettore c, uscita out)*
2. **Livello register-transfer (RTL)**
   - Progettazione architetturale/strutturale
3. **Livello logico**
   - Sintesi logica
   - *(Rappresentazione: rete di porte AND/OR equivalente al MUX, con ingressi a, b, c)*
4. **Livello geometrico**
   - Sintesi fisica (place & route, …)
   - Progettazione delle maschere
   - *(Rappresentazione: transistor/celle standard)*
5. **Produzione**
   - *(Rappresentazione: chip fisico)*

---

## Argomenti del corso

- Metodi di progettazione e ottimizzazione di reti combinatorie (50%)
- Architetture aritmetiche (10%)
- Metodi di progettazione e ottimizzazione di reti sequenziali (25%)
- Cenni di dispositivi logici programmabili (5%)
- Linguaggio di descrizione HW (10%)

---

## Astrazioni nella progettazione digitale

Stack di astrazione (dal basso verso l'alto): Physics → Devices → Analog Circuits → Digital Circuits → Logic → Micro-architecture → Architecture → Operating Systems → Application Software.

- Il corso **Reti Logiche** copre: *Digital Circuits*, **Logic** (evidenziato come focus principale), *Micro-architecture*.
- Il corso **ACSO** (Architettura dei Calcolatori e Sistemi Operativi) copre: Micro-architecture → Architecture → Operating Systems → Application Software.

A fianco, riepilogo del flusso di progettazione (vedi sezione precedente) con relativa corrispondenza ai livelli di astrazione:
- Livello comportamentale → descrizione funzionale/vincoli
- Livello register-transfer → progettazione architetturale/strutturale
- Livello logico → sintesi logica
- Livello geometrico → sintesi fisica, progetto maschere
- Produzione

---

## Esame

- **Prerequisito:** Nessuno, ma la conoscenza dei contenuti del corso "Architettura dei Calcolatori e Sistemi Operativi" (ACSO) è consigliata
- **Valutazione:** prova scritta con orale SOLO su richiesta del docente in caso di dubbi
- **La prova scritta** prevede la risoluzione di problemi numerici, esercizi di tipo progettuale e domande di carattere teorico su argomenti trattati nel corso
- **Prove in itinere:** assenti

---

## E la Prova Finale (Progetto di RL)?!

- Progetto in **VHDL**
- Max 2 persone dello stesso scaglione
- Voto e Consegna sono **NON** legati al corso di Reti Logiche
  - È un corso a parte, legato a RL per contenuti e docenti
  - Il Progetto di Reti Logiche è 1 CFU di prova finale
    - Diverse possibilità di consegna durante l'anno
- Dettagli più avanti nel semestre
  - Normalmente a Dicembre


---

# Reti Logiche — Sintesi di reti combinatorie a più livelli
## Introduzione

### Da sintesi a due livelli a sintesi multilivello

- Il **riuso di sottoparti di un circuito** permette notevoli riduzioni del costo di sistemi multi-uscita
  - La sintesi a due livelli sfrutta in modo limitato il riuso solo sui termini prodotto
- I sistemi digitali sono in genere **descritti a livello register-transfer** come uno schematico che interconnette varie unità funzionali
  - Tale schematico si adatta poco ad un modello di circuito a due livelli
- Si abbandona quindi il modello di riferimento a due livelli per considerare un modello più generale, detto **circuito multilivello**

**Esempio di circuito multilivello:**
```
a ─┐
   ├─[AND]─┐
b ─┘       ├─[OR]──┬── out1
c ─┐       │        │
   ├─[AND]─┘        ├─[AND]── out2
d ─┘                │
       ┌─[OR]────────┘
e ─────┤        (esce anche verso AND finale insieme a out1)
       └─[AND]──┘
f ──────────────┘
```
(Rete con ingressi a,b,c,d,e,f: AND(a,b) OR AND(c,d) → out1; out1 AND [OR(d,e) AND f] → out2)

---

### Implicazioni del modello multilivello

- Il rilassamento del vincolo dei due livelli porta ad un aumento considerevole del numero di possibili circuiti che realizzano una data funzione
  - La sintesi non può più esser affrontata mediante metodi esatti
  - Si adottano perciò **metodi euristici**
- Il processo di ottimizzazione multilivello può avere impatti contrastanti su area e latenza del circuito
  - Nella sintesi a due livelli l'ottimizzazione della complessità porta ad una minimizzazione dell'area e implicitamente anche della latenza
  - Nella sintesi a più livelli le due metriche non procedono nella stessa direzione. Possiamo quindi:
    - Minimizzare l'area (con vincolo sulla latenza)
    - Minimizzare la latenza (con vincolo sull'area)

---

### Modello

La sintesi multilivello adotta una rappresentazione del circuito combinatorio basata su un **grafo diretto aciclico**.

```
i1 ─┬───► a = i1 + i2 ───┐
i2 ─┼──┬──────────────────┼──► b = a·i3 + i2 ──► d = b·c ──► o1
i3 ─┼──┴───► c = i1 + i3 ─┴─────────────────────────────────► o2
```

- **Nodi di ingresso**: rappresentano gli ingressi principali del circuito (i1, i2, i3)
- **Nodi interni**: sono sottoparti della rete combinatoria a cui è associata una funzione logica a singola uscita (a, b, c, d)
- **Nodi di uscita**: rappresentano le uscite principali del circuito (o1, o2)
- Gli archi rappresentano le connessioni dal nodo che definisce una variabile al nodo che la usa

**Modello comportamentale/strutturale:**
- **Strutturale**: rappresenta le connessioni tra sottoparti
- **Comportamentale**: ad ogni nodo è associata una funzione logica espressa mediante un'espressione a due livelli con una sola uscita

**Elenco di equazioni equivalente al grafo:**
```
a  = i1 + i2
c  = i1 + i3
b  = a·i3 + i2
d  = b·c
o1 = d
o2 = c
```

---

### Sintesi multilivello

- La sintesi di circuiti multilivello si basa sull'applicazione iterativa di una sequenza di **trasformazioni** per manipolare la rete
- Ciascun tipo di trasformazione è descritto mediante un algoritmo
  - Si basa sulle regole dell'algebra booleana per modificare la rete
  - **Preserva l'equivalenza logica del circuito ai morsetti**
- La sequenza di trasformazioni da applicare non è prefissata
  - Differenti sequenze portano a risultati differenti
- La sintesi si ferma quando le trasformazioni non portano più ad alcun beneficio

---

### Figure di merito

La rete è valutata mediante due figure di merito:
- **Area**: numero di letterali
- **Latenza**: lunghezza del percorso critico dagli ingressi alle uscite assumendo che ciascun nodo abbia un ritardo unitario

**Esempio** (stesso grafo di sopra: i1,i2,i3 → a,c → b → d → o1,o2):
```
Area = 2 + 3 + 2 + 2 = 9
Latenza = 3 (il percorso critico va da i1 a o1)
```

---

### Trasformazioni

Esistono due classi di trasformazioni:
- **Trasformazioni locali**: modificano l'espressione all'interno di un nodo lasciando invariata la topologia complessiva della rete
- **Trasformazioni globali**: modificano sia l'espressione di uno o più nodi ed anche la topologia complessiva della rete

---

## Trasformazioni (dettaglio)

### Elenco delle operazioni

- **Valutazione del costo**
  - `cost`
- **Trasformazioni locali**
  - `simplify`
  - `factor`
- **Trasformazioni globali**
  - `eliminate`
  - `sweep`
  - `substitute`
  - `extract`
  - `decompose`

---

### Cost

`cost()` calcola il costo della rete in termini di **numero di letterali**. Non è una trasformazione.

**Esempio:**
```
d = a + b + c        cost() = 3
x = de + ef                = 4
y = df + e                 = 3
                     -------------
                     TOTALE = 10
```

---

### Simplify — *Trasformazione locale*

`simplify(f)` semplifica mediante uno dei metodi di sintesi ottima studiati l'espressione del nodo `f` portandolo alla **forma minima a due livelli**.

**Esempio:** `simplify(f)`

```
f = abcd + ab'cd + abcd'      Costo = 12
```

`f(a,b,c,d) = on-set(11, 14, 15)`

Mappa di Karnaugh (righe ab, colonne cd):
| ab\cd | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 0 | 0 | 0 | 0 |
| 01 | 0 | 0 | 0 | 0 |
| 11 | 0 | 0 | **1** | **1** |
| 10 | 0 | 0 | **1** | 0 |

Implicanti primi essenziali: A = abc, B = acd

**Soluzione:** `f = abc + abd`  → **Costo = 6**

---

### Factor — *Trasformazione locale*

`factor(f)` **fattorizza l'espressione** del nodo espressa nella forma a due livelli ottenendo un'espressione su più livelli.

La fattorizzazione è ottenuta mediante un'euristica che individua quali letterali raccogliere ed in che ordine.

**Algoritmo:**
1. Si individua il letterale che compare più volte nell'espressione
2. Si raccoglie a fattor comune tale letterale ottenendo due espressioni in OR:
   - Una come somma dei termini prodotto su cui è stato effettuato il raccoglimento, moltiplicato per il letterale raccolto
   - Una come somma dei termini prodotto rimanenti
3. Si ripete ricorsivamente l'analisi sulle due sottoespressioni finché è possibile
   - Nel caso ci siano più letterali ad uguale frequenza massima si sceglie di dar priorità in base ad un ordine lessicografico decrescente o crescente

**Esempio:** `factor(f)`  `f = acd + a'bc' + a'bd' + b'cd`  → Costo = 12

Tabella di occorrenza dei letterali:
| | a | a' | b | b' | c | c' | d | d' |
|---|---|---|---|---|---|---|---|---|
| acd | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| a'bc' | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 |
| a'bd' | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| b'cd | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| **Tot** | 1 | 2 | 2 | 1 | **2** | 1 | **2** | 1 |

Letterali più frequenti: `c` e `d` → si raccolgono `dc`:
- Termini con `d,c`: acd, b'cd → fattore comune `dc(a + b')`
- Termini restanti: a'bc', a'bd' → fattore comune `ba'(c' + d')` (dopo ulteriore raccoglimento di a', b)

Passaggi intermedi:
- Sottoinsieme {acd, b'cd} → tabella su (a, b'): raccolta → `b' + a`
- Sottoinsieme {a'bc', a'bd'} → tabella su (a', b) → raccolta ulteriore su (c', d') → `d' + c'`

**Risultato finale:** `f = dc(b' + a) + ba'(d' + c')` → **Costo = 8**

---

### Eliminate — *Trasformazione globale*

`eliminate(f)` **elimina** il nodo `n` sostituendo in ciascuna espressione a valle in cui compare il letterale `n` con la corrispondente espressione del nodo.

Se il nodo da eliminare ha un'espressione con **l** letterali e compare **n** volte come letterale in altri nodi, la variazione complessiva del costo è pari a:

```
Δcosto = n·l – n – l
```

Alle volte viene espressa una soglia `s` sulla variazione del costo affinché la trasformazione sia accettata: `eliminate(f, s)`.

**Esempio:** `eliminate(f, 2)`

```
f = a + b + c
x = fe + ed         Costo = 10
y = fd + e
```

Δcosto = 2·3 – 2 – 3 = **1**  →  1 < 2 → **ACCETTATA!**

```
x = (a + b + c)e + ed     Costo = 11
y = (a + b + c)d + e
```

**Tabella Δcosto in funzione di n (righe = l, colonne = n):**

| l\n | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| 1 | -1 | -1 | -1 | -1 | -1 | -1 | -1 |
| 2 | -1 | 0 | 1 | 2 | 3 | 4 | 5 |
| 3 | -1 | 1 | 3 | 5 | 7 | 9 | 11 |
| 4 | -1 | 2 | 5 | 8 | 11 | 14 | 17 |
| 5 | -1 | 3 | 7 | 11 | 15 | 19 | 23 |
| 6 | -1 | 4 | 9 | 14 | 19 | 24 | 29 |
| 7 | -1 | 5 | 11 | 17 | 23 | 29 | 35 |
| 8 | -1 | 6 | 13 | 20 | 27 | 34 | 41 |
| 9 | -1 | 7 | 15 | 23 | 31 | 39 | 47 |

---

### Sweep — *Trasformazione globale*

`sweep()` è un caso particolare di `eliminate` in cui vengono eliminati **tutti** i nodi con **un solo letterale** o contenenti una costante.

La variazione di costo è sempre **-1** per ogni nodo eliminato (contenente un letterale).

**Esempio:** `sweep()`

```
k = a'
j = k + b       Costo = 5
h = bk'
```
→
```
j = a' + b
h = ba''        Costo = 4
```

---

### Substitute — *Trasformazione globale*

`substitute(f, g)` semplifica l'espressione del nodo `f` **riscrivendola in funzione** di `g` (se possibile).

Specificando un singolo nodo `g` come parametro, la trasformazione può esser invocata su tutti i nodi a valle della rete cercando di effettuare la riscrittura dell'espressione in funzione di `g`.

**Caso 1 — nodo `f` già fattorizzato**, e l'espressione di `g` vi compare come fattore: la sostituzione avviene semplicemente sostituendo la sottoespressione con il letterale `g`.

**Esempio:** `substitute(f, g)`
```
f = cd(a + b') + a'b(c' + d')       Costo = 10
g = a + b'
```
→
```
f = cdg + a'b(c' + d')
g = a + b'                           Costo = 9
```

**Caso 2 — nodo `f` a due livelli:** si procede eseguendo la **divisione algebrica** di `f` rispetto a `g`:

```
f = fq·g + fr
```

**Modello algebrico:** le espressioni booleane sono considerate come polinomi di primo grado nelle variabili naturali o complementate e con coefficienti unitari.

**Esempio:** `substitute(f, g)`
```
f = ac + b'c + bc + b       Costo = 9
g = a + b'
```

Divisione:
```
ac + b'c + bc + b  |  a + b'
ac    b'c          |  c        ← quoziente
-------------------
bc + b              ← resto
```

→
```
f = cg + bc + b
g = a + b'                   Costo = 7
```

---

### Extract — *Trasformazione globale*

`extract(f, g)` estrae dai due nodi `f` e `g` una **sottoespressione comune** (fattore o divisore comune) generando un **nuovo nodo**.

Se il fattore o divisore estratto è un'espressione uguale a quella di un altro nodo già presente a monte nella rete, se specificato, si riutilizza tale nodo.

**Esempio:** `k = extract(f, g)`
```
f = cd(a + b') + a'b
g = a + b' + c                Costo = 9
```
→
```
k = a + b'
f = cdk + a'b
g = k + c                     Costo = 9
```

---

### Decompose — *Trasformazione globale*

`decompose(f, a, b, …)` è una trasformazione che estrae dal nodo `f` **2^k** nuovi nodi mediante l'applicazione del **teorema di espansione di Shannon** su k variabili (a, b, …).

Se una delle espressioni estratte è uguale a quella di un altro nodo già presente a monte nella rete, se specificato, si riutilizza tale nodo.

**Esempio:** `[fa, fa'] = decompose(f, a)`
```
f = a'b + c + ad         Costo = 5
```
→
```
f = a·fa + a'·fa'
fa  = 0·b + c + a·1 = c + d
fa' = 1·b + c + a·0 = b + c      Costo = 8
```


---

# Reti Logiche — Elementi di Memoria
## I Bistabili

### Circuiti sequenziali

- Nei circuiti sequenziali il valore delle uscite in un determinato istante dipende sia dal **valore degli ingressi** in quello stesso istante sia da quelli precedenti.
  - Una stessa configurazione di ingresso applicata in due istanti di tempo successivi può produrre due valori d'uscita differenti.
- Un circuito sequenziale **ha memoria degli eventi passati** e, quindi, richiede degli elementi in grado di conservare informazioni.
  - In un generico istante *t* l'informazione relativa al "contenuto" di questa memoria è rappresentata nel concetto di **stato**.

---

### Circuiti sequenziali e bistabili

- Gli elementi in grado di conservare informazioni sono detti **bistabili**.
  - Il termine bistabile deriva dal fatto che tale elemento è stabile in due stati (0 e 1) e che le transizioni di stato sono forzate da un segnale di ingresso
    - Nota: i bistabili sono caratterizzati dalla **volatilità**, cioè rispettano quanto indicato solo se continuamente alimentati.
- La differenza principale tra i vari tipi di elementi di memoria è costituita da:
  - **Modo** in cui gli ingressi ne determinano lo stato
  - **Numero di ingressi** dell'elemento di memoria
  - **Momento** in cui gli ingressi possono cambiare lo stato
    - **Bistabili asincroni**: privi di un segnale di sincronizzazione, modificano il loro stato rispondendo direttamente ad eventi sui segnali di ingresso
    - **Sincroni**: sensibili ad un segnale di controllo, la transizione da uno stato all'altro avviene solo in corrispondenza di un impulso del segnale di controllo

---

### Il bistabile "Zero"

- Blocco logico fondamentale per gli altri elementi di memoria
- Due uscite Q e Q' e **nessun ingresso**
- Struttura: due invertitori (I1, I2) incrociati (uscita di I2 → ingresso I1 → Q; uscita I1 → ingresso I2 → Q'), equivalente a due porte a "farfalla"
- Ha 2 condizioni stabili (**Bi-Stabile**): Q=0/Q'=1 e Q=1/Q'=0
  - Caso 1: Q'=1, Q=0
  - Caso 2: Q'=0, Q=1
- Ha la capacità di memorizzare un bit (detta variabile di stato, Q) **ma non ha alcun ingresso** per controllare il valore dello stato

---

### Dal bistabile "Zero" al bistabile SR

Come possiamo rendere il bistabile controllabile? Si sostituiscono gli invertitori con porte NOR (N1, N2) a due ingressi, aggiungendo un secondo ingresso a ciascuna (inizialmente forzato a 0 per verificarne l'equivalenza col bistabile zero).

Tabella di verità porta NOR:

| In1 | In2 | Out |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

---

### Bistabili asincroni: SR

Il bistabile asincrono più semplice è il **bistabile SR** (*Set-Reset*). Viene utilizzato come blocco base per realizzare bistabili più complessi.

Struttura: due porte NOR incrociate (N1 riceve S e l'uscita di N2 → produce Q'; N2 riceve R e l'uscita di N1 → produce Q).

**Costruzione della tabella delle transizioni, passo per passo:**

| S | R | Q* | Q'* |
|---|---|---|---|
| 0 | 0 | Q | Q' | *(hold — mantiene lo stato precedente)*
| 0 | 1 | 0 | 1 | *(reset)*
| 1 | 0 | 1 | 0 | *(set)*
| 1 | 1 | 0 | 0 → **non ammesso (–)** | *(condizione non permessa: Q e Q' non sarebbero complementari)*

---

### Descrizione del comportamento dei bistabili

- **Tabella delle transizioni**:
  - ingressi: ingressi primari i(t), stato presente Q(t)
  - uscita: stato prossimo Q(t+1)

| S | R | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | - |

- **Equazione di funzionamento** (o espressione logica), ricavata dalla tabella delle transizioni:

```
Q* = S + R'Q
```

- **Tabella delle eccitazioni**:
  - Ingressi: stato presente Qt, stato prossimo Qt+1
  - Uscita: configurazione degli ingressi primari che realizza la transizione

| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

---

## Elementi di Memoria — Flip-Flop

### Dai Latch ai Flip-Flop

I latch, spesso, non consentono di garantire un comportamento affidabile nella realizzazione di una data funzionalità.

**Esempio 1: analisi del comportamento del latch JK**

Diagramma temporale (C, J, K, Q, Q'): con J=1 e K=0 il bistabile fa Set (Q sale); poi con J=0,K=1 sotto altro impulso C fa Reset. Nell'ultima porzione evidenziata in giallo, con **J=K=1** e C alto, le uscite Q e Q' mostrano un treno di impulsi oscillatorio (rappresentato come "◻◻◻◻") con esito finale incerto (punto interrogativo).

- Per **J=K=1** il bistabile ha un comportamento instabile
  - Le uscite Q e Q' hanno un comportamento oscillatorio ed il valore risultante quando J, K o C cambiano non è noto a priori (**corsa critica**)

---

### Flip-Flop

- I **Flip-Flop** consistono in una modifica dei bistabili sincroni in modo che lo stato possa modificare le uscite solo in corrispondenza di un **evento (fronte)** del segnale di controllo
- I **flip-flop** vengono realizzati nella maniera più semplice utilizzando **due latch in cascata** che hanno il segnale di clock in contro-fase
  - Il primo latch sincrono è chiamato latch principale (**master**)
  - Il secondo latch sincrono è chiamato latch ausiliario (**slave**)

Schema: Latch SR (Master) riceve S, C (invertito), R → produce Q', Q intermedi, che alimentano incrociati (Q'→S, Q→R) il Latch SR (Slave) che riceve anche C diretto → produce Q' e Q finali.

Simbolo standard equivalente: blocco **FF-SR** con ingressi S, C, R e uscite Q', Q.

---

### Tabelle delle Transizioni e delle Eccitazioni dei FF più comuni

> ⚠️ Nella Tabella delle Transizioni e nella Tabella delle Eccitazioni, il segnale di clock non è più presente perché è implicito che l'evoluzione avviene sul fronte.

**Flip-Flop SR**

Tabella delle Transizioni:
| S | R | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | - |

Tabella delle Eccitazioni:
| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

**Flip-Flop JK**

Tabella delle Transizioni:
| J | K | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | Q' |

Tabella delle Eccitazioni:
| Q | Q* | J | K |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | - |
| 1 | 0 | - | 1 |
| 1 | 1 | - | 0 |

**Flip-Flop D**

Tabella delle Transizioni:
| D | Q* |
|---|---|
| 0 | 0 |
| 1 | 1 |

Tabella delle Eccitazioni:
| Q | Q* | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Flip-Flop T**

> Il Flip-Flop di tipo T è un ulteriore tipo di Flip-Flop dove l'uscita viene invertita nel caso in cui l'ingresso T=1.

Tabella delle Transizioni:
| T | Q* |
|---|---|
| 0 | Q |
| 1 | Q' |

Tabella delle Eccitazioni:
| Q | Q* | T |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Nota:** in una delle diapositive di riepilogo finale la Tabella delle Eccitazioni del Flip-Flop D è riportata con don't care per le transizioni di mantenimento:
| Q | Q* | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | - |
| 1 | 1 | - |

---

### Latch & Flip-Flop: Pre-set e Clear

- Spesso, nei Flip Flop e nei Latch sono presenti degli **ingressi diretti** che sono utilizzati per scavalcare gli ingressi dati e forzare particolari valori sulle uscite
  - Gli ingressi diretti sono **asincroni**
  - Sono utili per:
    - Stabilire lo stato iniziale del Flip-Flop o del Latch
    - Mantenere il Flip-Flop o il Latch in uno stato particolare indipendentemente dai dati presenti ai terminali di ingresso

**Esempio di simbolo standard** con ingressi diretti di Pre-Set e Clear (attivi bassi) — FF D su fronte di discesa:
- Ingressi: D, C (clock, fronte di discesa), Pre-Set (attivo basso), Clear (attivo basso)
- Uscite: Q, Q'
-e 

---

# Reti Logiche — Elementi di Memoria (versione estesa)
## I Bistabili

> Nota: questo file (`08_Bistabili_new.pdf`) è una versione estesa di `08_Bistabili.pdf`: contiene tutte le stesse slide iniziali sui bistabili SR asincroni, ma aggiunge una sezione dedicata al **Sincronismo/Segnale di Clock** e ai **Latch** (SR, D, JK) prima della sezione Flip-Flop.

### Circuiti sequenziali

- Nei circuiti sequenziali il valore delle uscite in un determinato istante dipende sia dal **valore degli ingressi** in quello stesso istante sia da quelli precedenti.
  - Una stessa configurazione di ingresso applicata in due istanti di tempo successivi può produrre due valori d'uscita differenti.
- Un circuito sequenziale **ha memoria degli eventi passati** e, quindi, richiede degli elementi in grado di conservare informazioni.
  - In un generico istante *t* l'informazione relativa al "contenuto" di questa memoria è rappresentata nel concetto di **stato**.

---

### Circuiti sequenziali e bistabili

- Gli elementi in grado di conservare informazioni sono detti **bistabili**.
  - Il termine bistabile deriva dal fatto che tale elemento è stabile in due stati (0 e 1) e che le transizioni di stato sono forzate da un segnale di ingresso
    - Nota: i bistabili sono caratterizzati dalla **volatilità**, cioè rispettano quanto indicato solo se continuamente alimentati.
- La differenza principale tra i vari tipi di elementi di memoria è costituita da:
  - **Modo** in cui gli ingressi ne determinano lo stato
  - **Numero di ingressi** dell'elemento di memoria
  - **Momento** in cui gli ingressi possono cambiare lo stato
    - **Bistabili asincroni**: privi di un segnale di sincronizzazione, modificano il loro stato rispondendo direttamente ad eventi sui segnali di ingresso
    - **Sincroni**: sensibili ad un segnale di controllo, la transizione da uno stato all'altro avviene solo in corrispondenza di un impulso del segnale di controllo

---

### Il bistabile "Zero"

- Blocco logico fondamentale per gli altri elementi di memoria
- Due uscite Q e Q' e **nessun ingresso**
- Struttura: due invertitori (I1, I2) incrociati, equivalenti a una coppia "a farfalla"
- Ha 2 condizioni stabili (**Bi-Stabile**): Q=0/Q'=1 e Q=1/Q'=0
- Ha la capacità di memorizzare un bit (detta variabile di stato, Q) **ma non ha alcun ingresso** per controllare il valore dello stato

---

### Dal bistabile "Zero" al bistabile SR

Come rendere il bistabile controllabile? Sostituendo gli invertitori con porte NOR a due ingressi (N1, N2), inizialmente con secondo ingresso forzato a 0 (equivalenza col bistabile zero).

Tabella di verità porta NOR:

| In1 | In2 | Out |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

---

### Bistabili asincroni: SR

Il bistabile asincrono più semplice è il **bistabile SR** (*Set-Reset*), blocco base per bistabili più complessi.

Struttura: due porte NOR incrociate (N1: S + Q → Q'; N2: R + Q' → Q).

**Costruzione della tabella delle transizioni:**

| S | R | Q* | Q'* |
|---|---|---|---|
| 0 | 0 | Q | Q' | *(hold)*
| 0 | 1 | 0 | 1 | *(reset)*
| 1 | 0 | 1 | 0 | *(set)*
| 1 | 1 | 0 | 0 → **non ammesso (–)** |

---

### Descrizione del comportamento dei bistabili

**Tabella delle transizioni** (ingressi: i(t), Q(t); uscita: Q(t+1)):

| S | R | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | - |

**Equazione di funzionamento:**
```
Q* = S + R'Q
```

**Tabella delle eccitazioni** (ingressi: Qt, Qt+1; uscita: configurazione S,R che realizza la transizione):

| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

---

## Elementi di memoria — Latch

### Sincronismo – Segnale di Clock

- Un bistabile asincrono modifica il proprio stato solo in relazione ad eventi sugli ingressi
- Il progetto di circuiti digitali può richiedere che la **modifica dello stato avvenga in modo controllato**, e questo implica la necessità dell'aggiunta di un **ingresso di controllo** al bistabile
- Il segnale applicato all'ingresso di controllo può essere di due tipi: **aperiodico** o **periodico**
- Quando è periodico prende il nome di **clock**

Forma d'onda del clock: livello 0/1, con fronte di salita e fronte di discesa; periodo T_CK composto da T_L (tempo basso) e T_H (tempo alto).

- **T_H / T_CK** è detto ***duty-cycle***
- **1/T_CK** è detta ***frequenza di clock F_CK***

---

### Latch: SR

Il **latch SR** è ottenuto aggiungendo al bistabile asincrono SR un circuito di controllo (due porte AND che condizionano S e R con il segnale C).

- Sul livello alto di C una variazione sugli ingressi modifica lo stato interno e lo stato interno modifica le uscite Q e Q'
  - **C=1** → modalità ***trasparente***
  - **C=0** → modalità ***opaca***

**Tabella delle transizioni:**

| C | S | R | Q* | |
|---|---|---|---|---|
| 0 | - | - | Q | |
| 1 | 0 | 0 | Q | hold |
| 1 | 0 | 1 | 0 | reset |
| 1 | 1 | 0 | 1 | set |
| 1 | 1 | 1 | - | not allowed |

**Tabella delle eccitazioni:**

| Q | Q* | C | S | R |
|---|---|---|---|---|
| 0 | 0 | 0 | - | - |
| 1 | 1 | 0 | - | - |
| 0 | 0 | 1 | 0 | - |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | - | 0 |

**Espressione logica:**
```
Q* = C'Q + C(S + R'Q)
```

---

### Latch: D

Il **latch D** è ottenuto a partire da un latch SR imponendo che `S = R'`.

- **C=1** → modalità ***trasparente***, Q segue l'ingresso
- **C=0** → modalità ***opaca***, Q mantiene l'ultimo ingresso letto

**Tabella delle transizioni:**

| C | D | Q* |
|---|---|---|
| 0 | - | Q |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Tabella delle eccitazioni:**

| Q | Q* | C | D |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 1 | 1 | 0 | - |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 |

**Espressione logica:**
```
Q* = C'Q + CD
```

---

### Latch: JK

Il **latch JK** è simile ad un SR, ma con la configurazione **J=K=1** (con C=1) il valore dello stato viene invertito.
- Per J=K=1 si ottiene `Q* = Q'`

**Tabella delle transizioni:**

| C | J | K | Q* | |
|---|---|---|---|---|
| 0 | - | - | Q | |
| 1 | 0 | 0 | Q | hold |
| 1 | 0 | 1 | 0 | reset |
| 1 | 1 | 0 | 1 | set |
| 1 | 1 | 1 | Q' | toggle |

**Tabella delle eccitazioni:**

| Q | Q* | C | J | K |
|---|---|---|---|---|
| 0 | 0 | 0 | - | - |
| 1 | 1 | 0 | - | - |
| 0 | 0 | 1 | 0 | - |
| 0 | 1 | 1 | 1 | - |
| 1 | 0 | 1 | - | 1 |
| 1 | 1 | 1 | - | 0 |

**Espressione logica:**
```
Q* = C'Q + C(K'Q + JQ')
```

---

### Tempi di Hold e Set-Up

Per essere riconosciuto correttamente, un ingresso primario di un bistabile deve rimanere stabile all'interno di una **finestra di tempo** nell'intorno di un fronte del clock.

- **Tempo di Set-Up (T_su)**: intervallo minimo che precede l'evento di clock durante il quale l'ingresso deve essere mantenuto stabile
- **Tempo di Hold (T_H)**: intervallo minimo che segue l'evento di clock durante il quale l'ingresso deve essere mantenuto stabile

**Ad esempio** (diagramma temporale con Clock, D-ingresso, Q-stato):
- T_H : tempo di Hold
- T_su : tempo di Set-Up
- T_pro : tempo di propagazione (ritardo tra fronte di clock e stabilizzazione di Q)

---

## Elementi di memoria — Flip-Flop

### Dai Latch ai Flip-Flop

I latch, spesso, non consentono di garantire un comportamento affidabile nella realizzazione di una data funzionalità.

**Esempio 1: analisi del comportamento del latch JK**

Diagramma temporale: con J=1,K=0 → Set; poi J=0,K=1 → Reset. Nella regione finale evidenziata, con **J=K=1** e C alto, Q e Q' oscillano ("◻◻◻◻") con esito incerto (?).

- Per **J=K=1** il bistabile ha un comportamento instabile
  - Le uscite Q e Q' hanno un comportamento oscillatorio ed il valore risultante quando J, K o C cambiano non è noto a priori (**corsa critica**)

---

### Flip-Flop

- I **Flip-Flop** consistono in una modifica dei bistabili sincroni in modo che lo stato possa modificare le uscite solo in corrispondenza di un **evento (fronte)** del segnale di controllo
- Realizzati utilizzando **due latch in cascata** con clock in contro-fase:
  - Latch principale (**master**)
  - Latch ausiliario (**slave**)

Schema: Latch SR (Master) con S, C(invertito), R → Q', Q intermedi → alimentano (incrociati) il Latch SR (Slave) con C diretto → Q', Q finali.

Simbolo standard: blocco **FF-SR** (S, C, R → Q', Q)

---

### Tabelle delle Transizioni e delle Eccitazioni dei FF più comuni

> ⚠️ Nella Tabella delle Transizioni e nella Tabella delle Eccitazioni, il segnale di clock non è più presente perché è implicito che l'evoluzione avviene sul fronte.

**Flip-Flop SR**

Transizioni:
| S | R | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | - |

Eccitazioni:
| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

**Flip-Flop JK**

Transizioni:
| J | K | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | Q' |

Eccitazioni:
| Q | Q* | J | K |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | - |
| 1 | 0 | - | 1 |
| 1 | 1 | - | 0 |

**Flip-Flop D**

Transizioni:
| D | Q* |
|---|---|
| 0 | 0 |
| 1 | 1 |

Eccitazioni:
| Q | Q* | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Flip-Flop T**

> Il Flip-Flop di tipo T è un ulteriore tipo di Flip-Flop dove l'uscita viene invertita nel caso in cui l'ingresso T=1.

Transizioni:
| T | Q* |
|---|---|
| 0 | Q |
| 1 | Q' |

Eccitazioni:
| Q | Q* | T |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Slide di riepilogo finale** (Eccitazioni FF D con don't care):
| Q | Q* | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | - |
| 1 | 1 | - |

---

### Latch & Flip-Flop: Pre-set e Clear

- Spesso, nei Flip Flop e nei Latch sono presenti degli **ingressi diretti** utilizzati per scavalcare gli ingressi dati e forzare particolari valori sulle uscite
  - Gli ingressi diretti sono **asincroni**
  - Sono utili per:
    - Stabilire lo stato iniziale del Flip-Flop o del Latch
    - Mantenere il Flip-Flop o il Latch in uno stato particolare indipendentemente dai dati presenti ai terminali di ingresso

**Esempio di simbolo standard** con ingressi diretti di Pre-Set e Clear (attivi bassi) — FF D su fronte di discesa:
- Ingressi: D, C (clock, fronte di discesa), Pre-Set (attivo basso), Clear (attivo basso)
- Uscite: Q, Q'
-e 

---

# Reti Logiche — I Contatori
## Introduzione ai contatori sincroni

### I contatori

- Sono speciali circuiti sequenziali che **ripetono una sequenza di conteggio** prestabilita evolvendo ad ogni ciclo di clock da una parola alla successiva
  - **Nessun ingresso** ad eccezione dell'impulso di conteggio (o clock) e reset
- Sono facilmente rappresentabili da una **macchina di Moore** con gli stati connessi ad anello

```
        S0
      ↗    ↘
   S3        S1
      ↖    ↙
        S2
```
(Ciclo: S0 → S1 → S2 → S3 → S0 → …)

---

### Caratteristiche di un contatore

- **Il modulo (M)**
  - M individua *il numero di simboli in uscita* prodotti dal contatore e, di conseguenza, il periodo del conteggio
- **Il codice (C)**
  - C è *l'insieme dei valori delle uscite usato* per rappresentare il conteggio
  - Definisce la successione degli M valori associati allo stato attraverso cui il contatore evolve
- **Esempio:**
  - Il contatore BCD è un particolare caso di contatore binario a 4 bit con modulo 10

---

### Esempi di contatori

- **Contatore binario a N bit:**
  - 2^N stati
  - N=3 → 000, 001, 010, 011, 100, 101, 110, 111, 000, …
- **Contatore one-hot a N bit**
  - N stati
  - N=4: 0001, 0010, 0100, 1000, 0001, …
- **Contatore BCD:**
  - 4 bit – Conteggio da 0 a 9
  - 0000, 0001, 0010, 0011, 0100, 0101, 0110, 0111, 1000, 1001, 0000, …
- **Conteggio stabilito dal progettista:**
  - Es: 100, 110, 000, 001, 100, ...

---

### Sintesi di un contatore (1)

- Il primo passo della sintesi di un contatore è la definizione della sequenza di conteggio
- Se la sequenza di conteggio **non presenta parole ripetute** (es. 000, 001, 010, 101, 000, …)
  - la codifica della macchina è data direttamente dalla sequenza di conteggio
  - lo stato interno è uguale all'uscita, e quindi è necessario sintetizzare soltanto la funzione di stato prossimo
    - `Q* = F(Q)`

**Esempio di tabella:**

| Q | Q* |
|---|---|
| 000 | 001 |
| 001 | 010 |
| 010 | 101 |
| 101 | 111 |
| 111 | 000 |

Flusso: **Tabella delle transizioni** → **Tabella delle eccitazioni** → **Sintesi della funzione stato prossimo**

---

### Sintesi di un contatore (2)

- Se la macchina presenta **almeno una parola ripetuta** nel ciclo di conteggio (es. 00, 01, **10**, **10**, 11, 00 …)
  - La codifica della macchina può essere stabilita come per le FSM
  - È necessario sintetizzare anche la funzione di uscita
    - `Q* = F(Q)`
    - `Out = F(Q)`

**Esempio di tabella:**

| Q | Q* | Out |
|---|---|---|
| 000 | 001 | 00 |
| 001 | 010 | 01 |
| 010 | 011 | 10 |
| 011 | 100 | 10 |
| 100 | 000 | 11 |

Flusso: **Tabella delle transizioni** → **Tabella delle eccitazioni** → **Sintesi della funzione stato prossimo** + **Sintesi della funzione di uscita**

---

## I Contatori — Esempio di Sintesi

### Esempio – Sintesi di un contatore

Si vuole sintetizzare un contatore con il seguente ciclo di conteggio usando FF di tipo **T**:

```
000, 001, 010, 101, 111, 000 …
```

**Soluzione:**

**1° Passo: Tabella delle Transizioni**

| Q2Q1Q0 | Q2*Q1*Q0* |
|---|---|
| 000 | 001 |
| 001 | 010 |
| 010 | 101 |
| 101 | 111 |
| 111 | 000 |

**2° Passo: Tabella delle Eccitazioni** (per FF di tipo T: `T = Q ⊕ Q*`)

| Q2Q1Q0 | T2T1T0 |
|---|---|
| 000 | 001 |
| 001 | 011 |
| 010 | 111 |
| 101 | 010 |
| 111 | 111 |

**3° Passo: Mappe di Karnaugh** (per T2, T1, T0; celle non specificate = don't care, essendo 011, 100, 110 stati non raggiunti)

**T2** (righe Q2, colonne Q1Q0: 00,01,11,10):
| Q2\Q1Q0 | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 0 | - | 1 |
| 1 | - | 0 | 1 | - |

**T1**:
| Q2\Q1Q0 | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | - | 1 |
| 1 | - | 1 | 1 | - |

**T0**:
| Q2\Q1Q0 | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 1 | - | 1 |
| 1 | - | 0 | 1 | - |

**4° Passo: Sintesi Combinatoria**

Raggruppamenti sulle mappe di Karnaugh (celle cerchiate, includendo i don't care dove conveniente):
- Su T2: raggruppamento delle celle (11,11) e (0,11) → copertura di Q1
- Su T1: raggruppamento su colonna 01 e 11 → copertura di Q1 e Q0
- Su T0: raggruppamento su riga 0 e colonna 11 → copertura di Q1 e Q2'

**Risultato finale:**

```
T2 = Q1
T1 = Q1 + Q0
T0 = Q1 + Q2'
```
-e 

---

# Reti Logiche — Algebra di Boole

## Algebra di Boole

Un **Sistema Algebrico** è la combinazione di un insieme di elementi, un insieme di operatori e un numero fissato di assiomi.

L'**algebra di Boole** (o booleana) è una struttura algebrica identificata dalla sestupla **(B, +, \*, ', 0, 1)** dove:
- **B** è il supporto, cioè l'insieme di elementi su cui vengono definite le operazioni
  - L'**algebra di commutazione** è un'algebra di Boole a due valori: B={0,1}
- **+, \*, '** sono le operazioni binarie OR e AND e l'operazione unaria NOT
- **0, 1** sono elementi speciali di B
  - 0 è l'elemento neutro rispetto a +
  - 1 è l'elemento neutro rispetto a *
- **Assiomi** (Postulati di Huntington) — presentati di seguito

---

## Algebra di commutazione (operazioni binarie)

Le due operazioni binarie di somma logica o disgiunzione (**OR**) e di prodotto logico o congiunzione (**AND**) sono definite come:

| + | 0 | 1 |    | * | 0 | 1 |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 |    | 0 | 0 | 0 |
| 1 | 1 | 1 |    | 1 | 0 | 1 |

*Nota: il simbolo associato all'AND viene spesso omesso.*

L'operazione unaria di complementazione o negazione (**NOT**) è definita come:

| x | x' |
|---|---|
| 0 | 1 |
| 1 | 0 |

*Nota: il simbolo associato al NOT può essere indicato in 3 modi: x', !x, x̄ (barra sopra)*

**Precedenza:** NOT > AND > OR
- Si usano le parentesi per cambiarne la priorità

---

## Assiomi dell'algebra di commutazione (postulati di Huntington)

- Le operazioni di disgiunzione (+) e congiunzione (\*) sono **commutative**, cioè per ogni a, b ∈ B:
  - `a+b = b+a`     `a*b = b*a`
- Le due operazioni sono **distributive** ciascuna rispetto all'altra, cioè per ogni a, b, c ∈ B risulta:
  - `(b+c)*a = (b*a)+(c*a)`     `(b*c)+a = (b+a)*(c+a)`
- Esiste un **elemento neutro** (o identità) rispetto a + (indicato con 0) e un elemento neutro rispetto a * (indicato con 1):
  - `a+0 = a`     `a*1 = a`
- Per ogni a ∈ B esiste l'elemento a' ∈ B, detto **negazione logica o complemento** di a, tale che:
  - `a+a' = 1`     `a*a' = 0`

---

## Proprietà dell'algebra di commutazione

1. **Elemento complemento**
   - `a+1 = 1`     `a*0 = 0`
2. **Idempotenza**
   - `a+a = a`     `a*a = a`
3. **Unicità dell'elemento inverso**
   - Il complemento di a, detto a', è unico
4. **Associativa**
   - `a+(b+c) = (a+b)+c`     `a*(b*c) = (a*b)*c`
5. **Assorbimento**
   - `a+(a*b) = a`     `a*(a+b) = a`
6. **Involuzione**
   - `(a')' = a`
7. **Leggi di De Morgan**
   - `(a+b)' = a'*b'`     `(a*b)' = a'+b'`
8. **Consenso**
   - `a*b+a'*c+b*c = a*b+a'*c`
   - `(a+b)*(a'+c)*(b+c) = (a+b)*(a'+c)`
9. **Semplificazione**
   - `a+a'b = a+b`     `a*(a'+b) = a*b`
10. **Principio di dualità**
    - Ogni identità deducibile dai postulati dell'algebra booleana è trasformata in un'altra identità se:
      - Ogni congiunzione viene sostituita da una disgiunzione e viceversa
      - Ogni elemento identità 0 viene sostituito da un elemento identità 1 e viceversa
    - **Esempio (assorbimento):** `a+(a*b) = a`  ↔  `a*(a+b) = a`

---

## Dimostrazione delle proprietà

- Il modo più semplice per dimostrare le proprietà è quello **esaustivo**
  - Si dimostra per tutte le possibili combinazioni di valori di tutte le variabili
- È possibile dimostrare una proprietà mediante gli assiomi (e altre proprietà già dimostrate)

**Esempio:** `a+a = a`

```
a+a
= (a+a)*1              [x*1=x, elemento neutro]
= (a+a)*(a+a')         [x+x'=1, complemento]
= a+(a*a')             [proprietà distributiva]
= a+0                  [x*x'=0, complemento]
= a                    [x+0=x, elemento neutro]
```

---

# Reti Logiche — Algebra di Boole
## Espressioni e funzioni booleane

### Espressioni booleane

L'**espressione booleana** (o logica) è una combinazione di costanti (0 e 1) e variabili unite mediante i tre operatori logici.

Formalmente:
- 0, 1 sono espressioni booleane
- Una singola variabile x è un'espressione booleana
- Se g e h sono espressioni booleane lo sono anche g+h, g\*h e g'
- Non esistono altre espressioni oltre a quelle generabili con le regole sopra

**Esempi:**
- `x*y*z+y'*z'` è un'espressione booleana
- `x*+y` **non** è un'espressione booleana

---

### Funzioni booleane

Una **funzione booleana** (o logica) a n variabili:

```
f: {0,1}ⁿ → {0,1}
```

può essere rappresentata utilizzando la **tabella della verità**.

Una tabella della verità specifica la relazione che esiste tra ogni elemento del dominio di f({0,1}ⁿ) e la corrispondente immagine (elemento del codominio).

**Esempio:**

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

---

### Da espressione a funzione

Ogni espressione booleana di n variabili realizza una singola funzione booleana di n variabili.

Un modo per derivare la tabella delle verità di un'espressione consiste nel calcolarne il valore per tutte le possibili combinazioni di valori (0 e 1) assegnabili a ciascuna variabile.

**Esempio:** `f(a,b) = a'b+ab`

```
f(0,0) = 0'0+00 = 0
f(0,1) = 0'1+01 = 1
f(1,0) = 1'0+10 = 0
f(1,1) = 1'1+11 = 1
```

| a | b | f(a,b) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

---

### Equivalenza tra espressioni

Due espressioni booleane sono **equivalenti** se e solo se sono riconducibili alla stessa funzione (cioè hanno tabelle delle verità uguali).

**Esempio:** `(a'*b')'*a = a`

| a | b | c | (a'\*b')'\*a | a |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

Le proprietà dell'algebra di commutazione possono essere utilizzate per manipolare una espressione booleana ed ottenerne una equivalente.

**Esempio:**

```
(a'*b')'*a  =  (a+b)*a  =  a
              De Morgan   Assorbimento
```

Le proprietà e gli assiomi, essendo uguaglianze tra due espressioni, possono essere dimostrate con i due modi qui mostrati (esaustivo o algebrico).

---

### Da funzione a espressione

Ogni funzione booleana di n variabili può essere espressa attraverso una espressione booleana di n variabili. Ad una singola funzione corrispondono **infinite espressioni booleane**.

**Esempio:**

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

Possibili espressioni equivalenti: `f(a,b,c) = (a'*b')'*a`, oppure semplicemente `f(a,b,c) = a`, … (infinite altre).

**Domanda aperta:** Come generare un'espressione?

---

# Reti Logiche — Algebra di Boole
## Forme canoniche

### Da funzione a espressione

Il problema che ci si pone è come identificare un'espressione corrispondente ad una funzione.

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| ... | | | |

---

### Letterale

Un **letterale** è una coppia (variabile, valore):
- (x, 1) è indicato come **x** (variabile in forma naturale)
- (x, 0) rappresenta la variabile x in forma negata (complementata) ed è indicato come **x'**

In termini più intuitivi, un letterale è una variabile presa nella sua forma naturale o negata:
- Se il letterale x vale 1, allora la variabile x vale 1 (e viceversa)
- Se il letterale x' vale 1, allora la variabile x vale 0 (e viceversa)

---

### Somma di prodotti e prodotto di somme

- Un **termine prodotto** è la congiunzione (AND) di più letterali
  - Esempio: `abc`, `b'c`, `a'c`
- **Somma di prodotti** è un'espressione definita come disgiunzione di più termini prodotto
  - Esempio: `abc + b'c + a'c`
- Un **termine somma** è la disgiunzione (OR) di più letterali
  - Esempio: `a+b+c`, `b'+c`, `a'+c`
- **Prodotto di somme** è un'espressione definita come congiunzione di più termini somma
  - Esempio: `(a+b+c)*(b'+c)*(a'+c)`

---

### Mintermine

Un termine prodotto in cui compaiono i letterali corrispondenti a **tutte** le variabili della funzione e per cui la funzione assume valore 1 è detto **mintermine** della funzione.
- La variabile compare nella forma naturale x se nella configurazione di ingresso della tabella ha valore 1, nella forma complementata x' se ha valore 0

**Esempio:** `ab'c'` e `abc'` sono due mintermini della funzione:

| a | b | c | f(a,b,c) | mintermine |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | |
| 0 | 0 | 1 | 0 | |
| 0 | 1 | 0 | 0 | |
| 0 | 1 | 1 | 0 | |
| 1 | 0 | 0 | 1 | ab'c' |
| 1 | 0 | 1 | 1 | |
| 1 | 1 | 0 | 1 | abc' |
| 1 | 1 | 1 | 1 | |

---

### Maxtermine

Un termine somma in cui compaiono i letterali corrispondenti a **tutte** le variabili della funzione e per cui la funzione assume valore 0 è detto **maxtermine** della funzione.
- La variabile compare nella forma naturale x se nella configurazione di ingresso della tabella ha valore 0, nella forma complementata x' se ha valore 1

**Esempio:** `(a+b+c)` e `(a+b'+c')` sono due maxtermini della funzione:

| a | b | c | f(a,b,c) | maxtermine |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | a+b+c |
| 0 | 0 | 1 | 0 | |
| 0 | 1 | 0 | 0 | |
| 0 | 1 | 1 | 0 | a+b'+c' |
| 1 | 0 | 0 | 1 | |
| 1 | 0 | 1 | 1 | |
| 1 | 1 | 0 | 1 | |
| 1 | 1 | 1 | 1 | |

---

### Prima forma canonica

La **prima forma canonica** è un'espressione della funzione ottenuta come **somma dei mintermini**.

**Esempio:**

| a | b | f(a,b) | | a | b | f1(a,b) | | a | b | f2(a,b) |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | = | 0 | 0 | 0 | + | 0 | 0 | 0 |
| 0 | 1 | 1 | | 0 | 1 | 1 | | 0 | 1 | 0 |
| 1 | 0 | 0 | | 1 | 0 | 0 | | 1 | 0 | 0 |
| 1 | 1 | 1 | | 1 | 1 | 0 | | 1 | 1 | 1 |

f1 = a'b   f2 = ab   →   `f(a,b) = a'b + ab`

**Un altro esempio:**

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

```
f(a,b,c) = a'b'c + a'bc' + a'bc + ab'c' + abc
```

---

### Seconda forma canonica

La **seconda forma canonica** è un'espressione della funzione ottenuta come **prodotto dei maxtermini**.

**Esempio:**

| a | b | f(a,b) | | a | b | f1(a,b) | | a | b | f2(a,b) |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | = | 0 | 0 | 0 | * | 0 | 0 | 1 |
| 0 | 1 | 1 | | 0 | 1 | 1 | | 0 | 1 | 1 |
| 1 | 0 | 0 | | 1 | 0 | 1 | | 1 | 0 | 0 |
| 1 | 1 | 1 | | 1 | 1 | 1 | | 1 | 1 | 1 |

f1 = a+b   f2 = (a'+b)   →   `f(a,b) = (a+b) * (a'+b)`

**Un altro esempio:**

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

```
f(a,b,c) = (a+b+c) * (a'+b+c') * (a'+b'+c)
```

---

### Forme canoniche (definizione formale)

**Prima forma canonica:**

```
f = (x1'...xn')*f(0,...,0) + (x1'...xn)*f(0,...,1) + ... + (x1...xn)*f(1,...,1)
```

dove:
- `(x1'...xn'), (x1'...xn), ..., (x1...xn)` sono tutti i possibili 2ⁿ termini prodotto in cui compaiono tutte le n variabili della funzione f prese in forma naturale o negata
- `f(0,...,0), ..., f(1,...,1)` sono i valori che la funzione assume quando la configurazione delle variabili sia, rispettivamente, (0,...,0), ..., (1,...,1)

**Seconda forma canonica:**

```
f = ((x1'+...+xn')+f(1,...,1)) * ((x1'+...+xn)+f(1,...,0)) * ... * ((x1+...+xn)+f(0,...,0))
```

dove:
- `(x1'+...+xn'), (x1'+...+xn), ..., (x1+...+xn)` sono tutti i possibili 2ⁿ termini somma in cui compaiono tutte le n variabili della funzione f prese in forma naturale o negata
- `f(1,...,1), ..., f(0,...,0)` sono i valori che la funzione assume quando la configurazione delle variabili sia, rispettivamente, (1,...,1), ..., (0,...,0)

---

### Teorema di espansione di Shannon

La descrizione formale introdotta per le forme canoniche deriva direttamente dall'applicazione iterativa del **Teorema di espansione di Shannon**.

Se `f: Bⁿ → B` è una funzione booleana si ha:

```
f(x1,x2,...,xn) = x1'*fx1' + x1*fx1
```

per ogni (x1,x2,...,xn) in Bⁿ.
- Esempio: `f(a,b,c) = a'*f(0,b,c) + a*f(1,b,c)`

**Dualmente:**

```
f(x1,x2,...,xn) = (x1'+fx1) * (x1+fx1')
```

per ogni (x1,x2,...,xn) in Bⁿ.
- Esempio: `f(a,b,c) = (a'+f(1,b,c)) * (a+f(0,b,c))`

---

### Teorema di espansione di Shannon — Esempio

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

```
f(a,b,c) = a'b'c'*f(0,0,0) + a'b'c*f(0,0,1) + a'bc'*f(0,1,0) + a'bc*f(0,1,1)
         + ab'c'*f(1,0,0)  + ab'c*f(1,0,1)  + abc'*f(1,1,0)  + abc*f(1,1,1)

         = a'b'c'*0 + a'b'c*1 + a'bc'*0 + a'bc*1 + ab'c'*1 + ab'c*1 + abc'*0 + abc*1

         = a'b'c + a'bc + ab'c' + ab'c + abc
```
→ **Prima Forma Canonica**

---

### Espansione di Shannon su espressioni

**Osservazione:** il teorema di espansione di Shannon può essere applicato anche su espressioni booleane.

**Esempio:** espandendo rispetto ad `a` la funzione booleana `f(a,b,c) = ab+b'+a'bc'` si ottiene:

```
f(a,b,c) = a*(b+b') + a'*(b'+bc') = ab+ab'+a'b'+a'bc'
              f(1,b,c)    f(0,b,c)
```

In particolare:
```
f(1,b,c) = 1b+b'+1'bc' = b+b'
f(0,b,c) = 0b+b'+0'bc' = b'+bc'
```

---

### Espansione di Shannon su espressioni (espansione completa)

Espandendo iterativamente un'espressione su tutte le variabili si ottiene la **forma canonica**.

**Esempio:** `f(a,b,c) = ab+b'+a'bc'`

```
= a'*(b'+bc') + a*(b+b')
= a'*(b'*(1)+b*(c')) + a*(b'*(1)+b*(1))
= a'*(b'*(c'+c)+b*(c')) + a*(b'*(c'+c)+b*(c'+c))
= a'b'c' + a'b'c + a'bc' + ab'c' + ab'c + abc' + abc
```
-e 

---

# Reti Logiche — Reti combinatorie

## Reti combinatorie

Una **rete combinatoria** è un circuito logico la cui uscita dipende in ciascun istante soltanto dal valore degli ingressi.
- È un insieme di porte logiche interconnesse tra di loro **senza anelli** per realizzare una data funzionalità

*(Schema: blocco generico con ingressi a, b, c → uscita out)*

Si utilizza l'algebra di commutazione per rappresentare in modo formale le specifiche ed il circuito relativi ad una rete combinatoria.

---

## Rappresentazione di un circuito combinatorio

Un circuito combinatorio è descritto tramite un'**espressione booleana**.

**Esempio:** ingressi a, b, c → uscita out, con `out = ac' + bc`

Gli ingressi (e l'uscita) del circuito sono rappresentati dalle variabili booleane (a, b, c, out nell'esempio). Le porte logiche AND, OR, NOT sono rappresentate dagli operatori dell'algebra di commutazione:

**AND**
| a | b | ab |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**OR**
| a | b | a+b |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

**NOT**
| a | a' |
|---|---|
| 0 | 1 |
| 1 | 0 |

Le altre porte (NAND, NOR, XOR, XNOR) possono essere rappresentate in termini di espressione booleana:

| a | b | NAND (ab)' | NOR (a+b)' | XOR a'b+ab' | XNOR (a'b+ab')' |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

---

## Rappresentazione di una specifica

Una specifica di una rete combinatoria è rappresentata tramite una **tabella delle verità**. È possibile anche indicare ciascuna riga della tabella con il numero decimale ottenuto convertendo la stringa di bit corrispondente agli ingressi.

**Esempio:**

| # | a | b | c | f(a,b,c) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 2 | 0 | 1 | 0 | 1 |
| 3 | 0 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | 1 |
| 5 | 1 | 0 | 1 | 0 |
| 6 | 1 | 1 | 0 | 0 |
| 7 | 1 | 1 | 1 | 1 |

**On-set / Off-set:** una versione più compatta della specifica è costituita dallo **on-set**, cioè dall'insieme dei valori decimali corrispondenti ai mintermini. Dualmente si può calcolare lo **off-set** come insieme dei valori decimali dei maxtermini.

Per l'esempio sopra:
- **on-set** = {1,2,3,4,7} — rappresentato anche come `on-set(1,2,3,4,7)` oppure `∑(1,2,3,4,7)`
- **off-set** = {0,5,6} — rappresentato anche come `off-set(0,5,6)` oppure `ɸ(0,5,6)`

---

## Condizioni di indifferenza (don't care)

In alcuni casi la funzione non è specificata per qualche configurazione di ingresso.
- Tali configurazioni sono dette **condizioni di indifferenza** o **don't care**, indicate con il simbolo `–`
- Il **dc-set** è l'insieme delle condizioni di indifferenza

**Esempio:**

| # | a | b | c | f(a,b,c) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 2 | 0 | 1 | 0 | - |
| 3 | 0 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | 1 |
| 5 | 1 | 0 | 1 | - |
| 6 | 1 | 1 | 0 | 0 |
| 7 | 1 | 1 | 1 | 1 |

- **dc-set** = {2,5} — rappresentato anche come `dc-set(2,5)` oppure `Δ(2,5)`

> Per definire una specifica è necessario indicare sia on-set che dc-set (se sono presenti dei don't care)

### Origine delle condizioni di indifferenza

La funzione che si vuole sintetizzare può essere parte di un circuito più complesso che ne:
- **Controlla** gli ingressi
- **Utilizza** l'uscita

*(Schema: ingressi esterni x,y generano a,b,c che alimentano f(a,b,c); l'uscita f alimenta un blocco esterno che produce o)*

I don't care sono dovuti alle condizioni di:
- **Controllabilità** della funzione
- **Osservabilità** della funzione

---

### Condizioni di indifferenza – controllabilità

Un don't care può esser dovuto al fatto che la configurazione di ingresso **non si presenterà mai** per la funzione (configurazione non controllabile).

**Esempio:** circuito con ingressi x e y che genera i valori di ingresso di f(a,b,c):
```
a = x
b = x + y
c = x'
```

| x | y | a | b | c |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

Il circuito a monte genererà soltanto le configurazioni **1, 3 e 6**.
- Il dc-set dovuto alla controllabilità di f(a,b,c) è **{0,2,4,5,7}**

---

### Condizioni di indifferenza – osservabilità

Un don't care può esser dovuto al fatto che per una data configurazione di ingresso l'uscita della funzione verrà **«ignorata»** dal circuito a valle (uscita non osservabile).

**Esempio:** funzione f(a,b,c) all'interno di un circuito più complesso con ingressi a,b,c (più x,y esterni) e uscita o generata come:
```
o = f + a
```

Per tutti i casi in cui a=1, allora o=1 a prescindere dal valore di f. Quindi:
- f non è osservabile per a=1
- Il dc-set dovuto all'osservabilità di f(a,b,c) è **{4,5,6,7}**

---

### Condizioni di indifferenza – osservabilità (regole)

Per definire le condizioni di non osservabilità si può notare che:
- **Uno 0** su un ingresso di una porta **AND** rende non osservabile l'altro ingresso
- **Un 1** su un ingresso di una porta **OR** rende non osservabile l'altro ingresso

**AND:** (0 su a rende non osservabile il valore di b)
| a | b | ab |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**OR:** (1 su a rende non osservabile il valore di b)
| a | b | a+b |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

- Considerazioni simili possono esser tratte per le porte NAND e NOR
- Le porte NOT, XOR e XNOR **non** presentano condizioni di non osservabilità

---

### Condizioni di indifferenza – osservabilità (analisi del percorso)

L'analisi di osservabilità di una funzione va svolta considerando il percorso che va dalla funzione fino all'uscita principale del circuito complessivo.

**Esempio:** con c=1 fissato, e con condizione {0,1} → a=0 and b=0, si propaga fino all'uscita o attraverso un multiplexer/porta condizionata da c=1, generando:
```
dc-set = {0,1,3,5,7}
```

---

## Quiz

Quali sono i DC dovuti alla controllabilità di F? E quali alla osservabilità?

🔗 https://tinyurl.com/palermo23rlq1

---

# Reti Logiche — Reti combinatorie
## Introduzione alla sintesi combinatoria a due livelli

### Sintesi combinatoria

Data una funzione booleana il problema della **sintesi combinatoria** è identificare un'espressione booleana ad essa corrispondente.
- **Traduzione:** dalla specifica si ricava una soluzione iniziale
- **Ottimizzazione:** l'obiettivo è identificare un'espressione finale «ottima» in base ad un criterio di valutazione detto **cifra di merito**

```
                    sintesi combinatoria
specifica → traduzione → rete logica → ottimizzazione → rete logica
```

---

### Forma canonica come soluzione iniziale

La soluzione iniziale per la sintesi combinatoria può esser data dalla **prima forma canonica**.

**Esempio:** `f(x,y,z) = on-set(2,6,7)`

| x | y | z | f(x,y,z) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

```
f(x,y,z) = x'yz' + xyz' + xyz
```

---

### Sintesi di funzioni con valori don't care

Durante la sintesi un don't care può essere gestito come un 1 o come uno 0.

**Esempio:** `f(x,y,z) = on-set(2,6) dc-set(7)`

| x | y | z | f(x,y,z) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | - |

```
f(x,y,z) = x'yz' + xyz'          (don't care trattato come 0)
   oppure
f(x,y,z) = x'yz' + xyz' + xyz    (don't care trattato come 1)
```

I don't care possono essere opportunamente sfruttati per ottimizzare il circuito risultante.

---

### Sintesi combinatoria a due livelli

La prima forma canonica è specificata nella forma di **somma di mintermini**, o più in generale, **somma di prodotti logici**.

La sintesi combinatoria a due livelli utilizza la **somma di prodotti (SoP)** come modello di riferimento per la soluzione ottimizzata.

> Il problema della sintesi può essere affrontato anche utilizzando la seconda forma canonica ed il **prodotto di somme (PoS)** come modello di riferimento.

---

### Sintesi mediante trasformazioni algebriche

Un primo approccio per l'ottimizzazione può essere trasformare iterativamente la prima forma canonica e le successive espressioni ottenute mediante l'applicazione diretta delle proprietà dell'algebra.

**Esempio:** si vuole ottimizzare l'espressione in prima forma canonica `f(x,y,z) = x'yz' + xyz' + xyz`, considerando come cifra di merito il **numero di letterali** presenti.

Nell'espressione di partenza il numero dei letterali è pari a **9**.

**Svolgimento:**
```
f(x,y,z) = x'yz' + xyz' + xyz
         = (x'+x)yz' + xyz          [proprietà distributiva]
         = 1yz' + xyz               [x+x'=1 complemento]
         = yz' + xyz                [x*1=x elemento neutro]
         = y(z' + xz)               [proprietà distributiva]
         = y(z' + x)                [x+x'y=x+y semplificazione]
         = yz' + xy                 [proprietà distributiva]
```
L'espressione logica ottenuta è di costo inferiore (**4 letterali**) rispetto alla forma canonica di partenza.

**Svolgimento alternativo:**
```
f(x,y,z) = x'yz' + xyz' + xyz
         = x'yz' + xyz' + xyz' + xyz    [x+x=x idempotenza]
         = yz'(x'+x) + xy(z'+z)         [proprietà distributiva]
         = yz'·1 + xy·1                 [x+x'=x complemento]
         = yz' + xy                     [x*1=x elemento neutro]
```
Siamo arrivati alla stessa soluzione!

L'applicazione diretta delle proprietà dell'algebra **non permette di identificare una procedura sistematica**. Non è quindi possibile definire un algoritmo che:
- Trasformi in modo sistematico la soluzione
- Determini se un'espressione ottenuta è ottima

C'è quindi la necessità di definire **metodi sistematici** di sintesi combinatoria!

---

### Metodi per la sintesi combinatoria su due livelli

Possiamo partizionare gli approcci per la sintesi in:
- **Metodi esatti** – individuano la migliore soluzione possibile confrontando teoricamente tutte le possibili alternative
- **Metodi euristici** – individuano una soluzione buona con un tempo di calcolo ridotto decidendo opportunamente quali alternative valutare

In questo corso studieremo due metodi esatti per la sintesi combinatoria a due livelli:
- Il **metodo delle mappe di Karnaugh**
- Il **metodo di Quine-McCluskey**

---

# Reti Logiche — Reti combinatorie
## Cifre di merito

### Caratteristiche extra-funzionali di un circuito

L'obiettivo della progettazione digitale è individuare una realizzazione circuitale che:
- Soddisfi i requisiti funzionali della specifica
- Abbia buone caratteristiche rispetto ad una serie di aspetti extra-funzionali

**Aspetti extra-funzionali di interesse:**
- **Area:** si vuole minimizzare la dimensione del circuito di silicio
- **Prestazioni:** si vuol minimizzare la latenza del circuito
- **Altri parametri:** consumo di potenza, …

---

### Valutazione delle caratteristiche extra-funzionali

L'unica valutazione esatta delle caratteristiche extra-funzionali è proseguire la fase di sintesi fino alla realizzazione circuitale finale.

Tale approccio è impraticabile poiché:
- Troppo complesso
- Troppo costoso
- Troppo lungo

---

### Stima delle caratteristiche extra-funzionali

Nella ricerca di una soluzione ottima è necessario poter stimare le caratteristiche extra-funzionali:
- Al più **alto livello possibile di astrazione**, per decidere se proseguire o interrompere la ricerca dell'ottimo
- Con un **basso costo computazionale** di stima, in modo tale che il calcolo sia rapido

Nel processo di sintesi si adottano quindi delle **cifre di merito** che rappresentino stime indipendenti dalla tecnologia implementativa.

---

### Stima dell'area

L'area del circuito può essere stimata considerando l'occupazione dei componenti e dei collegamenti.

**Area delle porte logiche:**
- Ad ogni porta è possibile associare un costo
- Il costo della porta è funzione della tecnologia e del numero di ingressi per porta, se è nota la libreria (full-custom, dispositivi programmabili, …)

**Area dei collegamenti:**
- Non calcolabile se non a implementazione effettuata
- In generale, viene considerata proporzionale a quella delle porte

**Esempio:** libreria tecnologica full-custom con ciascuna porta AND/OR a due ingressi con lo stesso costo (+1). Circuito con ingressi a,b,c: due porte (+1 ciascuna) → una porta finale (+1) → out. **Costo = 3**

---

### Stima della latenza

La latenza di un circuito è dovuta al ritardo di propagazione del **percorso critico**, cioè del percorso più lungo che collega gli ingressi con l'uscita.

- **Ritardo di propagazione attraverso le porte logiche:** funzione di vari aspetti come la tecnologia implementativa e il fanout della porta
- **Ritardo di propagazione nelle interconnessioni:** valutabile solo a implementazione effettuata → viene quindi trascurato

**Esempio:** libreria full-custom con ciascuna porta AND/OR a due ingressi con ritardo di propagazione costante `t`. Ingressi a,b,c: porta AND (ritardo t) → porta OR (ritardo 2t totale) → out. **Latenza = 2t**

---

### Commento sulle diverse cifre di merito

Differenti cifre di merito implicano:
- Differenti complessità computazionali
- Differenti livelli di accuratezza nella stima del costo del circuito

Aumentare la complessità algoritmica per una stima migliore potrebbe essere assolutamente inutile:
- Le fasi successive della sintesi logica (come il mapping tecnologico) possono cambiare la struttura del circuito e, di conseguenza, il costo reale della realizzazione
- In media, due soluzioni che differiscono nel costo stimato del **10%-20%** sono da considerarsi equivalenti

---

### Cifre di merito per la sintesi combinatoria a due livelli

Nella sintesi combinatoria a due livelli l'obiettivo posto è minimizzare la **complessità** (o dimensione) del circuito.
- La dimensione è misurata in termini di numero di porte logiche necessarie per realizzare il circuito
- La dimensione è correlata con l'area occupata dal circuito finale

Le due cifre di merito comunemente utilizzate per stimare la dimensione del circuito sono:
- La **cardinalità**, cioè il numero di termini prodotto
- Il **numero di letterali**

---

### Rappresentazione fattorizzata

Le due cifre di merito sono applicabili soltanto sulle **rappresentazioni fattorizzate** della funzione logica.

La rappresentazione fattorizzata è un'espressione che può essere costituita da:
- Un letterale
- Una somma di forme fattorizzate
- Un prodotto di forme fattorizzate

La rappresentazione fattorizzata è una qualsiasi espressione algebrica con parentesi, con l'unico vincolo che l'operazione di negazione sia applicata **solo a singole variabili**.

**Esempi di rappresentazioni fattorizzate:**
- `a'b+(b+c)(a+b)`
- `abc'+a'b'd`

**Esempi di rappresentazioni NON fattorizzate:**
- `a'b+(b+c)(a+b)'`  *(negazione su gruppo di parentesi)*
- `abc'+(ab)'d`  *(negazione su gruppo di parentesi)*

Le forme SoP e PoS sono rappresentazioni fattorizzate.

---

### Cardinalità

La **cardinalità** stima quante porte AND e OR ad un numero arbitrario di ingressi sono necessarie per costruire il circuito.

La cardinalità conta quanti termini prodotto sono presenti in una equazione in forma SoP.
- Il numero di termini prodotto corrisponde al numero di porte AND
- Il numero di porte OR non varia tra le implementazioni (#OR = 1)
- I termini prodotto composti da un solo letterale non generano alcuna porta AND

```
#ANDOR = #termini – #termini con un solo letterale + 1
```

**Esempio 1:** `f = abc + a'b'c + c'd`

| Termine | Costo |
|---|---|
| abc | 1 |
| a'b'c | 1 |
| c'd | 1 |
| **Totale** | **3** |

```
#ANDOR = 3 - 0 + 1 = 4
```

**Esempio 2:** `f1 = bc'd' + a'b'd + a + cd`

| Termine | Costo |
|---|---|
| bc'd' | 1 |
| a'b'd | 1 |
| a | 1 |
| cd | 1 |
| **Totale** | **4** |

```
#ANDOR = 4 - 1 + 1 = 4    (il termine "a" ha un solo letterale)
```

---

### Numero di letterali

Il **numero di letterali** stima quante porte AND e OR a **2 ingressi** sono necessarie per realizzare il circuito.

Il numero di letterali conta quanti letterali sono presenti in una equazione in forma SoP.

```
#ANDOR2 = #letterali – 1
```

In una forma SoP, ogni termine prodotto a n letterali aggiunto alla soluzione contribuisce nell'implementazione con:
- **n – 1** porte AND a 2 ingressi per realizzare il termine prodotto
- **1** ingresso per la porta generica OR che genera la somma

Avendo in un'espressione logica **l** letterali suddivisi in **k** termini:
- Il numero di porte AND a due ingressi è pari a **l – k**
- Il numero di porte OR a due ingressi è pari a **k – 1**
- **Costo totale = l – 1**

**Esempio:** `f = abc + a'b'c + c'd`

| Termine | Costo (letterali) |
|---|---|
| abc | 3 |
| a'b'c | 3 |
| c'd | 2 |
| **Totale** | **8** |

```
#ANDOR2 = 8 - 1 = 7
```
-e 

---

# Reti Logiche — Metodo di Karnaugh
## Introduzione

### Introduzione al metodo di Karnaugh

- Il metodo di Karnaugh è un **metodo esatto** di sintesi combinatoria a due livelli
- È un metodo **grafico** basato sull'analisi di una tabella, detta **mappa di Karnaugh**
  - La sua applicazione è semplice per un numero di variabili fino a 4
  - Risulta complesso per un numero di variabili da 5 a 6
  - È praticamente inattuabile per un numero di variabili superiori a 6
- Il metodo adotta la **cardinalità** come cifra di merito
  - In caso di soluzione ottima non unica, si utilizza il **numero di letterali** come cifra secondaria

---

### Strategia di riduzione

Il metodo si basa sulla seguente regola di riduzione:

```
aZ + a'Z = (a+a')Z = Z
```
con Z termine prodotto ed a letterale.

**Esempio:** funzione f(a,b,c,d) con on-set(10, 14):
```
f(a,b,c,d) = abcd' + ab'cd' = acd'(b+b') = acd'
```

- La regola porta ad una riduzione della cardinalità e del numero di letterali
- La regola mantiene inalterato il numero dei livelli
  - Cioè, espressioni SoP rimangono tali
  - Al più, le espressioni possono banalizzarsi in semplici prodotti o costanti

**Strategia di riduzione — applicazione iterativa:**

La riduzione può essere applicata iterativamente sulle variabili.
- Il numero di mintermini coinvolto è sempre **2ⁿ** (2, 4, 8, …)
- L'esponente n è uguale al numero di variabili semplificate

**Esempio:** f(a,b,c,d) con on-set(12, 13, 14, 15):
```
f(a,b,c,d) = abc'd' + abc'd + abcd' + abcd
           = abc'(d'+d) + abc(d'+d) = abc' + abc
           = ab(c'+c) = ab
```

Si noti che l'ordine di scelta delle variabili è ininfluente:
```
f(a,b,c,d) = abc'd' + abc'd + abcd' + abcd
           = abd'(c+c') + abd(c'+c) = abd' + abd
           = ab(d'+d) = ab
```

---

### Implicanti

In una generica espressione SoP che realizza una data funzione booleana definiamo:
- **Implicante:** termine prodotto in cui compaiono i letterali corrispondenti ad un sottoinsieme delle variabili della funzione e che corrisponde ad un insieme di 1 della funzione
  - Un mintermine è un implicante in cui sono presenti tutte le variabili
- **Implicante primo:** implicante non ulteriormente riducibile con altri implicanti

Considerando f(a,b,c,d) con on-set(12, 13, 14, 15):
- `abc'd'`, `abc'` e `abd` sono esempi di implicanti
- `ab` è un esempio di implicante primo

L'obiettivo del metodo di Karnaugh è applicare la regola di riduzione fino ad ottenere soltanto **implicanti primi**.

---

### Distanza di Hamming per selezionare le coppie da ridurre

Un primo problema è definire un metodo sistematico per selezionare le coppie di implicanti da ridurre.

Due implicanti costituiscono una coppia riducibile se:
- Sono composti dalle stesse variabili
- La **distanza di Hamming** delle configurazioni binarie relative ai due implicanti è pari a 1

**Esempio:** `abc` e `ab'c` sono costituiti dalle stesse variabili e le due relative configurazioni binarie **111** e **101** sono a distanza di Hamming 1, quindi possono essere ridotti.

**Distanza di Hamming:** numero di bit che cambia nel passare da una configurazione binaria ad un'altra.
- Esempio: distanza di Hamming tra `01001` e `10101` è **3**

---

### Replicazione degli implicanti coinvolti in più riduzioni

In alcuni casi lo stesso implicante potrebbe esser coinvolto in più raggruppamenti.

**Esempio:** f(a,b) con on-set(1, 2, 3):
```
f(a,b) = a'b + ab + ab' =    (raggruppando in due modi diversi)
       = b + ab'
       oppure
       = a'b + a
```
Nessuno dei due risultati è minimo!

Applicando la proprietà di idempotenza (`a = a+a`) si può replicare l'implicante ed utilizzarlo in entrambe le riduzioni:
```
f(a,b) = a'b + ab + ab + ab' = b + a
```

---

### Selezione degli implicanti primi necessari

Alle volte non tutti gli implicanti primi sono strettamente necessari.

**Esempio:** f(a,b,c) con on-set(0, 1, 5, 7):
```
f(a,b,c) = a'b'c' + a'b'c + ab'c + abc = a'b' + b'c + ac
```
- `a'b'` copre i mintermini 0 e 1
- `b'c` copre i mintermini 1 e 5
- `ac` copre i mintermini 5 e 7

`a'b'` e `ac` generano tutti gli 1 della funzione, quindi `b'c` **non è necessario**.

**Soluzione ottima** (rispetto alla cardinalità): `f(a,b,c) = a'b' + ac`

---

### Problemi nell'applicazione della strategia individuata

- Come rendiamo sistematica la scelta delle coppie di termini prodotto (o più in generale gli insiemi di 2ⁿ mintermini) da ridurre? (E quindi i mintermini da replicare?)
- Come stabiliamo se non è possibile più applicare alcuna riduzione? (Cioè, abbiamo individuato tutti gli implicanti primi?)
- Come stabiliamo quali sono gli implicanti primi necessari per costruire la soluzione? (Ed inoltre come scegliamo quali implicanti primi selezionare se sono possibili più scelte?)

---

# Reti Logiche — Metodo di Karnaugh
## Costruzione della mappa di Karnaugh

### Introduzione

Il metodo di Karnaugh sposta il problema della sintesi a due livelli dal piano algebrico al **piano geometrico e topologico**.
- Una mappa di Karnaugh è una rappresentazione di una funzione booleana che permette di evidenziare le coppie (o i gruppi) di mintermini riducibili

Si tratta di un metodo grafico che permette di rispondere sistematicamente alle domande:
- Come si individuano gli implicanti primi?
- Come si selezionano gli implicanti primi necessari per costruire la soluzione?

---

### Rappresentazione cartesiana di una funzione

Una funzione booleana con n variabili può essere associata ad una rappresentazione cartesiana in uno spazio a n dimensioni, chiamata **n-cubo**.
- Ogni asse rappresenta una variabile → 2 possibili valori
- Ogni punto dello spazio cartesiano rappresenta il valore della funzione per uno specifico elemento del dominio

**Esempio:** f(a,b,c) = on-set(1, 4, 5, 6, 7)

| a | b | c | f(a,b,c) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

*(Rappresentazione grafica: cubo 3D con vertici etichettati 000, 001, 010, 011, 100, 101, 110, 111 sugli assi a, b, c; ogni vertice colorato secondo il valore della funzione: 1 = pieno, 0 = vuoto)*

Ciascun n-cubo può esser ottenuto proiettando su un nuovo asse un (n-1)-cubo:

- **1-cubo** (1 variabile): due punti, 0 — 1
- **2-cubo** (2 variabili): quadrato con vertici 00, 01, 10, 11
- **3-cubo** (3 variabili): cubo con vertici 000, 001, 010, 011, 100, 101, 110, 111

Più complesso rappresentare graficamente n-cubi con più di 3 variabili.

---

### Rappresentazione cartesiana di una funzione (adiacenze)

Due punti che sono connessi con un segmento sono a **distanza di Hamming 1**. Quindi risulta facile individuare le coppie (o gli insiemi) di mintermini su cui si può applicare la regola di riduzione.

Un implicante è individuato come **n-cubo** composto da punti con valore pari a 1.

**Esempio:** f(a,b,c) = on-set(1, 4, 5, 6, 7) — sul cubo 3D:
- Implicante che raccoglie 2 mintermini: `ab'c'` e `abc'` (spigolo del cubo)
- Implicante primo che raccoglie 2 mintermini: `ab'c` e `a'b'c` (applicazione della proprietà di idempotenza)
- Implicante primo che raccoglie 4 mintermini: `ab'c'`, `abc'`, `ab'c` e `abc` (l'intera faccia del cubo dove a=1)

---

### Mappa di Karnaugh

La rappresentazione grafica in uno spazio a n dimensioni non è maneggevole già per 3 dimensioni. E le 4 variabili che dovevano essere facilmente risolvibili?

**Soluzione:** si passa allo sviluppo dello n-cubo nel piano:
- Si sovrappone al cubo con 2ⁿ vertici una griglia con 2ⁿ caselle chiamata **mappa di Karnaugh**
- Ogni variabile della funzione è associata o alle righe o alle colonne
- L'insieme delle variabili associate alle righe (e alle colonne) viene usato per definire le coordinate di ciascuna cella
- Ciascuna cella contiene il valore della funzione (0 o 1) quando le variabili assumono i valori corrispondenti alle coordinate della cella

---

### Mappa di Karnaugh con 2 variabili

La mappa di Karnaugh può essere direttamente sovrapposta al 2-cubo.

**Esempio:** f(a,b) = on-set(1, 3)

Sviluppo dal 2-cubo (vertici 00,01,10,11) alla mappa piana con coordinate a (righe: 0,1) e b (colonne: 0,1):

| a\b | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0 | 1 |

(Stessa cosa vale per un 1-cubo)

---

### Mappa di Karnaugh con 3 variabili

Lo sviluppo nel piano di un 3-cubo implica un "taglio" del cubo. Il taglio deve mantenere intatta l'adiacenza fra i vertici.
- Si sceglie un ordinamento delle coordinate sulle righe e sulle colonne che mantiene la distanza di Hamming 1 tra celle adiacenti
- Si usano due variabili per definire le coordinate delle colonne (o delle righe)

**Esempio:** f(a,b,c) = on-set(1, 4, 5, 6, 7)

| a\bc | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

> La prima e l'ultima colonna sono adiacenti (codice Gray: 00, 01, 11, 10)

---

### Mappa di Karnaugh con 4 variabili

Lo sviluppo nel piano di un 4-cubo implica **due tagli** del cubo. Si usano due variabili per definire le coordinate delle colonne e due per quelle delle righe.

**Esempio:** f(a,b,c,d) = on-set(0, 1, 4, 5, 6, 7, 8, 10, 14, 15)

| ab\cd | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 1 | 0 | 0 |
| 01 | 1 | 1 | 1 | 1 |
| 11 | 0 | 0 | 1 | 1 |
| 10 | 1 | 0 | 0 | 1 |

- La prima e l'ultima colonna sono adiacenti
- La prima e l'ultima riga sono adiacenti

Lo sviluppo di un 5-cubo o di un 6-cubo richiede più tabelle impilate. Lo sviluppo di un cubo con numero maggiore di dimensioni è impraticabile.

---

# Reti Logiche — Metodo di Karnaugh
## Identificazione degli implicanti e calcolo della copertura

### Introduzione al metodo di Karnaugh

È composto da due fasi:
1. **Espansione** — Ricerca degli implicanti primi della funzione
2. **Copertura** — Ricerca della copertura ottima per la funzione

---

### Individuazione degli implicanti

Un implicante è rappresentato come un raggruppamento di **2ⁿ mintermini adiacenti**.

**Esempio:** f(a,b,c,d) = on-set(0, 1, 4, 5, 6, 7, 8, 10, 14, 15)

| ab\cd | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 1 | 0 | 0 |
| 01 | 1 | 1 | 1 | 1 |
| 11 | 0 | 0 | 1 | 1 |
| 10 | 1 | 0 | 0 | 1 |

- Raccoglimento di 2 mintermini: es. celle (00,00)-(00,01)
- Raccoglimento di 4 mintermini: es. riga 01 intera
- ⚠️ Un raccoglimento di 3 celle **NON** è un raggruppamento valido (3 non è potenza di 2!)

*Ce ne sono altri?*

---

### Individuazione degli implicanti primi

Un implicante è **primo** se il raggruppamento è della dimensione massima possibile, cioè non è ulteriormente espandibile.
- Questo procedimento è chiamato **espansione** poiché consiste nell'espandere ciascun raggruppamento fino alla sua dimensione massima

Un implicante primo è detto **essenziale** quando copre almeno un mintermine non coperto da nessun altro implicante primo.

```
{Implicanti} ⊂ {Implicanti primi} ⊂ {Implicanti primi essenziali}
```

*(sulla stessa mappa dell'esempio precedente si evidenziano gli implicanti primi e, tra essi, quelli essenziali)*

---

### Calcolo del termine prodotto di un implicante

Il termine prodotto corrispondente ad un implicante che copre 2ⁿ mintermini è ottenuto:
- Identificando le **N–n** variabili che non cambiano valore tra i mintermini raccolti (con N numero di variabili della funzione)
- Per ciascuna di queste variabili, se il valore che assume costantemente è:
  - **1** → la variabile è aggiunta al termine prodotto in forma naturale
  - **0** → la variabile è aggiunta al termine prodotto in forma negata

**Esempio:** sulla mappa con ab\cd, un raggruppamento dove `a` cambia, `b` non cambia (=1), `c` non cambia (=1), `d` cambia → **termine prodotto: `bc`**

---

### Svolgimento della fase di espansione

La fase di espansione consiste nell'individuazione visiva di tutti gli implicanti primi e primi essenziali. Per ogni implicante individuato si calcola il relativo termine prodotto.

**Esempio (completo):** f(a,b,c,d) = on-set(0, 1, 4, 5, 6, 7, 8, 10, 14, 15)

| ab\cd | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 1 | 0 | 0 |
| 01 | 1 | 1 | 1 | 1 |
| 11 | 0 | 0 | 1 | 1 |
| 10 | 1 | 0 | 0 | 1 |

**Implicanti primi essenziali:**
- A = `a'c'`
- B = `bc`

**Implicanti primi (non essenziali):**
- C = `b'c'd'`
- D = `a'b`
- E = `acd'`
- F = `ab'd'`

---

### Introduzione al metodo di Karnaugh (fase 2)

È composto da due fasi:
1. Espansione — Ricerca degli implicanti primi della funzione
2. **Copertura** — Ricerca della copertura ottima per la funzione

---

### Obiettivo della fase di copertura

Lo scopo della fase di copertura è identificare un'espressione SoP composta da un sottoinsieme degli implicanti primi tale per cui:
- Tutti i mintermini della funzione siano coperti
- Il numero di implicanti selezionati sia minimo
- Se ci sono più soluzioni minime con stesso numero di implicanti, si selezioni la soluzione con il minor numero di letterali

**Teorema:** data una funzione logica, esiste sicuramente una forma SoP costituita soltanto da implicanti primi che è minima rispetto alla cardinalità.

---

### Calcolo della copertura

- Si selezionano tutti gli **implicanti primi essenziali**
- Si eliminano tutti gli implicanti **completamente ridondanti**, cioè quelli che sono coperti da quelli essenziali

**Esempio** (continua da sopra): f(a,b,c,d) = on-set(0, 1, 4, 5, 6, 7, 8, 10, 14, 15)

- A = `a'c'` ← **selezionato** (essenziale)
- B = `bc` ← **selezionato** (essenziale)
- C = `b'c'd'`
- D = `a'b` ← **completamente ridondante**
- E = `acd'`
- F = `ab'd'`

---

### Calcolo della copertura (implicanti residui)

Si seleziona il numero minore degli implicanti primi rimasti per coprire tutti gli 1.
- A parità di numero di implicanti, si procede minimizzando il numero di letterali
- La scelta viene fatta basandosi sulla pura osservazione della mappa

Gli implicanti primi residui sono detti **parzialmente ridondanti**.

> Una soluzione ottenuta da soli implicanti primi essenziali è unica.

**Esempio** (mintermini residui da coprire dopo A e B): implicanti primi:
- C = `b'c'd'` ← parzialmente ridondante
- E = `acd'` ← parzialmente ridondante
- F = `ab'd'` ← **selezionato**

**Soluzione:** `f = a'c' + bc + ab'd'`
**Costo:** 3 implicanti, 7 letterali

---

### Funzioni parzialmente specificate (presenza dei don't care)

Gestione dei don't care nel metodo di Karnaugh:
- Nella **fase di espansione** i don't care vengono considerati come se fossero degli **1** per massimizzare la dimensione degli implicanti primi
- Nella **fase di copertura** i don't care vengono coperti soltanto se un implicante primo che li copre è scelto per un qualche altro mintermine
- Raggruppamenti che coprono soltanto don't care **non sono implicanti**

**Esempio:** f(a,b,c,d) = on-set(11, 14) dc-set(0, 1, 4, 5, 15)

| ab\cd | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | - | - | 0 | 0 |
| 01 | - | - | 0 | 0 |
| 11 | 0 | 0 | - | 1 |
| 10 | 0 | 0 | 1 | 0 |

**Implicanti primi essenziali:**
- A = `abc`
- B = `acd`

**Non implicanti:** `a'c'` (raggruppamento che copre solo don't care)

**Soluzione:** `f = abc + acd`
**Costo:** 2 implicanti, 6 letterali

---

### Tabelle cicliche

In alcuni casi i criteri di essenzialità e ridondanza non permettono di individuare la soluzione. La mappa è detta **ciclica**! In tale caso si procede con una scelta in modo arbitrario.

**Esempio:** f(a,b,c,d) = on-set(0, 2, 4, 5, 10, 11, 13, 15)

| ab\cd | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 0 | 0 | 1 |
| 01 | 1 | 1 | 0 | 0 |
| 11 | 0 | 1 | 1 | 0 |
| 10 | 0 | 0 | 1 | 1 |

Due soluzioni equivalenti possibili:
```
f = a'c'd' + bc'd + acd + b'cd'
```
oppure
```
f = a'b'd' + a'bc' + abd + ab'c
```

---

### Mappe con più di 4 variabili

Una mappa con **5 variabili** richiede una rappresentazione su **2 tabelle distinte** «impilate» una sull'altra (una per a=0, una per a=1).

**Esempio:** f(a,b,c,d,e) = on-set(0, 1, 2, 4, 5, 6, 18, 22, 28, 29)

**a=0:**
| bc\de | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 1 | 0 | 1 |
| 01 | 1 | 1 | 0 | 1 |
| 11 | 0 | 0 | 0 | 0 |
| 10 | 0 | 0 | 0 | 0 |

**a=1:**
| bc\de | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 0 | 0 | 0 | 1 |
| 01 | 0 | 0 | 0 | 1 |
| 11 | 1 | 1 | 0 | 0 |
| 10 | 0 | 0 | 0 | 0 |

**Implicanti primi essenziali:**
- A = `a'b'd'`
- B = `abcd'`
- C = `b'de'`

**Soluzione:** `f = a'b'd' + abcd' + b'de'`

Si procede in modo simile nel caso di funzioni con 6 variabili utilizzando **4 mappe**.
-e 

---

# Reti Logiche — Reti combinatorie
## Cifre di merito

> **Nota:** questa prima parte (pagine 1-18) ripropone in modo pressoché identico i contenuti sulle "Cifre di merito" già presenti in `02_Reti_Combinatorie.pdf` (caratteristiche extra-funzionali, stima area/latenza, cardinalità, numero di letterali). Di seguito il riepilogo sintetico; per il dettaglio completo con tutti gli esempi vedere il file `02_Reti_Combinatorie.md`.

### Caratteristiche extra-funzionali di un circuito

- Soddisfare i requisiti funzionali della specifica
- Avere buone caratteristiche extra-funzionali: **Area** (dimensione del circuito), **Prestazioni** (latenza), **Altri parametri** (consumo di potenza, …)

### Valutazione e stima delle caratteristiche extra-funzionali

- L'unica valutazione esatta è determinabile solo a seguito della fase di sintesi e della realizzazione circuitale finale → approccio impraticabile (troppo complesso, costoso, lungo). *"Devo andare a valle per prendere delle decisioni a monte!"*
- Si stimano quindi le caratteristiche extra-funzionali al più alto livello di astrazione possibile e con basso costo computazionale → **cifre di merito** indipendenti dalla tecnologia implementativa

### Stima dell'area

- Area delle porte logiche: costo associato per porta, funzione di tecnologia e numero di ingressi
- Area dei collegamenti: non calcolabile se non a implementazione effettuata, considerata proporzionale a quella delle porte
- **Esempio:** porta AND/OR a 2 ingressi con costo unitario (+1) → circuito con 3 porte → **Costo = 3**

### Stima della latenza

- Dovuta al ritardo di propagazione del percorso critico
- Ritardo nelle porte: funzione di tecnologia e fanout; ritardo nelle interconnessioni: trascurato
- **Esempio:** porta AND/OR a 2 ingressi con ritardo costante `t` → **Latenza = 2t**

### Commento sulle diverse cifre di merito

- Differenti cifre di merito → differenti complessità computazionali e differenti livelli di accuratezza
- In media, due soluzioni che differiscono nel costo stimato del **10%-20%** sono equivalenti

### Cifre di merito per la sintesi combinatoria a due livelli

Obiettivo: minimizzare la complessità/dimensione del circuito. Due cifre di merito:
- **Cardinalità:** numero di termini prodotto (forma SoP) o termini somma (forma PoS)
- **Numero di letterali** della forma fattorizzata

### Rappresentazione fattorizzata

Espressione costituita da un letterale, una somma di forme fattorizzate, o un prodotto di forme fattorizzate (negazione solo su singole variabili).
- **Fattorizzate:** `a'b+(b+c)(a+b)`, `abc'+a'b'd`
- **Non fattorizzate:** `a'b+(b+c)(a+b)'`, `abc'+(ab)'d`

### Cardinalità

```
#ANDOR = #termini – #termini con un solo letterale + 1
```

**Esempio 1:** `f = abc + a'b'c + c'd` → 3 termini, costo ciascuno 1, totale 3. `#ANDOR = 3 - 0 + 1 = 4`

**Esempio 2:** `f1 = bc'd' + a'b'd + a + cd` → termini: bc'd'(1), a'b'd(1), a(0 — un solo letterale), cd(1), totale 3. `#ANDOR = 4 - 1 + 1 = 4`

### Numero di letterali

```
#ANDOR2 = #letterali – 1
```
Con **l** letterali in **k** termini: porte AND a 2 ingressi = l–k; porte OR a 2 ingressi = k–1; **Costo totale = l–1**

**Esempio:** `f = abc + a'b'c + c'd` → letterali: 3+3+2 = 8 totale. `#ANDOR2 = 8 - 1 = 7`

---

# Reti Logiche — Metodo di Quine-McCluskey per singola funzione
## Espansione

### Introduzione al metodo di Quine-McCluskey

- È un **metodo esatto** di minimizzazione che lavora su **tabelle**
  - Concettualmente simile al metodo delle mappe di Karnaugh
  - È più **sistematico**, quindi facile da tradurre in un algoritmo
  - Il numero delle variabili in ingresso trattate è teoricamente illimitato, ma:
    - L'individuazione degli implicanti primi e della copertura ottima ha complessità **esponenziale**
    - Il metodo è computazionalmente applicabile con meno di una decina di variabili
  - Consente di utilizzare diverse funzioni di costo purché **additive**
  - Facile da estendere al caso di funzioni a più di una uscita

È composto da due fasi:
1. **Espansione** — Ricerca degli implicanti primi della funzione
2. **Copertura** — Ricerca della copertura ottima per la funzione

---

### Costruzione della tabella iniziale

- Si suddividono i mintermini della funzione (implicanti di partenza) in base al **numero di 1** che compaiono nella rappresentazione binaria
- Si riportano tutti i gruppi in una tabella in ordine crescente rispetto al numero di 1 nella rappresentazione binaria
- Per ciascun mintermine si riporta in tre colonne: **etichetta** (valore decimale), **rappresentazione binaria**, **marcatura** (inizialmente vuota)

**Esempio:** `f(a,b,c,d) = on-set(0, 9, 11, 13, 15)`

| Etichetta | Binario | Marcatura |
|---|---|---|
| 0 | 0000 | |
| 9 | 1001 | |
| 11 | 1011 | |
| 13 | 1101 | |
| 15 | 1111 | |

*(raggruppati per numero di 1: gruppo con zero 1 → {0}; gruppo con tre 1 → {9,11,13}; gruppo con quattro 1 → {15})*

---

### Generazione di nuovi implicanti

Si formano tutte le coppie di mintermini appartenenti a **due gruppi adiacenti** (numero di 1 che differisce di 1). Si applica, se possibile, su ciascuna coppia la regola di riduzione:

```
aZ + a'Z = (a+a')Z = Z
```

Il letterale eliminato è indicato nella rappresentazione binaria del nuovo implicante con un **don't care (-)**.

Continuando l'esempio:
- 0 (0000) vs 9 (1001): nessuna riduzione (differiscono di 2 letterali)
- 9 (1001) vs 11 (1011): riduzione → `10-1`
- 9 (1001) vs 13 (1101): riduzione → `1-01`
- 11 (1011) vs 15 (1111): riduzione → `1-11`
- 13 (1101) vs 15 (1111): riduzione → `11-1`

**Note:**
- Il confronto tra mintermini di gruppi adiacenti permette di identificare tutte le coppie a distanza di Hamming 1
  - Coppie di mintermini appartenenti a gruppi non adiacenti sono sicuramente a distanza di Hamming maggiore di 1 → nessuna riduzione!
- I mintermini coinvolti in più di una riduzione sono implicitamente replicati in base alla proprietà dell'idempotenza: `a = a + a`

---

### Marcatura delle coppie semplificate

Tutti i mintermini delle coppie che hanno portato alla generazione di un nuovo implicante vengono **marcati** (✓). Tali mintermini non sono certamente primi perché contenuti nel nuovo implicante generato → non vanno più considerati.

| Etichetta | Binario | Marcatura |
|---|---|---|
| 0 | 0000 | |
| 9 | 1001 | ✓ |
| 11 | 1011 | ✓ |
| 13 | 1101 | ✓ |
| 15 | 1111 | ✓ |

---

### Costruzione della nuova tabella

Ad ogni nuovo implicante viene assegnata come etichetta l'insieme di tutti i mintermini che hanno contribuito alla sua generazione (unione delle etichette dei due mintermini della coppia generatrice). Gli implicanti ricavati vengono organizzati in una nuova tabella come quella iniziale.

| Etichetta | Binario |
|---|---|
| 9,11 | 10-1 |
| 9,13 | 1-01 |
| 11,15 | 1-11 |
| 13,15 | 11-1 |

---

### Generazione di nuovi implicanti (secondo livello)

Si procede nella generazione di nuovi implicanti come mostrato prima. Ora, perché due implicanti ne generino uno nuovo, è necessario che:
- Abbiano il valore don't care per lo **stesso letterale**
- La restante parte della configurazione binaria sia a **distanza di Hamming 1**

- `9,11 (10-1)` vs `13,15 (11-1)`: nessuna riduzione (don't care in posizioni differenti)
- `9,13 (1-01)` vs `11,15 (1-11)`: riduzione → `1--1`

**Note:**
- Non è un caso che nella seconda tabella si trovi lo stesso implicante due volte (`1--1` ottenuto sia da 9,13+11,15 che, equivalentemente, da altre coppie)
- L'implicante trovato più volte viene inserito **una sola volta** nella nuova tabella

*(La stessa espansione può essere mostrata con le mappe di Karnaugh sulla stessa funzione)*

---

### Terminazione della fase di espansione

La fase di espansione termina quando da una tabella **non si genera alcun nuovo implicante**. Gli implicanti **non marcati** sono gli implicanti primi per la funzione in esame.

**Esempio completo:** `f(a,b,c,d) = on-set(0, 9, 11, 13, 15)`

- 0 (0000) → **P1** (non marcato, implicante primo)
- 9,11 (10-1) ✓, 9,13 (1-01) ✓, 11,15 (1-11) ✓, 13,15 (11-1) ✓ → tutti marcati
- 9,11,13,15 (1--1) → **P2** (non marcato, implicante primo)

**Lista degli implicanti primi:**
- P1 = `a'b'c'd'`
- P2 = `ad`

---

### Fase di espansione — Algoritmo

1. Costruzione della tabella iniziale contenente i mintermini
2. Confronto esaustivo di tutte le coppie di implicanti della tabella
3. Riduzione di tutte quelle coppie che hanno un solo letterale differente
4. Marcatura degli implicanti coinvolti in una riduzione
5. Creazione di una nuova tabella con i nuovi implicanti ottenuti
6. La tabella è vuota?
   - SI: vai al passo 7
   - NO: vai al passo 2
7. Identificazione di tutti gli implicanti non marcati (→ **implicanti primi!**)

---

### Gestione dei don't care

- **All'inizio** della fase di espansione: gli eventuali don't care della funzione si considerano come se fossero dei mintermini, quindi vengono inseriti nella tabella iniziale
- **Al termine** della fase di espansione: se una riga non marcata della tabella ha un'etichetta costituita da **soli don't care**, questa **non è** un implicante primo della funzione

**Esempio:** `f(a,b,c,d) = on-set(9, 14) dc-set(7, 13, 15)`

| Etichetta | Binario | Marcatura |
|---|---|---|
| 9 | 1001 | ✓ |
| 7 | 0111 | ✓ |
| 13 | 1101 | ✓ |
| 14 | 1110 | ✓ |
| 15 | 1111 | ✓ |

Nuova tabella:
- 9,13 (1-01) → **P1** (non marcato)
- 7,15 (-111) → riga composta di soli DC (7 e 15 sono entrambi don't care) → **scartata, non è implicante primo**
- 13,15 (11-1) → riga composta di soli DC → **scartata**
- 14,15 (111-) → **P2** (non marcato)

**Lista degli implicanti primi:**
- P1 = `ac'd`
- P2 = `abc`

---

### Esercizio

`f(a, b, c, d) = ON(0,2,12,13) DC(4,5)`

---

# Reti Logiche — Metodo di Quine-McCluskey per singola funzione
## Copertura

### Costruzione della tabella di copertura

Si costruisce una tabella di copertura dove:
- Ciascuna **riga** rappresenta un implicante primo individuato durante l'espansione
- Ciascuna **colonna** rappresenta un **mintermine** della funzione (i don't care non vanno considerati!)

La tabella di copertura è una matrice binaria: ciascuna cella contiene **1 o X** se l'implicante primo copre il mintermine, **0 o niente** altrimenti.

**Esempio:** `f(a,b,c,d) = on-set(0, 1, 6, 7, 8, 11, 13) dc-set(4, 5, 9, 10, 15)`

Implicanti primi individuati:
- P0(0,1,8,9) = `b'c'`
- P1(0,1,4,5) = `a'c'`
- P2(1,5,9,13) = `c'd`
- P3(8,9,10,11) = `ab'`
- P4(4,5,6,7) = `a'b`
- P5(5,7,13,15) = `bd`
- P6(9,11,13,15) = `ad`

| | 0 | 1 | 6 | 7 | 8 | 11 | 13 |
|---|---|---|---|---|---|---|---|
| P0 | x | x | | | x | | |
| P1 | x | x | | | | | |
| P2 | | x | | | | | x |
| P3 | | | | | x | x | |
| P4 | | | x | x | | | |
| P5 | | | | x | | | x |
| P6 | | | | | | x | x |

---

### Costruzione della tabella di copertura — colonna dei costi

Si aggiunge un'ultima colonna a destra per riportare il costo di ciascun implicante in base alla cifra di merito considerata:
- **Cardinalità:** ciascun implicante costa 1 (può essere omesso)
- **Letterali:** ciascun implicante costa il numero di letterali che lo compone

| | 0 | 1 | 6 | 7 | 8 | 11 | 13 | C (cardinalità) | C (letterali) |
|---|---|---|---|---|---|---|---|---|---|
| P0 | x | x | | | x | | | 1 | 2 |
| P1 | x | x | | | | | | 1 | 2 |
| P2 | | x | | | | | x | 1 | 2 |
| P3 | | | | | x | x | | 1 | 2 |
| P4 | | | x | x | | | | 1 | 2 |
| P5 | | | | x | | | x | 1 | 2 |
| P6 | | | | | | x | x | 1 | 2 |

---

### Strategia risolutiva

Il problema della copertura è **intrattabile (NP completo)**. Le relazioni tra gli implicanti primi e mintermini permettono la semplificazione della tabella di copertura:

- **Criterio di essenzialità**
  - Criterio di scelta: identifica implicanti necessari per la copertura
  - Criterio di semplificazione: toglie dalla tabella i mintermini già coperti
- **Criteri di dominanza** (di sola semplificazione: eliminano implicanti e mintermini non necessari per il calcolo della copertura ottima)
  - Dominanza di riga (dipende dalla funzione costo)
  - Dominanza di colonna

Una volta applicati i criteri è necessario svolgere una ricerca esaustiva per completare la copertura.

---

### Criterio di essenzialità

Se una colonna contiene **una sola X**, l'implicante primo è **essenziale** (riga essenziale).

**Semplificazione:**
- La riga essenziale e le colonne da essa coperte vengono eliminate dalla tabella
- L'implicante primo viene aggiunto all'insieme di copertura
- Tutte le righe non contenenti più alcuna X vengono eliminate

Nell'esempio: la colonna "6" ha una sola X (P4) → P4 è essenziale.

Tabella prima:
| | 0 | 1 | 6 | 7 | 8 | 11 | 13 |
|---|---|---|---|---|---|---|---|
| P0 | x | x | | | x | | |
| P1 | x | x | | | | | |
| P2 | | x | | | | | x |
| P3 | | | | | x | x | |
| P4 | | | x | x | | | |
| P5 | | | | x | | | x |
| P6 | | | | | | x | x |

Tabella dopo (rimossi P4, colonne 6,7; ma P4 copriva anche 6,7):
| | 0 | 1 | 8 | 11 | 13 |
|---|---|---|---|---|---|
| P0 | x | x | x | | |
| P1 | x | x | | | |
| P2 | | x | | | x |
| P3 | | | x | x | |
| P5 | | | | | x |
| P6 | | | | x | x |

Insieme di copertura: **{P4}**

---

### Criterio di dominanza di riga

Un implicante Pi **domina** un implicante Pj quando:
- Pi copre almeno tutti i mintermini coperti da Pj
- Il costo di Pi non è maggiore di quello di Pj

**Semplificazione:** la riga corrispondente a Pj viene eliminata.

Esempio: P0 copre {0,1,8} mentre P1 copre {0,1} — P0 domina P1 (stesso costo, copre di più) → si elimina P1.

Tabella prima:
| | 0 | 1 | 8 | 11 | 13 |
|---|---|---|---|---|---|
| P0 | x | x | x | | |
| P1 | x | x | | | |
| P2 | | x | | | x |
| P3 | | | x | x | |
| P5 | | | | | x |
| P6 | | | | x | x |

Tabella dopo (eliminata riga P1):
| | 0 | 1 | 8 | 11 | 13 |
|---|---|---|---|---|---|
| P0 | x | x | x | | |
| P2 | | x | | | x |
| P3 | | | x | x | |
| P5 | | | | | x |
| P6 | | | | x | x |

Insieme di copertura: **{P4}**

**Estrazioni indotte:** l'eliminazione di una riga può generare dei nuovi implicanti essenziali. Le righe ad essi associate vengono chiamate **righe essenziali secondarie** (implicanti primi essenziali secondari).

Dopo la dominanza, la colonna "0" ha solo P0 → **P0 diventa essenziale secondario**.

Tabella dopo l'aggiunta di P0 (rimosse colonne 0,1,8):
| | 11 | 13 |
|---|---|---|
| P2 | | x |
| P3 | x | |
| P5 | | x |
| P6 | x | x |

Insieme di copertura: **{P0, P4}**

---

### Criterio di dominanza di colonna

Un mintermine mi **domina** un mintermine mj quando ogni implicante che copre mi copre anche mj (mj è coperto da tutti gli implicanti di mi ed eventualmente da qualcuno in più).

**Semplificazione:** mj è eliminato dalla tabella.

Esempio (sulla tabella con colonne 0,1,8,11,13): la colonna "1" è dominata dalla colonna "0" (chi copre 0 copre anche... in questo contesto la colonna dominata viene eliminata). Risultato:

| | 0 | 8 | 11 | 13 |
|---|---|---|---|---|
| P0 | x | x | | |
| P1 | x | | | |
| P2 | | | | x |
| P3 | | x | x | |
| P5 | | | | x |
| P6 | | | x | x |

Insieme di copertura: **{P4}**

---

### Applicazione dei criteri

I tre criteri si applicano iterativamente finché si possono ancora eliminare righe o colonne. Una volta terminato si ottiene:
- Una **tabella vuota** → è stato determinato l'insieme di copertura
- Una **tabella ciclica** (non più semplificabile) → si applica un algoritmo di ricerca (come il **branch & bound**)

Continuando l'esempio, dopo {P0, P4}, resta da coprire {11,13}:

| | 11 | 13 |
|---|---|---|
| P2 | | x |
| P3 | x | |
| P5 | | x |
| P6 | x | x |

P6 copre entrambi (11 e 13) → essenziale → **Insieme di copertura finale: {P0, P4, P6}**

```
f(a,b,c,d) = b'c' + a'b + ad
```
**Costo:** 3 implicanti, 6 letterali

---

### Fase di copertura — Algoritmo

1. Costruzione della tabella di copertura
2. Applicazione del criterio di essenzialità
3. Applicazione del criterio di dominanza di riga
4. Applicazione del criterio di dominanza di colonna
5. I tre criteri hanno portato alla modifica della tabella?
   - SI: vai al passo 2
   - NO: vai al passo 6
6. La tabella è vuota?
   - SI: FINE
   - NO: vai al passo 7
7. Esecuzione dell'algoritmo di ricerca (**branch & bound**)

---

# Reti Logiche — Metodo di Quine-McCluskey per singola funzione
## Branch & bound

### Tabella ciclica

In alcuni casi la tabella non può essere ulteriormente semplificata mediante i criteri di essenzialità e dominanza → la tabella ottenuta si dice **ciclica**. Il calcolo della copertura richiede l'adozione di ulteriori metodi di ricerca (qui: **branch & bound**).

**Esempio:** `f(a,b,c,d) = on-set(1, 2, 7, 9, 11) dc-set(0, 2, 6, 8, 13, 15)`

Implicanti primi:
- P0(0,1,2,3) = `a'b'`
- P1(2,3,6,7) = `a'c`
- P2(0,1,8,9) = `b'c'`
- P3(3,7,11,15) = `cd`
- P4(9,11,13,15) = `ad`

| | 1 | 2 | 7 | 9 | 11 |
|---|---|---|---|---|---|
| P0 | x | x | | | |
| P1 | | x | x | | |
| P2 | x | | | x | |
| P3 | | | x | | x |
| P4 | | | | x | x |

---

### Branch & bound

Il **branch & bound** è un metodo di ottimizzazione combinatoria:
- Identifica la configurazione ottima per un numero finito di variabili discrete in base ad un criterio di valutazione prefissato
- Si basa su un'**enumerazione implicita** di tutte le soluzioni per individuare quella a costo minimo
- L'enumerazione si esegue appoggiandosi ad un **albero di scelte**

Nel problema del calcolo della copertura:
- Ciascun implicante rappresenta una variabile binaria (selezionato/non selezionato)
- La funzione di costo (letterali o cardinalità) rappresenta un criterio di valutazione

---

### Branch & bound: un esempio

Partendo dalla radice dell'albero, si seleziona un implicante nell'ordine adottato e lo si aggiunge alla copertura. La scelta porta alla creazione di un nuovo ramo dell'albero (**branching**). Il nuovo ramo indica la copertura parziale e il relativo costo.

- Nodo radice → si sceglie P0 → ramo `{P0}` costo 1

Si procede con la selezione dell'implicante successivo procedendo **in profondità** (depth-first search):
```
{P0} costo 1
  → {P0,P1} costo 2
    → {P0,P1,P2} costo 3
      → {P0,P1,P2,P3} costo 4
```

Quando il ramo corrente rappresenta una **copertura completa** della funzione, si ottiene la prima soluzione di riferimento (**bound**):
```
BOUND = {P0,P1,P2,P3} costo 4
```

Se non si può andare avanti si risale ad un livello (**backtracking**). Se per il ramo corrente l'aggiunta di un nuovo implicante porta ad un costo uguale o superiore al bound, o se sono finiti gli implicanti ma non si è raggiunta una copertura completa, si taglia il ramo (**pruning**):
```
{P0,P1,P3} costo 3 → esplorato, confrontato col bound
BOUND rimane {P0,P1,P2,P3} costo 4 finché non si trova di meglio
```

Se si raggiunge una soluzione a costo minore si **aggiorna il bound** con il nuovo ramo. Il procedimento termina quando non ci sono più rami da generare.

Albero di ricerca completo (schematico):
```
radice
├── {P0} costo1
│   ├── {P0,P1} costo2
│   │   ├── {P0,P1,P2} costo3
│   │   │   └── {P0,P1,P2,P3} costo4  ← BOUND iniziale
│   │   ├── {P0,P1,P3} costo3
│   │   └── {P0,P1,P4} costo3
│   ├── {P0,P2} costo2
│   ├── {P0,P3} costo2
│   └── {P0,P4} costo2
└── {P1} costo1
    └── ...
```

---

### Branch & bound e criteri di essenzialità e dominanza

Per accelerare il processo di esplorazione, ad ogni scelta possiamo applicare i criteri di essenzialità e dominanza.

Esempio: dopo aver scelto {P0}, si applicano i criteri sulla sotto-tabella ristretta ai mintermini rimanenti {7,9,11}:

| | 7 | 9 | 11 |
|---|---|---|---|
| P1 | x | | |
| P2 | | x | |
| P3 | x | | x |
| P4 | | x | x |

Applicando essenzialità/dominanza si arriva rapidamente a `{P0,P3,P4}` costo 3 → **nuovo BOUND** (migliore del precedente costo 4).

---

### Esercizio (Homework)

`f(a, b, c, d) = ON(1,4,5,6,9,13,14,15)`

**Generazione implicanti primi → Homework**

Implicanti proposti:
- I0 = {1, 5, 9, 13}
- I1 = {4, 5}
- I2 = {4, 6}
- I3 = {6, 14}
- I4 = {13, 15}
- I5 = {14, 15}

Tabella di copertura parziale:

| | 1 | 4 | 5 | 6 | 9 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|
| I0 | x | | x | | x | x | | |
| I1 | | x | x | | | | | |
| I2 | | x | | x | | | | |
| I3 | | | | x | | | x | |
| I4 | | | | | | x | | x |
| I5 | | | | | | | x | x |

**FARE COPERTURA** *(esercizio lasciato allo studente)*
-e 

---

# Reti Logiche — Metodo di Quine-McCluskey per più funzioni
## Introduzione

### Sintesi di più funzioni

Una specifica può essere composta da più funzioni ad un'uscita (si dice anche che la specifica descrive una **funzione a più uscite**).

Una prima soluzione per la sintesi consiste nel minimizzare le funzioni singolarmente. Ma:
- Due o più funzioni potrebbero portare alla generazione dello stesso implicante (o stessi implicanti) → porte AND uguali replicate nel circuito
- Risultato ottenuto non è ottimale: la stessa porta AND potrebbe esser condivisa tra le varie funzioni, portando ad una riduzione del costo

Una soluzione migliore consiste nell'esecuzione della **sintesi congiunta** di più funzioni.
- L'obiettivo è **condividere implicanti** tra più funzioni per ridurre il costo

---

### Sintesi di più funzioni – esempio

Le due funzioni f1 e f2 presentano implicanti primi uguali: `A = bc'd'`.

**Sintesi indipendente delle due funzioni** (nessuna condivisione):
```
f1 = bc'd' + b'd + a + cd
f2 = bc'd' + a'b + a'd
```
Costo = 6 implicanti

**Sintesi (sub-ottima) con condivisione** (si condivide A = bc'd'):
```
f1 = A + b'd + a + cd
f2 = A + a'b + a'd
```
Costo = 5 implicanti

**Sintesi ottima con condivisione** (si condivide anche B = a'b'd, implicante non primo per le singole funzioni ma condivisibile):
```
A = bc'd'
B = a'b'd
f1 = A + B + a + cd
f2 = A + B + a'b
```
Costo = 4 implicanti

> Gli implicanti che possono essere condivisi **non sono necessariamente primi per le funzioni prese singolarmente** ma primi "di più funzioni".

---

### Sintesi di più funzioni – giustificazione con le mappe di Karnaugh

Sulle mappe di Karnaugh di f1 e f2 si evidenziano gli implicanti condivisi (A = bc'd', B = a'b'd), anche quando non sono i raggruppamenti massimi (primi) per le singole funzioni prese isolatamente.

> **Nota:** gli implicanti condivisi non sono tutti primi per f1 e f2 prese singolarmente.

---

### Calcolo degli implicanti primi

Implicanti primi da considerare:
- Gli implicanti primi delle singole funzioni
- Implicanti primi ottenuti combinando in tutti i modi possibili le funzioni da minimizzare

Il numero delle combinazioni di N funzioni è **2^N - 1** (incluse le singole funzioni).

**Esempio:** con tre funzioni f1, f2, f3 le combinazioni sono:
```
f1, f2, f3, f1*f2, f1*f3, f2*f3, f1*f2*f3
```

**Costruzione della combinazione f1\*f2** tra due funzioni: ciascun elemento della mappa di Karnaugh di f1\*f2 è calcolato combinando gli elementi corrispondenti di f1 e f2 secondo la tabella:

| \* | 0 | 1 | - |
|---|---|---|---|
| **0** | 0 | 0 | 0 |
| **1** | 0 | 1 | 1 |
| **-** | 0 | 1 | - |

La combinazione di più funzioni può essere calcolata applicando iterativamente le stesse regole di composizione.

**Esempio:** dati f1 e f2, calcolando f1\*f2 sulla mappa combinata si ottengono solo alcuni implicanti primi utili; uno di essi (nell'esempio del testo) **non viene utilizzato** nella soluzione ottima perché i suoi 1 risultano già coperti con cardinalità inferiore rispetto a quella generata dal suo utilizzo. La scelta di quali implicanti di f1\*f2 usare è un problema legato alla copertura ottima delle funzioni.

---

### Metodo di Quine-McCluskey per più funzioni

L'estensione del metodo delle mappe di Karnaugh a più funzioni è piuttosto laboriosa poiché richiede l'impiego simultaneo di **2^N - 1 mappe**.

Il metodo di Quine-McCluskey riunisce tutto in una unica tabella per ciascuna delle sue due fasi:
1. **Espansione** — Ricerca degli implicanti primi delle funzioni
2. **Copertura** — Ricerca della copertura ottima per le funzioni

---

# Reti Logiche — Metodo di Quine-McCluskey per più funzioni
## Espansione

### Costruzione della tabella iniziale

Si organizzano i mintermini e i don't care di tutte le funzioni in una tabella uguale a quella per la sintesi di una singola funzione. Si aggiunge una nuova colonna con la **maschera di appartenenza**:
- La maschera è una stringa binaria costituita da un numero di cifre pari al numero di funzioni
- Ogni cifra vale 1 se il mintermine è incluso nell'on-set o nel don't care set della funzione corrispondente, 0 altrimenti

**Esempio:**
```
f(a,b,c,d) = on-set(0, 2, 5, 12, 13) dc-set(4)
g(a,b,c,d) = on-set(1, 5, 13) dc-set(4, 11)
```

| Etichetta | Binario | Maschera (f,g) |
|---|---|---|
| 0 | 0000 | 10 |
| 1 | 0001 | 01 |
| 2 | 0010 | 10 |
| 4 | 0100 | 11 |
| 5 | 0101 | 11 |
| 12 | 1100 | 10 |
| 11 | 1011 | 01 |
| 13 | 1101 | 11 |

---

### Generazione di nuovi implicanti

La generazione degli implicanti segue le stesse modalità viste per il caso a singola funzione. Nuovi aspetti:
- **Maschera:** la maschera di appartenenza di ogni nuovo implicante viene ottenuta come **AND bit a bit** delle maschere dei due implicanti generatori
- **Marcatura:** un implicante della coppia coinvolta nella generazione viene marcato quando la sua maschera è **uguale** a quella del nuovo implicante generato
  - L'implicante generato copre quello che ha generato per le stesse funzioni!

---

### Calcolo della maschera e marcatura — quattro casi possibili

1. **La maschera risultante è `000…000`:** la configurazione ottenuta non corrisponde a nessuna espansione valida poiché non appartiene a nessuna delle funzioni.
   - Esempio: 0 (0000, maschera 1100) e 1 (0001, maschera 0011) → AND maschere = 0000 → **implicante scartato!**

2. **La maschera risultante non coincide con nessuna maschera di partenza:** la configurazione ottenuta corrisponde ad una espansione valida ma non coinvolge tutte le funzioni né del primo né del secondo implicante coinvolto (nessuno dei due implicanti generatori viene marcato).
   - Esempio: maschere 1110 e 0111 → AND = 0110 → nuovo implicante con maschera 0110, nessuna marcatura

3. **La maschera risultante coincide con una sola di quelle di partenza:** la configurazione ottenuta corrisponde ad una espansione valida che coinvolge tutte le funzioni di un solo implicante coinvolto (solo quell'implicante viene marcato).
   - Esempio: maschere 1111 e 0011 → AND = 0011 → coincide con la seconda maschera → **solo il secondo implicante marcato** (✓)

4. **La maschera risultante coincide con entrambe le maschere di partenza:** la configurazione ottenuta corrisponde ad una espansione valida e coinvolge tutte le funzioni del primo e del secondo implicante coinvolto (**entrambi marcati**).
   - Esempio: maschere 0111 e 0111 → AND = 0111 → coincide con entrambe → **entrambi marcati** (✓✓)

---

### Esecuzione della fase di espansione

L'algoritmo della fase di espansione è lo stesso del caso a singola funzione, considerando le nuove regole per il calcolo della maschera e la marcatura. La fase termina quando da una tabella non si genera alcun nuovo implicante.

**Esempio completo:**
```
f(a,b,c,d) = on-set(0, 2, 5, 12, 13) dc-set(4)
g(a,b,c,d) = on-set(1, 5, 13) dc-set(4, 11)
```

**Tabella iniziale** (tutti marcati ✓ tranne 11):

| Etichetta | Binario | Maschera |
|---|---|---|
| 0 | 0000 | 10 ✓ |
| 1 | 0001 | 01 ✓ |
| 2 | 0010 | 10 ✓ |
| 4 | 0100 | 11 ✓ |
| 5 | 0101 | 11 ✓ |
| 12 | 1100 | 10 ✓ |
| 11 | 1011 | 01 (non marcato) |
| 13 | 1101 | 11 ✓ |

**Seconda tabella:**

| Etichetta | Binario | Maschera |
|---|---|---|
| 0,1 | 000- | 00 (scartato, maschera nulla) |
| 0,2 | 00-0 | 10 |
| 0,4 | 0-00 | 10 |
| 1,5 | 0-01 | 01 |
| 4,5 | 010- | 11 |
| 4,12 | -100 | 10 ✓ |
| 5,13 | -101 | 11 |
| 12,13 | 110- | 10 ✓ |

**Terza tabella:**

| Etichetta | Binario | Maschera |
|---|---|---|
| 4,5,12,13 | -10- | 10 |

---

### Individuazione degli implicanti primi

Se una riga non marcata della tabella ha un'etichetta costituita da soli don't care per tutte le funzioni della maschera, questa **non è** un implicante primo. Gli implicanti non marcati sono implicanti primi per le sole funzioni per cui la maschera presenta valore 1.

Continuando l'esempio, gli implicanti primi non marcati sono:
- 0,2 (00-0, maschera 10) → **P1**
- 0,4 (0-00, maschera 10) → **P2**
- 1,5 (0-01, maschera 01) → **P3**
- 4,5 (010-, maschera 11) → **P4**
- 5,13 (-101, maschera 11) → **P5**
- 4,5,12,13 (-10-, maschera 10) → **P6**
- 11 (1011, maschera 01) → don't care puro → scartato

---

### Fase di espansione — Algoritmo

1. Costruzione della tabella iniziale contenente i mintermini ed i don't care
2. Confronto esaustivo di tutte le coppie di implicanti della tabella
3. Semplificazione di tutte quelle coppie che hanno un solo letterale differente
4. Calcolo delle maschere dei nuovi implicanti generati
5. Marcatura degli implicanti coinvolti in una semplificazione in base alle maschere
6. Creazione di una nuova tabella con i nuovi implicanti ottenuti
7. La tabella è vuota?
   - SI: vai al passo 8
   - NO: vai al passo 2
8. Scarto di tutti gli implicanti che coprono solo don't care
9. Identificazione di tutti gli implicanti non marcati (→ **implicanti primi!**)

---

# Reti Logiche — Metodo di Quine-McCluskey per più funzioni
## Copertura

### Cifre di merito

È necessario analizzare come la presenza di più funzioni e la condivisione degli implicanti impattano sulla stima dei costi: **cardinalità** e **numero di letterali**.

### Cifre di merito – cardinalità

Ogni implicante genera una porta AND. Ogni funzione genera una porta OR.

```
#ANDOR = #impl. – #impl. con un solo lett. + #uscite
```

**Esempio:**
```
f1 = P0 + P1 + a + cd
f2 = P0 + P1 + a'b
P0 = bc'd'   (implicante condiviso)
P1 = a'b'd   (implicante condiviso)
```
5 implicanti totali (P0, P1, a, cd, a'b), nessuno con un solo letterale eccetto "a": `#ANDOR = 5 – 1 + 2 = 6`

### Cifre di merito – numero di letterali

Un implicante con N letterali, preso la prima volta, genera N-1 porte AND a due ingressi e 1 porta OR a due ingressi. Un implicante condiviso una successiva volta genera **solo** una porta OR a due ingressi. L'ultimo implicante scelto per una funzione non genera la porta OR.

```
#ANDOR2 = #lett. – #impl. condivisi – #uscite
```

**Esempio** (stesso caso sopra): letterali totali = 15 (contando ogni occorrenza), implicanti condivisi = 2, uscite = 2: `#ANDOR2 = 15 – 2 – 2 = 11`

---

### Costruzione della tabella di copertura

La tabella di copertura è costruita affiancando i mintermini di tutte le funzioni:
- Ciascuna riga rappresenta un implicante primo individuato durante l'espansione
- Ciascuna colonna rappresenta un mintermine di una funzione
- Ogni cella contiene **1/X** se l'implicante primo copre il mintermine di quella funzione (verificato mediante la maschera), altrimenti 0/vuoto

**Esempio:** `f(a,b,c,d) = on-set(0,2,5,12,13) dc-set(4)`, `g(a,b,c,d) = on-set(1,5,13) dc-set(4,11)`

Implicanti primi:
- P1: `00-0` (10) → mint. 0,2
- P2: `0-00` (10) → mint. 0,4
- P3: `0-01` (01) → mint. 1,5
- P4: `010-` (11) → mint. 4,5
- P5: `-101` (11) → mint. 5,13
- P6: `-10-` (10) → mint. 4,5,12,13

| | f: 0 | f: 2 | f: 5 | f: 12 | f: 13 | g: 1 | g: 5 | g: 13 |
|---|---|---|---|---|---|---|---|---|
| P1 | x | x | | | | | | |
| P2 | x | | | | | | | |
| P3 | | | | | | x | x | |
| P4 | | | x | | | | x | |
| P5 | | | x | | x | | x | x |
| P6 | | | x | x | x | | | |

**Colonna dei costi:**

| | Costo (cardinalità) | Costo (letterali) |
|---|---|---|
| P1 | 1 | 3 |
| P2 | 1 | 3 |
| P3 | 1 | 3 |
| P4 | 1 | 3 |
| P5 | 1 | 3 |
| P6 | 1 | 2 |

> **Nota:** a differenza del caso a singola funzione, in cardinalità ciascun implicante costa 1 e **non può essere omesso** (perché contribuisce comunque ad almeno una porta OR per funzione).

---

### Strategia risolutiva

La strategia risolutiva è la stessa del caso a singola funzione:
- Criterio di essenzialità
- Criterio di dominanza di riga
- Criterio di dominanza di colonna
- Una volta applicati i criteri è necessario svolgere una ricerca esaustiva (branch & bound) per completare la copertura

Bisogna adottare alcuni accorgimenti dovuti alla sintesi congiunta di più funzioni.

---

### Criterio di essenzialità (multi-funzione)

L'identificazione dell'essenzialità viene eseguita **per singola funzione**: se una colonna contiene una sola X, l'implicante primo è essenziale per quella funzione.

**Semplificazione:**
- Le colonne della funzione coperte dall'implicante vengono eliminate
- L'implicante primo viene aggiunto all'insieme di copertura **della funzione**
- Tutte le righe non contenenti più alcuna X (considerando tutte le funzioni) vengono eliminate

Nell'esempio: la colonna `g:13` ha solo P5 → P5 essenziale per g.

```
Insieme di copertura: Cf = ∅, Cg = {P5}
```

---

### Aggiornamento dei costi

Se un implicante è selezionato per la prima volta, ne va aggiornato il costo:
- **Cardinalità:** il costo diventa **0** (selezionandolo un'ulteriore volta non si aggiungono altre porte)
- **Numero di letterali:** il costo diventa **1** (selezionandolo un'ulteriore volta si aggiunge solo una porta OR a due ingressi)

Esempio: P5 selezionato per g → costo cardinalità di P5 passa da 1 a 0; costo letterali passa da 3 a 1.

---

### Criterio di dominanza di riga (multi-funzione)

Un implicante Pi **domina** Pj quando:
- Pi copre, per **tutte le funzioni**, almeno tutti i mintermini coperti da Pj
- Il costo di Pi non è maggiore di quello di Pj

**Semplificazione:** la riga Pj viene eliminata. **Estrazioni indotte:** l'eliminazione di una riga può generare nuovi implicanti essenziali.

### Criterio di dominanza di colonna (multi-funzione)

Un mintermine mi **domina** mj (entrambi della **stessa funzione**) quando ogni implicante che copre mj copre anche mi.

**Semplificazione:** mi è eliminato dalla tabella.

---

### Applicazione dei criteri

I tre criteri si applicano iterativamente finché si possono ancora eliminare righe o colonne. Una volta terminato si ottiene una tabella vuota (copertura determinata) o una **tabella ciclica** (serve un algoritmo di ricerca).

**Esempio finale** (stesso caso): dopo applicazione iterativa dei criteri si ottiene:
```
Cf = {P1, P6}
Cg = {P3, P5}

f(a,b,c,d) = a'b'd' + bc'
g(a,b,c,d) = a'c'd + bc'd
```
**Costo:** 4 implicanti, 11 letterali

---

### Branch & bound (multi-funzione)

Nel caso di tabella ciclica si può applicare il branch & bound per eseguire una ricerca pseudo-esaustiva:
- Ad ogni branch va scelto un implicante per una **singola funzione**
- Bisogna definire un ordine sistematico di ricerca per le scelte su più funzioni
- Un implicante può essere usato più volte per coprire mintermini di funzioni differenti

*(Esempio schematico con implicanti P0-P4 su due funzioni f1 e f2, albero di ricerca: {P0f1} → {P0f1,P0f2} e {P0f1,P1f2} → {P0f1,P0f2,P2f1}, …)*

---

### Fase di copertura — Algoritmo

1. Costruzione della tabella di copertura
2. Applicazione del criterio di essenzialità
3. Applicazione del criterio di dominanza di riga
4. Applicazione del criterio di dominanza di colonna
5. I tre criteri hanno portato alla modifica della tabella?
   - SI: vai al passo 2
   - NO: vai al passo 6
6. La tabella è vuota?
   - SI: FINE
   - NO: vai al passo 7
7. Esecuzione dell'algoritmo di ricerca (**branch & bound**)

---

# Reti Logiche — Metodo di Quine-McCluskey per più funzioni
## Esempio di calcolo della copertura

### Specifica del problema

Si vuole eseguire la sintesi ottima mediante il metodo di Quine-McCluskey per più funzioni della seguente specifica:
```
f(a,b,c,d) = on-set(0, 2, 12, 13) dc-set(4, 5)
g(a,b,c,d) = on-set(1, 4, 13) dc-set(5, 11)
```
Si vuole eseguire l'esercizio due volte utilizzando prima la **cardinalità** e poi il **numero di letterali** come cifra di merito.

**Implicanti primi generati durante la fase di espansione** (nota: l'esempio nel materiale originale sembra riferirsi a tre funzioni f1, f2, f3 con mintermini più estesi — la numerazione delle colonne nelle tabelle seguenti riflette f1, f2, f3):

| Implicante | Configurazione | Maschera | Mintermini coperti |
|---|---|---|---|
| P0 | 100- | 101 | 8,9 |
| P1 | 01-1 | 110 | 5,7 |
| P2 | 1-01 | 101 | 9,13 |
| P3 | -111 | 111 | 7,15 |
| P4 | 111- | 101 | 13,15 |
| P5 | -01- | 110 | 2,3,10,11 |
| P6 | 10-- | 100 | 8,9,10,11 |
| P7 | --11 | 110 | 3,7,11,15 |
| P8 | -1-1 | 100 | 5,7,13,15 |
| P9 | -11- | 011 | 6,7,14,15 |
| P10 | 1--1 | 100 | 9,11,13,15 |
| P11 | --1- | 010 | 2,3,6,7,10,11,14,15 |

---

### Copertura minimizzando la cardinalità

**Tabella di copertura iniziale** (colonne raggruppate per f1, f2, f3; ogni implicante ha costo cardinalità = 1):

Dopo l'**identificazione degli essenziali**, si ottiene una prima soluzione parziale:
```
Cf1 = {P5}
Cf2 = {P1}
Cf3 = {P0, P9}
```
(con aggiornamento dei costi degli implicanti selezionati a 0)

**Applicazione della dominanza di riga**, poi **dominanza di colonna**: la tabella si riduce ulteriormente, senza cambiare la soluzione parziale.

**Identificazione degli essenziali secondari** e ulteriori dominanze di riga portano a:
```
Cf1 = {P0, P5}
Cf2 = {P1}
Cf3 = {P0, P9}
```

Ulteriore applicazione di dominanza di colonna ed essenziali secondari:
```
Cf1 = {P0, P5}
Cf2 = {P1}
Cf3 = {P0, P4, P9}
```

A questo punto la tabella residua (su f1 con colonne 5,13 e f2 con colonne 2,6) è **ciclica** → si applica il **branch & bound**:
```
{P1f1} costo 0 → {P1f1, P4f1} costo 0 → {P1f1, P4f1, P5f2} costo 0 → BOUND: {P1f1, P4f1, P5f2, P9f2} costo 0
```

**Soluzione finale:**
```
Cf1 = {P0, P1, P4, P5}
Cf2 = {P1, P5, P9}
Cf3 = {P0, P4, P9}
```

**Espressioni:**
```
P0 = ab'c'      P9 = bc
P1 = a'bd       f1 = P0 + P1 + P4 + P5
P4 = abc        f2 = P1 + P5 + P9
P5 = b'c        f3 = P0 + P4 + P9
```

**Costo:**
- Cardinalità = 5 → `#ANDOR = 5 + 2 = 7` (2 = numero di uscite/porte OR aggiuntive... coerente con la formula vista)
- Numero di letterali – implicanti condivisi = 23 – 5 = 18 → `#ANDOR2 = 18 – 2 = 16`

---

### Copertura minimizzando il numero di letterali

Si ripete lo stesso procedimento usando come costo il **numero di letterali** di ciascun implicante (invece della cardinalità = 1 per tutti).

**Identificazione degli essenziali:** stessa scelta iniziale:
```
Cf1 = {P5}
Cf2 = {P1}
Cf3 = {P0, P9}
```
(con aggiornamento dei costi degli implicanti selezionati: il costo scende di norma a 1, cioè al costo della sola porta OR aggiuntiva)

**Dominanza di riga**, poi **dominanza di colonna**: nessun cambiamento nella soluzione parziale.

**Identificazione essenziali secondari e ulteriori dominanze di riga:**
```
Cf1 = {P0, P5}
Cf2 = {P1}
Cf3 = {P0, P9}
```

**Ulteriore dominanza di colonna ed essenziali secondari:**
```
Cf1 = {P0, P5}
Cf2 = {P1, P11}
Cf3 = {P0, P4, P9}
```

Tabella residua ciclica (su f1, colonne 5 e 13) → **branch & bound**:
```
{P1f1} costo 1 → BOUND: {P1f1, P4f1} costo 2
```

**Soluzione finale:**
```
Cf1 = {P0, P1, P4, P5}
Cf2 = {P1, P11}
Cf3 = {P0, P4, P9}
```

> Si noti che minimizzando la cardinalità o il numero di letterali si possono ottenere **coperture differenti** per alcune funzioni (qui Cf2 cambia da {P1,P5,P9} a {P1,P11}), a conferma che le due cifre di merito non sono equivalenti nella sintesi multilivello/multi-uscita.
-e 

---

# Reti Logiche — Panoramica sulle Codifiche

### Rappresentazione dell'informazione numerica

Un numero intero è rappresentato da un vettore di bit:
```
B = bn-1…b1b0        bi = {0, 1}
```
Un vettore di n bit consente di rappresentare i numeri naturali nell'intervallo da 0 a 2ⁿ-1. Il valore di B è dato da:
```
V(B) = bn-1·2^(n-1) + … + b1·2^1 + b0·2^0
```

**Esempio:** `10110` → `V(B) = 1×2⁴+0×2³+1×2²+1×2¹+0×2⁰ = 16+0+4+2+0 = 22`

---

### Rappresentazione di numeri relativi (1) — Modulo e segno

- Il bit più significativo è il segno: 0 numero positivo, 1 numero negativo
```
V(B) = (-1)^bn-1 × (bn-2·2^(n-2) + … + b1·2^1 + b0·2^0)
```
- Per ottenere l'opposto di N è sufficiente cambiare il bit di segno
- Finestra valori rappresentabili simmetrica: `[-(2^(n-1)-1); +(2^(n-1)-1)]`
- **Doppia rappresentazione dello 0**

**Esempio:** `10110` → `V(B) = (-1)¹ × (0×2³+1×2²+1×2¹+0×2⁰) = -1×(0+4+2+0) = -6`

---

### Rappresentazione di numeri relativi (2) — Complemento a 2

- Valore e segno formano una unica codifica
```
V(B) = -bn-1·2^(n-1) + … + b1·2^1 + b0·2^0
```
- Finestra valori rappresentabili asimmetrica: `[-2^(n-1); +2^(n-1)-1]`
- **Singola rappresentazione dello 0**
- Opposto di N: complemento bit a bit e si somma `000…01`

**Esempio:** `10110` → `V(B) = -1×2⁴+0×2³+1×2²+1×2¹+0×2⁰ = -16+0+4+2+0 = -10`

---

### Aritmetica binaria

I sistemi digitali adottano il sistema binario per rappresentare i numeri ed eseguono operazioni aritmetiche usando l'aritmetica binaria. Nel corso vedremo algoritmi e architetture per eseguire le principali operazioni su numeri Naturali e numeri Relativi:
- Addizione
- Sottrazione
- Moltiplicazione
- Divisione

Diverso pattern di progettazione con attenzione alla **regolarità, modularità e scalabilità** dell'implementazione.

---

# Reti Logiche — Addizionatori semplici per numeri naturali

### Addizione senza segno

La somma di numeri positivi si esegue sommando coppie di bit parallele, partendo da destra. Si ha riporto, diverso da 0, quando si deve eseguire la somma 1+1.

**Regole per la somma** (con riporto in uscita):
```
0     0     0     1
+0    +0    +1    +1
--    --    --    --
0     1     1     0(cr)
```

Utilizzando queste regole in modo diretto è possibile realizzare **sommatori modulari**, composti da blocchi elementari identici. Circuiti aritmetici di questo tipo sono detti **bit-slice**.

---

### Half adder

Blocco HA con ingressi X, Y e uscite S (somma), C (riporto):

| X | Y | S | C |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

---

### Addizione senza segno: Full adder

Un sommatore bit-slice è strutturato in modo che in posizione i-esima:
- Riceve in ingresso i bit xi e yi degli operandi ed il riporto ci del modulo precedente
- Produce la somma si ed il riporto ci+1

**Full Adder** (realizzabile con due Half Adder in cascata):

| Xi | Yi | Ci | Si | Ci+1 |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

---

### Full Adder – Circuiti Equivalenti

Equazioni (forma canonica e semplificata):
```
si = xi'yi'ci + xi'yici' + xiyi'ci' + xiyici
ci+1 = xiyi + xici + yici
```

*(Schema: due implementazioni equivalenti — a somma di prodotti diretta, e come blocco "Full Adder" con ingressi xi,yi,ci e uscite ci+1, si)*

---

### Addizione senza segno - Ripple-Carry a n bit

**Architettura a propagazione di riporto (Ripple-Carry):** catena di Full Adder FA0…FAn-1, dove il riporto ci in uscita da FAi-1 entra in FAi.

Siano Ts e Tr i ritardi per il calcolo della somma e del riporto i-esimi rispettivamente. Il ritardo totale per ottenere tutti i bit della somma è dato da:
```
Ttot = (n-1)Tr + Ts
```
Il percorso critico è quindi quello del **riporto**.

---

### Ripple Carry: architettura a blocchi

- **N-bit Ripple-Carry Adder:** blocco singolo con ingressi xn-1..x0, yn-1..y0, c0 → uscite sn-1..s0, cn
- **Ripple-Carry Block Architecture:** più blocchi ripple-carry a n bit concatenati (il carry-out di un blocco entra come carry-in nel successivo) per formare sommatori di dimensione maggiore (es. kn bit)

---

# Reti Logiche — Addizionatori veloci per numeri naturali

### Addizione veloce e funzioni di generazione e di propagazione

Necessità di ottenere un sommatore con prestazioni migliori. Le espressioni di somma e riporto per lo stadio i sono:
```
si = xi'yi'ci + xi'yici' + xiyi'ci' + xiyici
ci+1 = xiyi + xici + yici = xiyi + (xi + yi)ci
```

L'espressione del riporto in uscita può essere riscritta come:
```
ci+1 = Gi + Pi·ci      con   Gi = xiyi   e   Pi = xi + yi
```

Le funzioni Gi e Pi sono dette **funzioni di generazione e propagazione**:
- **Gi:** se xi=yi=1, allora il riporto in uscita deve essere generato
- **Pi:** se xi o yi=1 e ci=1, allora il riporto in ingresso deve essere propagato
- Possono essere calcolate in parallelo, per tutti gli stadi, rispetto alle rispettive somme

---

### Calcolo dei riporti in parallelo

L'espressione `ci+1 = Gi + Pici` può essere calcolata in modo iterativo. Sostituendo `ci = Gi-1 + Pi-1ci-1`:
```
ci+1 = Gi + Pi(Gi-1+Pi-1ci-1) = Gi + PiGi-1 + PiPi-1ci-1
```
Continuando con l'espansione fino a c0:
```
ci+1 = Gi + PiGi-1 + PiPi-1Gi-2 + ... + PiPi-1...P1G0 + PiPi-1...P1P0c0
```

I riporti in uscita di ogni singolo stadio possono essere calcolati tutti in parallelo e con ritardo identico (realizzazione SOP) tramite le funzioni Gi e Pi e il riporto in ingresso allo stadio 0, c0.

I sommatori che sfruttano il meccanismo della generazione dei riporti in anticipo sono detti **Carry-Look-Ahead Adders** o **CLA Adders**.

---

### Struttura di un CLA a 4 bit

Schema: 4 blocchi CLAi in cascata con logica di generazione dei riporti (CLA logic), che riceve i segnali Gi, Pi propagati da destra; ciascun blocco alimenta un Full Adder (FA0..FA3) che produce si.

Equazioni dei riporti (calcolati tutti in parallelo):
```
c1 = G0 + P0c0
c2 = G1 + P1G0 + P1P0c0
c3 = G2 + P2G1 + P2P1G0 + P2P1P0c0
c4 = G3 + P3G2 + P3P2G1 + P3P2P1G0 + P3P2P1P0c0
```
dove `Gi = xiyi`, `Pi = xi+yi`

---

### Sommatori Carry Look-Ahead

Schema generale: blocco "Carry Look-Ahead Logic" che riceve xn-1..x0, yn-1..y0 e c0, produce tutti i riporti intermedi in parallelo, alimentando n Full Adder che producono le somme sn-1..s0 e il riporto finale cn.

---

### Addizione veloce: Calcolo delle prestazioni

Il ritardo totale per ottenere tutte le somme ed il riporto più a sinistra ci+1 è dato dalla somma di:
- Un ritardo di porta per il calcolo delle funzioni di generazione e propagazione (`Gi=xiyi`, `Pi=xi+yi`)
- Due ritardi di porta logica per calcolare il riporto i-esimo (SOP)
- Due ritardi di porta logica per calcolare la somma i-esima (SOP)

**Totale: 5 ritardi di porta logica.** Il ritardo è costante e **indipendente dalla lunghezza degli operandi**.

**Problema:** la realizzazione circuitale dei moduli che calcolano i riporti per operandi lunghi (es. 32 bit) fa uso di porte con un **fan-in molto elevato**: non praticabile! **Soluzione:** addizionatore veloce a blocchi.

---

### Addizione veloce a blocchi

Il sommatore completo a n bit è ottenuto utilizzando un insieme di blocchi costituiti da CLA a m bit e della logica CLA. La struttura del sommatore a blocchi può essere di tipo Ripple-Carry o nuovamente di tipo Carry-Look-Ahead.

**Esempio:** blocco costituito da un sommatore CLA a 4 bit. Il riporto finale del blocco:
```
c4 = G3 + P3G2 + P3P2G1 + P3P2P1G0 + P3P2P1P0·c0
```
che può essere riscritta come `c_uscita = G + P·c0`, con:
```
P = P3P2P1P0
G = G3 + P3G2 + P3P2G1 + P3P2P1G0
```
Il tempo di ritardo per il calcolo di P e G è pari a **2 e 3 porte logiche**.

**Esempio di Sommatore Ripple-Carry con blocchi CLA a 4-bit:** più blocchi "4-bit CLA" concatenati tramite riporto (Cin→Cout tra blocchi), ciascuno gestisce 4 bit degli operandi (es. B31:28/A31:28, …, B3:0/A3:0) e produce i segnali Gi, Pi che alimentano la logica CLA interna al blocco.

---

# Reti Logiche — Addizionatori per numeri relativi

### Addizione e Sottrazione in complemento a 2

**Regole per la somma e sottrazione di due numeri in complemento a 2:**
- **Per calcolare x+y:** fornire ad un sommatore binario naturale le codifiche in complemento a due degli operandi; ignorare il bit di riporto in uscita; il risultato è in complemento a due
- **Per calcolare x-y:** ricavare la rappresentazione dell'opposto di y (complemento a due); sommare i valori così ottenuti come x+(-y); il risultato è in complemento a due

I risultati sono corretti se e solo se, disponendo di un sommatore binario senza segno ad n bit, il risultato sta nell'intervallo:
```
-2^(n-1) ≤ x ± y ≤ 2^(n-1) - 1
```
In caso contrario si verifica **overflow** (o **underflow**) aritmetico.

---

### Condizioni di overflow e underflow

Tabella riassuntiva per somme (A+B) e sottrazioni (A-B = A+(-B)) in complemento a 2:

| A | B | Segno somma | Ov/Un |
|---|---|---|---|
| >0 | >0 | 1 | Si-Ov |
| >0 | <0 | | no |
| <0 | >0 | | no |
| <0 | <0 | 0 | Si-Un |

| A | B | -B (compl.2) | Segno somma | Ov/Un |
|---|---|---|---|---|
| >0 | >0 | <0 | | no |
| >0 | <0 | >0 | 1 | Si-Ov |
| <0 | >0 | <0 | 0 | Si-Un |
| <0 | <0 | >0 | | no |

**Regole compatte** (bit di segno degli addendi e della somma, XOR-like):
- overflow per somma = `0 0 1` (segno addendi = 0,0, segno somma = 1)
- underflow per somma = `1 1 0`
- overflow per sottrazione = `0 1 1`
- underflow per sottrazione = `1 0 0`

---

### Sommatore/Sottrattore in complemento a 2

Schema: blocco "n-bit Adder" con ingressi xn-1..x0 e (yn-1..y0 eventualmente complementati tramite XOR controllati dal segnale **Add/Sub**), c0 collegato al medesimo segnale di controllo, uscite sn-1..s0, cn; segnali di Overflow e Underflow derivati dal confronto tra i segni degli operandi e del risultato.

---

# Reti Logiche — Moltiplicatori per numeri naturali

### Moltiplicazione fra interi senza segno

La moltiplicazione di numeri senza segno si esegue con lo stesso metodo usato per la moltiplicazione decimale. Il prodotto di due numeri binari di n e k bit è un numero binario di **n+k bit**. Ogni prodotto parziale deve essere esteso a n+k bit tramite 0.

**Esempio:**
```
    1101  ×      Moltiplicando M = 13
    1011  =      Moltiplicatore Q = 11
  00001101
  0001101        Matrice dei
  000000         prodotti parziali
  01101
  10001111       Prodotto P = 143
```

---

### Matrice dei prodotti parziali

Esempio: prodotto di due numeri positivi di 4 bit `a3a2a1a0` × `b3b2b1b0`. Matrice di prodotti parziali costituita da n righe (bi·aj per ogni i,j), sommate a formare il risultato p7..p0.

---

### Architetture di moltiplicatori

Le architetture sono definite a seconda del "meccanismo" di somma e propagazione dei riporti delle righe della matrice di prodotti parziali. Tre architetture principali:
- **Somma per righe:** i riporti si propagano per righe
- **Somma per diagonali:** i riporti si propagano per diagonali
- **Somma per colonne:** i riporti si propagano per colonne

Le architetture risultanti sono caratterizzate da strutture regolari.

---

### Moltiplicatore con somma per righe

n-1 sommatori a n bit che lavorano sulle righe della matrice dei prodotti parziali. **Latenza: 3n-4**

### Moltiplicatore con somma per diagonali

n sommatori a n-1 bit in diagonale sulla matrice dei prodotti parziali. **Latenza: 2n-2**

### Moltiplicatore con somma per colonne

Il metodo è simile a quello utilizzato a mano per effettuare la moltiplicazione. Si usano un insieme di **contatori paralleli** che ricevono in ingresso le colonne dei prodotti parziali (e gli eventuali riporti dagli stadi precedenti) e generano il conteggio degli 1 della colonna. Il conteggio generato in ogni stadio produce:
- il bit del prodotto per lo stadio considerato
- eventuali riporti per gli stadi successivi

*(Esempio: conteggio 5 → 101 → bit del prodotto e riporti Cn, Cn+1, Cn+2)*

**Esempio (6 bit):** matrice dei prodotti parziali rappresentata graficamente con punti; i riporti generati dai contatori (in rosso nell'originale) si propagano diagonalmente verso le colonne successive; un bit viene trascurato perché oltre la dimensione n+n. **Latenza: 2n-1**

---

### Somma per colonne: Schema Alternativo

**Idea:** evitare la propagazione dei riporti.
- **Vantaggi:** velocità (ritardo dominato dal sommatore finale); un solo addizionatore veloce (ma costoso)
- **Svantaggi:** non regolarità; contatori con numeri diversi (e potenzialmente alti) di ingressi
- **Soluzioni:** Moltiplicatori di **Wallace** e di **Dadda** — usano contatori a soli 2 e 3 bit (Half Adder e Full Adder) organizzati in stadi intermedi multipli (Wallace tree / Dadda tree)

---

# Reti Logiche — Moltiplicatori per numeri relativi

### Moltiplicazione con segno

**Metodo Naïve:**
- Si moltiplicano i valori assoluti degli operandi
- Si ricava il segno del risultato (e lo si trasforma se serve) in base al segno degli operandi
- Algoritmo adoperato nel caso di Modulo e segno ma **scomodo** in complemento a 2

Il prodotto nelle moltiplicazioni con segno con numeri in complemento a 2 richiede una differente gestione della matrice dei prodotti parziali. Nel complemento a 2 il valore della cifra associata al bit più significativo ha segno negativo (`-mn-1·2^(n-1)`).

**Esempio:** `-5 = 1011` → `-5 = -2³+2¹+2⁰ = -8+2+1`

---

### Moltiplicazione con segno (cont.)

Considerando 4 bit, moltiplicando M e moltiplicatore Q in complemento a due:
```
M = (-m3)2³+m2·2²+m1·2¹+m0
Q = (-q3)2³+q2·2²+q1·2¹+q0
```
Il segno di M e Q è portato rispettivamente dai bit m3 e q3. La costruzione dei prodotti parziali tiene conto del segno dei due fattori:

```
                                   -q0m3   q0m2   q0m1   q0m0
                         -q1m3     q1m2    q1m1   q1m0
              -q2m3      q2m2      q2m1    q2m0
   q3m3      -q3m2      -q3m1     -q3m0
```

**Scomposizione della matrice iniziale in due sottomatrici:**

Somma parziale termini positivi (M+):
```
                              0     q0m2   q0m1   q0m0
                    0         q1m2   q1m1   q1m0
          0         q2m2      q2m1   q2m0
q3m3      0         0         0
```

Somma parziale termini negativi (M-):
```
                              q0m3   0      0      0
                    q1m3      0      0      0
          q2m3      0         0      0
0         q3m2      q3m1      q3m0
```

Il risultato è dato dalla differenza dei due risultati parziali: **M+ - M-**

---

### Prodotto tra numeri relativi - Esempio

`A = 00101` (5), `B = 10101` (-11 in complemento a 2, o secondo l'annotazione originale usato come moltiplicatore con segno)

Costruendo le matrici P (contributi positivi) e N (contributi negativi) e sommando ciascuna con estensione del segno, si ottiene:
```
P = 000011001
N = 001010000

Risultato = P – N = P + (-N):
   (25)  0000011001
+ (-80)  1110110000
--------------------
         1111001001
```

---

### Moltiplicazione con segno - Algoritmo di Booth

Un'altra tecnica usata per effettuare la moltiplicazione è quella basata sull'**algoritmo di Booth**, che usa al suo interno sommatori/sottrattori in complemento a due.

**Esempio:** moltiplicazione per Q=30:
```
M × 30 = M × (32 - 2) = M×32 - M×2
```
In binario:
```
M × 0011110 = M × 0100000 - M × 0000010 = M × 0100000 + M(-) × 0000010
```
I moltiplicatori così ottenuti sono potenze del due, cioè sequenze di bit con un solo uno.

---

### Algoritmo di Booth: codifica del moltiplicatore

Si scorre il moltiplicatore da sinistra verso destra. Il moltiplicatore codificato QB si ottiene come segue:
- Simbolo **0** quando due bit successivi sono uguali
- Simbolo **+1** quando si passa da 0 ad 1
- Simbolo **-1** quando si passa da 1 a 0
- Infine: se Q termina con 0 si aggiunge 0 a QB, altrimenti si aggiunge -1 (come se esistesse un "ghost zero" alla fine del numero)

| qi | qi-1 | Codifica | Prodotto parziale |
|---|---|---|---|
| 0 | 0 | 0 | 0×M = 0 |
| 0 | 1 | +1 | +1×M = M |
| 1 | 0 | -1 | -1×M = M(-) |
| 1 | 1 | 0 | 0×M = 0 |

---

### Algoritmo di Booth: esempio di codifica

Q = 30 su 7 bit:
```
Q  =   0 0 1 1 1 1 0
QB =   0+1 0 0 0-1 0   (aggiunto uno zero a destra)
```
Utilizzando tale codifica, i prodotti parziali saranno **0**, **M**, o **M(-)** (con estensione del segno), a seconda del valore qB,i.

---

### Esempio: 13 × -9 con Booth Radix-2 (5 bit)

```
13  = 01101
-13 = 10011
-9  = 10111  →  -9_Booth = -1+100-1
```
```
                                0 1 1 0 1  ×    Moltiplicando M = 13
estensione del segno
Estensione a n+k bit                          Moltiplicatore Q = -9
necessaria tramite
                               -1+1 0 0-1 =
                  M(-)   1 1 1 1 1 1 0 0 1 1
                  0      0 0 0 0 0 0 0 0 0
                  0      0 0 0 0 0 0 0 0
                  M      0 0 0 1 1 0 1
                  M(-)   1 1 0 0 1 1
                         1 1 1 0 0 0 1 0 1 1    Prodotto P = -117
```

---

### Booth Radix-4 – Codifica del moltiplicatore

L'algoritmo di Booth appena visto viene detto **Radix-2**. Una riduzione del numero dei prodotti parziali può avvenire per radici di ordine superiore. **Radix-4:** vengono usati 3 bit del moltiplicatore (qi+1, qi, qi-1) per determinare la codifica secondo la formula `-2qi+1 + qi + qi-1`:

| qi+1 | qi | qi-1 | Codifica |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 2 |
| 1 | 0 | 0 | -2 |
| 1 | 0 | 1 | -1 |
| 1 | 1 | 0 | -1 |
| 1 | 1 | 1 | 0 |

---

### Booth Radix-4 - Esempio di codifica

Q = 30: la codifica parte da destra verso sinistra **saltando un bit** (si codificano i bit in posizione "dispari"). Il primo gruppo include solo 2 bit (zero aggiunto a destra).

```
Q  = 0 0 0 1 1 1 1 0 0
QB =    0    +2    0   -2
```

- Il numero dei prodotti parziali in radix-2 è **7**, mentre in radix-4 è soltanto **4**
- ⚠️ Per la codifica si parte sempre da 1 bit in più a destra (pari a zero) e si estende il segno fino a completare i bit necessari per la codifica

**Esempio: 13 × -9 con Booth Radix-4 (5 bit):**
```
13 = 01101
-9 = 10111 → estesa a 1101110 → gruppi: -9B = 110;011;110 = -1; +2; -1
```
```
              0 1 1 0 1  ×    Moltiplicando M = 13
                -1+2-1 =      Moltiplicatore Q = -9
    1 1 1 1 1 1 0 0 1 1
    0 0 0 1 1 0 1 0 - -
    1 1 0 0 1 1 - - - -
    1 1 1 0 0 0 1 0 1 1        Prodotto P = -117
```
(Nota: ogni prodotto parziale, in radix-4, è traslato a sinistra di **due** posizioni)

---

# Reti Logiche — Divisore per numeri naturali

### Divisione tra numeri binari

Esempio: divisione a 4 bit tra A=1010 (dividendo) e B=0011 (divisore), con quoziente Q e resto R.

*(Sequenza animata nel materiale originale: si mostra passo-passo, bit per bit da sinistra a destra, il procedimento di divisione con restauro — sottrazione del divisore dal resto parziale, selezione tra il dividendo parziale e il risultato della sottrazione in base al segno)*

---

### Divisore (esempio 4×4)

Schema circuitale: catena di stadi, ciascuno riceve un bit del dividendo A e il divisore B; ogni stadio:
- **Effettua la sottrazione** tra il dividendo parziale e il divisore
- **Effettua la selezione** tra il dividendo parziale e il risultato della sottrazione (in base al segno del risultato: se negativo si mantiene il dividendo parziale e Qi=0, altrimenti si usa il risultato della sottrazione e Qi=1 — logica di un **restoring divider**)

Uscite: bit del quoziente Q3..Q0 e resto finale R3..R0.

---

# Reti Logiche — Rappresentazione dei Numeri in Virgola Fissa

### Numeri in virgola fissa

Fino a questo punto abbiamo assunto che un vettore di bit rappresentasse sempre un numero intero, eventualmente con segno. Tutte le considerazioni e i metodi esposti continuano a valere se si attribuisce ai vettori di bit il significato di **numeri in virgola fissa**.

Un sistema di numerazione in virgola fissa è quello in cui:
- La posizione della virgola decimale è **implicita**
- La posizione della virgola decimale è **uguale in tutti i numeri**

---

### Numeri in virgola fissa: fattore di scala

La posizione della virgola equivale alla interpretazione del valore intero moltiplicato per un fattore di scala. Vettore di k+n bit (k bit parte intera, n bit parte frazionaria):
```
B = bk-1 ... b0,b-1 ... b-n
VVF(B) = VI(B) × Sn = VI(B) × 2^(-n)
```
Il valore è dato da:
```
V(B) = bk-1·2^(k-1) + ... + b0·2⁰ + b-1·2^(-1) + ... + b-n·2^(-n)
```

---

### Esempio (numeri in virgola fissa)

`B = 01010110` con 5 bit di parte frazionaria → `010.10110`

```
VI(B) = 2⁶+2⁴+2²+2¹ = 64+16+4+2 = 86
S5 = 2⁻⁵ = 1/32 = 0.03125
VVF(B) = VI(B) × S5 = 86 × 0.03125 = 2.6875
```

**Calcolo diretto:**
```
0 1 0 . 1 0 1 1 0
VVF(B) = 2¹+2⁻¹+2⁻³+2⁻⁴ = 2 + 1/2 + 1/8 + 1/16 = 43/16 = 2.6875
```

---

### Operazioni (virgola fissa)

Tutte le operazioni aritmetiche con numeri rappresentati in virgola fissa saranno eseguite come se fossero numeri interi. I circuiti aritmetici sono gli stessi. Attenzione andrà posta alla posizione della virgola:
- **Somma e sottrazione:** necessario allineamento delle parti frazionarie
- **Moltiplicazione:** posizione della virgola nel risultato è pari alla somma del numero dei bit delle due parti frazionarie

---

# Reti Logiche — Rappresentazione dei Numeri in Virgola Mobile

### Virgola fissa vs virgola mobile

Nella rappresentazione in virgola mobile (**floating point**) la posizione della virgola è mobile ed è indicata dal valore di un fattore moltiplicativo:
```
± Mantissa × Base^Esponente
```

A pari numero di bit disponibili:
- con la rappresentazione intera o in virgola fissa, i valori rappresentati sono distribuiti **uniformemente** nel campo di rappresentabilità
- con la rappresentazione in virgola mobile, i valori rappresentati sono distribuiti **non uniformemente** — "più fitti" vicino allo 0 e "più radi" per valori assoluti grandi

---

### Rappresentazione in virgola mobile

Il principale problema è quello di **non essere una rappresentazione biunivoca**: allo stesso numero corrispondono più coppie mantissa/esponente.

**Esempio:** `+1.001 × 2¹² = +10.01 × 2¹¹ = +0.1001 × 2¹³`

Richiede la suddivisione dei bit a disposizione sui campi relativi alla mantissa e all'esponente. Lo standard **IEEE754** definisce un metodo per la rappresentazione dei numeri in virgola mobile:
- **Singola precisione:** 32 bit
- **Doppia precisione:** 64 bit

---

### La rappresentazione della mantissa

La mantissa è rappresentata in modulo e segno (un bit per il segno). La biunivocità della rappresentazione del numero viene ottenuta tramite la **forma normalizzata**:
- La prima cifra della mantissa è sempre **1**
- Il primo uno non viene rappresentato esplicitamente → **Mantissa = 1.M** dove M è il valore rappresentato
- `1 ≤ MANTISSA < 2`
- Impossibilità di rappresentare il valore 0, gestito con una codifica ad hoc

---

### La rappresentazione dell'esponente in singola precisione

L'esponente utilizza la codifica in **eccesso 127**: il valore effettivo dell'esponente è `ESPONENTE = E - 127`. In doppia precisione l'esponente è codificato in **eccesso 1023**.

Se `0 < E < 255`:
```
(-1)^S × 1.M × 2^(E-127)
```

Altrimenti esistono codifiche particolari:
- **E=0, M=0** → rappresenta lo zero (pos/neg)
- **E=0, M≠0** → rappresenta i numeri non normalizzati: `(-1)^S × 0.M × 2^(-126)`
- **E=255, M=0** → rappresenta infinito (pos/neg)
- **E=255, M≠0** → rappresenta il **NaN** (Not a Number)

---

### Formato in singola e doppia precisione

```
± MANTISSA × 2^ESPONENTE   diviene   (-1)^S × 1.M × 2^(E-127)
```

| Campo | S (segno) | E (esponente = E-127) | M (mantissa = 1.M) |
|---|---|---|---|
| **Singola precisione (32 bit)** | 1 bit | 8 bit | 23 bit |
| **Doppia precisione (64 bit)** | 1 bit | 11 bit | 52 bit |

---

# Reti Logiche — Operazioni in virgola mobile

Operazioni trattate: **Somma/Sottrazione**, **Prodotto**, **Divisione**, **Normalizzazione**, **Troncamento**

---

### Normalizzazione

Tutte le operazioni operano su numeri normalizzati. Se mancasse l'1 implicito, la normalizzazione di un numero con mantissa `0+M'` ed esponente n si esegue come segue:
- Si fa scorrere verso sinistra la mantissa M' fino al primo uno, compreso
- Sia k il numero di posizioni di tale scorrimento, si sottrae k all'esponente n

**Esempio:**
```
0 10001000  00101100...     (esponente 9127... nell'esempio, scorrimento di 3 posizioni)
   9127 - 3 = 6127
0 10000101  01100...
```
(Nota: valori esponenziali nell'esempio originale sono espressi come cifre di illustrazione del meccanismo di scorrimento, non come valori IEEE754 standard)

Simile è il caso in cui si avesse un uno in posizione superiore alla prima nella parte intera della mantissa.

---

### Troncamento

Il troncamento serve a rimuovere un certo numero di bit per ottenere una rappresentazione approssimata del risultato. Spesso accade di rappresentare i risultati intermedi di un'operazione con una precisione maggiore di quella degli operandi e del risultato.

Il troncamento semplice è solo uno dei metodi possibili definiti nello standard IEEE754 (altri metodi di *rounding* sono presenti nello standard; lo standard non impone quale metodo usare).

---

### Somma e sottrazione in virgola mobile

Passi:
1. Si sceglie il numero con esponente minore
2. Si fa scorrere la sua mantissa a destra un numero di bit pari alla differenza dei due esponenti
3. Si assegna all'esponente del risultato il maggiore tra gli esponenti degli operandi
4. Si esegue l'operazione di somma (algebrica) tra le mantisse per determinare il valore ed il segno del risultato
5. Si normalizza il risultato così ottenuto (non sempre necessario)

⚠️ Attenzione: il riporto si può propagare anche dopo la posizione della virgola.

**Architettura del sommatore in virgola mobile:** schema con ingressi EA,EB (esponenti), SA,SB (segni), MA,MB (mantisse), segnale Add/Sub; blocco di confronto/scambio esponenti (SWAP), calcolo differenza esponenti (d), shifter destro sulla mantissa minore, sommatore/sottrattore delle mantisse, rilevatore "Leading 0's" e shifter sinistro per la normalizzazione finale, produce uscite S (segno), E (esponente), M (mantissa) del risultato.

---

### Moltiplicazione in virgola mobile

Passi:
1. Si sommano gli esponenti e si sottrae 127 (poiché rappresentati in eccesso 127):
```
Ea,127 = Ea + 127        Eb,127 = Eb + 127
Eaxb,127 = Eaxb + 127 = (Ea+127) + (Eb+127) - 127
```
2. Si calcola il risultato della moltiplicazione delle mantisse
3. Si determina il segno del risultato (XOR dei segni)
4. Si normalizza il risultato così ottenuto (non sempre necessario)

---

### Divisione in virgola mobile

Passi:
1. Si sottraggono gli esponenti e si somma 127 (poiché rappresentati in eccesso 127):
```
Ea,127 = Ea + 127        Eb,127 = Eb + 127
Ea/b,127 = Ea/b + 127 = (Ea+127) - (Eb+127) + 127
```
2. Si calcola il risultato della divisione delle mantisse
3. Si determina il segno del risultato
4. Si normalizza il risultato così ottenuto (non sempre necessario)
-e 

---

# Reti Logiche — Reti Sequenziali Sincrone
## Introduzione

### Introduzione

- Le uscite di un circuito sequenziale in un dato istante di tempo dipendono da:
  - La condizione iniziale del circuito
  - La sequenza di ingressi, applicata in un arco temporale finito, fino all'istante considerato
- Questo aspetto implica che il dispositivo **ha memoria** degli eventi passati
- In un generico istante t l'informazione relativa al "contenuto" di questa memoria è rappresentata nel concetto di **stato**
- Nel corso ci focalizzeremo sui **circuiti sequenziali sincroni**

---

### Progettazione di un circuito sequenziale

Un circuito sincrono può essere progettato con un approccio:
- **Strutturale**
  - Il modello del circuito è una **netlist**, ovvero un insieme di componenti, registri e logica combinatoria, collegati tra loro
  - Le informazioni su area e ritardi sono **esplicite**
  - Le informazioni sugli stati sono **implicite**
- **Comportamentale**
  - Il modello descrive l'evoluzione degli stati e delle uscite del dispositivo (transizione degli stati descritta tramite tabelle o diagrammi)
  - Le informazioni sugli stati sono **esplicite**
  - Le informazioni su area e ritardi sono **implicite**

---

### Approccio comportamentale

Il modello generale a cui si fa riferimento è quello delle **Macchine a Stati Finiti Deterministiche** (Finite State Machine - FSM).
- Le macchine sequenziali vengono descritte tramite la teoria degli automi
- **Macchine a stati finiti deterministiche:**
  - Fisica realizzabilità: il numero di stati è finito e il comportamento della macchina in un istante t non dipende da eventi futuri
  - Dato uno stato ed una configurazione di ingresso, il nuovo stato è identificato univocamente
- Si considera la sintesi di **FSM sincrone:** le transizioni tra stati avvengono in corrispondenza del cambiamento di un segnale di sincronia (clock)

---

### Modello comportamentale di una FSM

Una macchina sequenziale è definita dalla quintupla **(I, U, S, δ, λ)**:
- **I – Alfabeto di Ingresso:** insieme finito dei simboli di ingresso (n linee → 2ⁿ simboli)
- **U – Alfabeto d'Uscita:** insieme finito dei simboli d'uscita (m linee → 2ᵃ simboli)
- **S – Insieme degli Stati:** insieme finito e non vuoto degli stati, che include lo stato di reset
- **δ – Funzione stato prossimo** (δ: S×I → S): definisce l'evoluzione della macchina in risposta agli eventi in ingresso
- **λ – Funzione d'uscita:** genera il simbolo d'uscita in funzione dello stato presente e del simbolo di ingresso (Macchina di Mealy), o del solo stato presente (Macchina di Moore)

---

### Macchine di Mealy e Macchine di Moore

**Macchine di Mealy:**
- L'uscita dipende dallo stato presente e dall'ingresso: `λ: S×I → U`
- Risposta della macchina quando, trovandosi in un certo stato presente, riceve un simbolo di ingresso

**Macchine di Moore:**
- L'uscita dipende dallo stato presente: `λ: S → U`
- La funzione di uscita costituisce la risposta della macchina associata allo stato in cui si trova

È possibile trasformare una macchina di Mealy in una macchina equivalente di Moore, e viceversa.

---

# Reti Logiche — Reti Sequenziali Sincrone
## Modello

### Architettura generale: Modello di Huffman

Schema generale: ingressi x1..xn entrano in una **Rete Combinatoria** (che realizza δ e λ) insieme allo stato presente St (variabili y1..yk, uscite dei Flip-Flop FF1..FFk); la rete produce le uscite z1..zn e lo stato prossimo St+1 (variabili Y1..Yk), che tramite il segnale di **Clock** viene caricato nei registri di stato (FF1..FFk), richiudendo l'anello di retroazione.

> **Nota:** l'ingresso dei registri di stato è lo stato prossimo solo nel caso di bistabili di tipo D.

---

### Architettura generale: Macchina di Mealy

Come il modello di Huffman, ma con la rete combinatoria suddivisa esplicitamente in due blocchi distinti:
- **Rete Combinatoria λ:** riceve ingressi x1..xn **e** stato presente y1..yk → produce le uscite z1..zn
- **Rete Combinatoria δ:** riceve ingressi x1..xn e stato presente y1..yk → produce lo stato prossimo Y1..Yk

Entrambe le reti alimentano gli stessi registri di stato (FF1..FFk) sincronizzati dal Clock.

---

### Architettura generale: Macchina di Moore

Come sopra, ma la **Rete Combinatoria λ** riceve **solo** lo stato presente y1..yk (non gli ingressi) per produrre le uscite z1..zn. La **Rete Combinatoria δ** riceve invece sia gli ingressi x1..xn sia lo stato presente y1..yk per produrre lo stato prossimo Y1..Yk.

---

### Sintesi della rete sequenziale

La sintesi comportamentale di una rete sequenziale consiste nella:
- Identificazione delle funzioni δ e λ
- Sintesi della rete combinatoria che le realizza

I registri di stato sono costituiti da **Flip-Flop**. I flip-flop D sono quelli usati più comunemente ma non sono gli unici. La sintesi della funzione di stato prossimo δ dipende dal tipo di bistabili utilizzati.

---

### Architettura generale (dipendenza dal tipo di bistabile)

La funzione δ dipende dai bistabili utilizzati: un blocco **FUNZIONI δ;λ** produce, oltre allo stato prossimo/uscite, gli **INGRESSI FLIP-FLOP** necessari per realizzare la transizione desiderata.

> **Nota:** se non uso FF-D, devo portare in ingresso ai bistabili le funzioni di eccitazione per permettere l'adeguata transizione di stato.

---

### Tabella degli stati

La **Tabella degli stati** descrive il comportamento di una FSM:
- Le colonne rappresentano i simboli d'ingresso `ia ∈ I`
- Le righe rappresentano gli stati `sj ∈ S`
- Le celle rappresentano le transizioni da uno stato presente ad uno stato prossimo
  - In caso di Macchina di **Mealy** è incluso anche il simbolo di uscita `uk ∈ U` (nella stessa cella, es. `Sj/Ua`)
  - In caso di macchina di **Moore** l'uscita è presente in una **colonna dedicata**

**Formato Mealy:**
| | i1 | i2 | … |
|---|---|---|---|
| S1 | Sj/Ua | Sk/Ub | … |
| S2 | Sm/Uc | Sl/Ud | … |

**Formato Moore:**
| | i1 | i2 | … | Uscita |
|---|---|---|---|---|
| S1 | Sj | Sk | … | Ub |
| S2 | Sm | Sl | … | Ub |

---

### Diagramma degli stati

La stesura della Tabella degli stati può essere preceduta da una rappresentazione grafica ad essa equivalente, denominata **Diagramma degli stati**: un grafo orientato **G(V,E,L)** dove:
- **V** – Insieme dei nodi: ogni nodo rappresenta uno stato
- **E** – Insieme degli archi: ogni arco rappresenta le transizioni di stato
- **L** – Insieme delle etichette:
  - Macchina di Mealy: **Ingressi e Uscite** su ogni arco
  - Macchina di Moore: **Ingressi** su ogni arco e **Uscite** in ogni stato

---

### Equivalenza tra Diagramma e Tabella: Esempio Mealy

Diagramma con stati S0, S1, S2, S3 e transizioni etichettate `ingresso/uscita`:
- S0 →(0/0)→ S0, S0 →(1/1)→ S1
- S1 →(0/0)→ S2, S1 →(1/1)→ S2
- S2 →(0/1)→ S2, S2 →(1/0)→ S3
- S3 →(0/0)→ S0, S3 →(1/0)→ S3

**Tabella degli stati equivalente:**
| | IN=0 | IN=1 |
|---|---|---|
| S0 | S1/0 | S2/1 |
| S1 | S3/0 | S2/1 |
| S2 | S1/1 | S2/0 |
| S3 | S3/0 | S0/0 |

*(Etichetta su ogni arco: Simbolo di Ingresso / Simbolo di Uscita)*

---

### Equivalenza tra Diagramma e Tabella: Esempio Moore

Diagramma con stati S0/00, S1/01, S2/10 (uscita indicata nello stato stesso):
- S0 →(0)→ S1, S0 →(1)→ S2
- S1 →(0)→ S3(?), S1 →(1)→ S2  *(nota: il diagramma originale mostra solo 3 stati visibili nel testo estratto: S0, S1, S2)*

**Tabella degli stati equivalente:**
| | IN=0 | IN=1 | Out |
|---|---|---|---|
| S0 | S1 | S2 | 00 |
| S1 | S3 | S2 | 01 |
| S2 | S1 | S2 | 10 |

---

# Reti Logiche — Sintesi delle Reti Sequenziali Sincrone
## Flusso di Sintesi

### Realizzazione di una FSM da una specifica

La sintesi si svolge nei seguenti passi:
1. Realizzazione del **diagramma degli stati** a partire dalle specifiche informali del problema
2. Costruzione della **tabella degli stati**
3. **Riduzione del numero degli stati:** ottimizzazione
4. Costruzione della **tabella delle transizioni** (assegnamento degli stati)
5. Costruzione della **tabella delle eccitazioni** (scelta degli elementi di memoria)
6. **Sintesi delle reti combinatorie**

---

### Passi della Sintesi di una FSM (i) — Diagramma degli stati

Realizzazione del diagramma degli stati a partire dalle specifiche funzionali (informali) del comportamento del sistema:
- Una volta identificato lo stato iniziale, si applicano a tale stato tutte le possibili configurazioni di ingresso
  - Lo stato iniziale corrisponde allo stato di reset, se questo è definito esplicitamente nella specifica
- Ogni configurazione di ingresso può portare a:
  - Uno stato già esistente
  - Un nuovo stato che viene aggiunto al diagramma
- Per ogni nuovo stato introdotto, si applicano tutte le sequenze di ingresso per identificare tutte le transizioni di stato
- Il procedimento termina quando non vengono più introdotti nuovi stati

---

### Realizzazione del diagramma degli stati: Esempio

**Specifica:** si implementi una macchina sequenziale sincrona di Mealy con un ingresso x e una uscita z. L'uscita z assume il valore 1 se e solo se sull'ingresso si è presentato un 1 e finora si sono presentati un numero di 1 multipli di 3 (K\*3 con K>0). In ogni altro caso z è uguale a 0. All'accensione della macchina si consideri che non si siano ancora presentati in ingresso alcun 1.

**Costruzione incrementale del diagramma** (mostrata passo per passo nel materiale originale):
1. Stato iniziale S0 (Reset)
2. S0 →(1/0)→ S1 ; S0 →(0/0)→ S0 (self-loop)
3. S1 →(1/0)→ S2 ; S1 →(0/0)→ S1
4. S2 →(1/1)→ S0 ; S2 →(0/0)→ S2

**Diagramma finale:**
- S0 →(0/0)→ S0 (self-loop), S0 →(1/0)→ S1
- S1 →(0/0)→ S1 (self-loop), S1 →(1/0)→ S2
- S2 →(0/0)→ S2 (self-loop), S2 →(1/1)→ S0

(S0 = "0 uni presentati mod 3", S1 = "1 uno presentato mod 3", S2 = "2 uni presentati mod 3"; al terzo uno l'uscita va a 1 e si torna a S0)

---

### Passi della Sintesi di una FSM (ii) — Tabella degli stati

Costruzione della tabella degli stati dal diagramma degli stati:
- Non introduce alcuna informazione aggiuntiva
- Definisce la cardinalità iniziale degli stati e le funzioni δ e λ in forma astratta

---

### Passi della Sintesi di una FSM (iii) — Riduzione degli stati

Riduzione del numero degli stati: ottimizzazione.
- Non è detto che la macchina prodotta sia quella con il minor numero di stati possibili
- Identificazione di una macchina equivalente o compatibile a quella rappresentata dalla tabella degli stati
- I criteri di riduzione del numero degli stati per **equivalenza** e **compatibilità** verranno affrontati in lezioni dedicate

---

### Passi della Sintesi di una FSM (iv) — Tabella delle transizioni

Costruzione della tabella delle transizioni della FSM:
- Questo passo traduce la tabella degli stati in una tabella rappresentata tramite funzioni di commutazione
- Definisce l'**assegnamento degli stati**, cioè:
  - Il numero di variabili di stato necessarie per realizzare la macchina e assegna una codifica binaria ad ogni stato tra quelle disponibili
  - Il numero delle variabili di stato e la scelta della codifica influenza in modo significativo la realizzazione e la complessità delle reti combinatorie

**Esempio:**

Tabella degli stati:
| | x=0 | x=1 |
|---|---|---|
| S0 | S0/0 | S1/0 |
| S1 | S1/0 | S0/0 |
| S2 | S0/0 | S0/1 |

Codifica: S0=00, S1=01, S2=10

Tabella delle transizioni:
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 00/0 | 01/0 |
| 01 | 01/0 | 10/0 |
| 10 | 10/0 | 00/1 |

---

### Passi della Sintesi di una FSM (v) — Tabella delle eccitazioni

Costruzione della tabella delle eccitazioni della FSM a seguito della scelta degli elementi di memoria (Flip-Flop):
- La tabella delle eccitazioni della macchina definisce le funzioni necessarie per produrre gli ingressi opportuni di ogni bistabile
  - È ottenuta dalla tabella delle transizioni della macchina e da quella delle eccitazioni del bistabile scelto

*(Schema architetturale: come il modello generale, con evidenza sul blocco "Rete combinatoria derivata dalla Tabella delle Eccitazioni" che genera gli INGRESSI FLIP-FLOP a partire da stato presente e ingressi)*

---

### Costruzione della tabella delle eccitazioni — con FF-D

Con **FF-D**: `Tabella delle transizioni = Tabella delle eccitazioni` (poiché l'eccitazione D coincide col valore di Q* desiderato).

Tabella delle transizioni:
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 00/0 | 01/0 |
| 01 | 01/0 | 10/0 |
| 10 | 10/0 | 00/1 |

---

### Costruzione della tabella delle eccitazioni — con FF-T

Con **FF-T** (usando la tabella delle eccitazioni del FF-T: Q Q* → T dove T = Q⊕Q*):

Tabella delle eccitazioni FF-T:
| Q | Q* | T |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Tabella delle eccitazioni della FSM (T1T0):
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 00/0 | 01/0 |
| 01 | 00/0 | 11/0 |
| 10 | 00/0 | 10/1 |

---

### Costruzione della tabella delle eccitazioni — con FF-SR

Tabella delle eccitazioni FF-SR:
| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

Tabella delle eccitazioni della FSM (S1R1S0R0):
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 0-0-/0 | 0-10/0 |
| 01 | 0--0/0 | 1001/0 |
| 10 | -00-/0 | 010-/1 |

---

### Costruzione della tabella delle eccitazioni — con FF-JK

Tabella delle eccitazioni FF-JK:
| Q | Q* | J | K |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | - |
| 1 | 0 | - | 1 |
| 1 | 1 | - | 0 |

Tabella delle eccitazioni della FSM (J1K1J0K0):
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 0-0-/0 | 0-1-/0 |
| 01 | 0--0/0 | 1--1/0 |
| 10 | -00-/0 | -10-/1 |

---

### Passi della Sintesi di una FSM (vi) — Sintesi combinatoria

Sintesi ottimizzata sia della rete combinatoria che realizza la funzione di stato prossimo sia della rete combinatoria che realizza la funzione d'uscita.

**Esempio** (a partire dalla Tabella delle Eccitazioni FF-SR):

Tabella delle Eccitazioni (FF-SR):
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 0-0-/0 | 0-10/0 |
| 01 | 0--0/0 | 1001/0 |
| 10 | -00-/0 | 010-/1 |
| 11 | ----/- | ----/- |

**Tabella delle Verità risultante** (S1R1S0R0Z in funzione di Q1,Q0,X):
| Q1 | Q0 | X | S1 | R1 | S0 | R0 | Z |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | - | 0 | - | 0 |
| 0 | 0 | 1 | 0 | - | 1 | 0 | 0 |
| 0 | 1 | 0 | 0 | - | - | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | - | 0 | 0 | - | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | - | 1 |
| 1 | 1 | 0 | - | - | - | - | - |
| 1 | 1 | 1 | - | - | - | - | - |

(La riga 11 rappresenta la codifica mancante/non utilizzata → don't care) → si procede con la **Sintesi Combinatoria** (mappe di Karnaugh o Quine-McCluskey) per ottenere le espressioni di S1,R1,S0,R0,Z.

---

# Reti Logiche — Sintesi delle Reti Sequenziali Sincrone
## Esempio completo

### Specifiche

Una macchina sequenziale sincrona ha un ingresso x e un'uscita z. L'uscita z assume il valore 1 se e solo se sull'ingresso si sono presentati almeno due 0 seguiti da due 1 (l'uscita z va a 1 in corrispondenza del secondo 1 su x). In ogni altro caso z è uguale a 0. Il segnale di reset porta la macchina in uno stato dal quale va riconosciuta per intera la sequenza. Si sintetizzi la macchina e si faccia uso di **FF di tipo T** per i registri di stato.

**Considerazioni:**
- Dalle specifiche, la macchina da sintetizzare è una macchina di **Mealy**
- La macchina è un riconoscitore di sequenze nella forma **0(0)+11**
```
x = ..0011..
z = ..00010..
```

---

### Diagramma degli stati (costruzione incrementale)

- **A** (RST): stato iniziale — attesa sequenza da riconoscere
- **B:** primo 0 — A →(0/0)→ B, A →(1/0)→ A (self-loop)
- **C:** secondo 0 — B →(0/0)→ C, B →(1/0)→ A
- **D:** primo 1 dopo almeno due 0 — C →(1/0)→ D, C →(0/0)→ C (self-loop)
- **E:** secondo 1, sequenza riconosciuta — D →(1/1)→ E, D →(0/0)→ B

**Diagramma finale completo:**
- A →(0/0)→ B, A →(1/0)→ A
- B →(0/0)→ C, B →(1/0)→ A
- C →(0/0)→ C, C →(1/0)→ D
- D →(0/0)→ B, D →(1/1)→ E
- E →(0/0)→ B, E →(1/0)→ A

---

### Tabella degli stati

| | x=0 | x=1 |
|---|---|---|
| A (RST) | B/0 | A/0 |
| B | C/0 | A/0 |
| C | C/0 | D/0 |
| D | B/0 | E/1 |
| E | B/0 | A/0 |

---

### Tabella degli stati ridotta

Riduzione (banale): si osserva che **A = E** (stessi comportamenti in uscita per ogni ingresso):

| | x=0 | x=1 |
|---|---|---|
| A | B/0 | A/0 |
| B | C/0 | A/0 |
| C | C/0 | D/0 |
| D | B/0 | A/1 |

---

### Tabella delle transizioni

Codifica: A=00, B=01, C=10, D=11

| Q1Q0 | x=0 | x=1 |
|---|---|---|
| A=00 | 01/0 | 00/0 |
| B=01 | 10/0 | 00/0 |
| C=10 | 10/0 | 11/0 |
| D=11 | 01/0 | 00/1 |

---

### Tabella delle eccitazioni

Tabella delle eccitazioni del FF-T:
| Q | Q* | T |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Tabella delle eccitazioni della FSM (T1T0):
| Q1Q0 | x=0 | x=1 |
|---|---|---|
| 00 | 01/0 | 00/0 |
| 01 | 11/0 | 01/0 |
| 10 | 00/0 | 01/0 |
| 11 | 10/0 | 11/1 |

---

### Tabella delle verità

| Q1 | Q0 | X | T1 | T0 | Z |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 |

---

### Sintesi delle funzioni di eccitazione dell'uscita

Applicando le mappe di Karnaugh su T1, T0 e Z a partire dalla tabella delle verità sopra, si ottiene:

```
T1 = Q1Q0 + Q0X'
T0 = Q1'X' + Q1X + Q0X
Z  = Q1Q0X
```
-e 

---

# Reti Logiche — Riduzione degli stati per le macchine completamente specificate
## Introduzione

### Sintesi (richiamo del flusso)

La sintesi si svolge nei seguenti passi:
1. Realizzazione del diagramma degli stati a partire dalle specifiche informali del problema
2. Costruzione della tabella degli stati
3. **Riduzione del numero degli stati: ottimizzazione**
4. Costruzione della tabella delle transizioni — Assegnamento degli stati: Codice & codifica
5. Costruzione della tabella delle eccitazioni — Scelta degli elementi di memoria
6. Sintesi delle reti combinatorie

---

### Riduzione del numero degli stati

Il numero minimo di elementi di memoria (flip-flop) necessari a memorizzare tutti gli stati dell'insieme S è:
```
N_FF,min = ⌈log2 |S|⌉
```

Nel modello di una macchina a stati possono esistere **stati ridondanti**. L'identificazione ed eliminazione di tali stati comporta:
- Riduzione delle variabili di stato → minore numero di elementi di memoria
- Reti combinatorie meno complesse per λ e δ → minore numero di ingressi e di uscite; uso delle condizioni di indifferenza dovute all'utilizzo parziale delle configurazioni che possono codificare lo stato

**Esempio:** una macchina con 8 stati e 3 elementi di memoria, di cui 5 su 8 stati risultano ridondanti, si riduce a una macchina con **3 stati** e **2 elementi di memoria**:

| | In=0 | In=1 |
|---|---|---|
| a | b/0 | c/1 |
| b | a/0 | c/0 |
| b | b/0 | a/0 |
| - | -/- | -/- |

*(Nota: la riga ripetuta "b" nel materiale originale sembra un refuso di trascrizione delle slide animate; il concetto chiave è la riduzione da 8 a 3 stati)*

---

### Riduzione del numero degli stati — obiettivo

Lo scopo della riduzione del numero degli stati consiste nell'individuare la **macchina minima equivalente** a quella data:
- Funzionalmente equivalente alla macchina data
- Avente il minimo numero di stati

Il problema della riduzione del numero di stati non è unico:
- **Macchine completamente specificate:** identificazione di stati **indistinguibili** o **equivalenti**
- **Macchine non completamente specificate:** identificazione di stati **compatibili**

Inoltre, deve essere prevista l'**eliminazione degli stati non raggiungibili** dallo stato di reset, quando questo è specificato.

---

### Eliminazione degli stati irraggiungibili

In una macchina con reset non devono comparire stati **irraggiungibili** (non raggiungibili dallo stato di reset con alcuna sequenza di ingresso). Possono esserci quando:
- Non si è tenuto conto del reset nella costruzione della macchina
- Si è modificata una macchina già esistente

**Esempio:** diagramma con stati Rst, b, c, d, e — dove **b e d non sono raggiungibili** dallo stato Rst.

Tabella degli stati:
| | In=0 | In=1 |
|---|---|---|
| Rst | Rst/0 | c/0 |
| b | d/0 | Rst/1 |
| c | Rst/0 | e/0 |
| d | b/1 | e/1 |
| e | c/0 | Rst/0 |

---

### Eliminazione degli stati irraggiungibili — analisi

Gli stati irraggiungibili devono essere eliminati. Analisi di raggiungibilità per passi successivi a partire dallo stato Rst:
```
Rst -> {Rst; c}    1° passo
c   -> {Rst; e}    2° passo
e   -> {c; Rst}    3° passo
```
**Stati raggiungibili:** {Rst; c; e}. Gli stati **b** e **d** (irraggiungibili) vengono eliminati dalla tabella degli stati.

---

# Reti Logiche — Riduzione degli stati per le macchine completamente specificate
## Relazione di Equivalenza e minimizzazione degli stati

### Macchine equivalenti

Date due macchine completamente specificate M1 e M2, queste si dicono **equivalenti** se e solo se:
- Per ogni stato si di M1, esiste uno stato sj di M2 tale che, ponendo la macchina M1 in si e la macchina M2 in sj
- Applicando alle due macchine una qualunque sequenza di ingresso I
- Le due sequenze di uscita sono identiche
- … e viceversa per ogni stato di M2

Nella definizione di equivalenza:
- Sono considerate solo le relazioni ingresso-uscita
- Le due macchine possono avere un insieme di stati diverso e possono essere di diversa cardinalità

---

### Stati indistinguibili di una stessa macchina

Data una macchina completamente specificata, siano:
- **Iα** — una generica sequenza di ingresso ij, …, ik
- **Uα** — la sequenza d'uscita ad essa associata ottenuta attraverso λ
- **si, sj** — due generici stati

I due stati si e sj appartenenti ad S sono **indistinguibili** se:
```
Ua,i = λ(si, Iα) = λ(sj, Iα) = Ua,j     ∀ Iα
```
- Ponendo la macchina in si oppure sj e applicando una qualsiasi sequenza di ingresso, le uscite sono identiche
- L'indistinguibilità tra si e sj si indica con: **si ~ sj**

---

### Stati equivalenti di una stessa macchina

La relazione di indistinguibilità è una **relazione di equivalenza** e gode di tre proprietà:
- **Riflessiva:** si ~ si
- **Simmetrica:** si ~ sj ⟺ sj ~ si
- **Transitiva:** si ~ sj ∧ sj ~ sk ⟹ si ~ sk

Due stati indistinguibili sono equivalenti e possono essere sostituiti con un solo stato. In generale, un gruppo di stati tra loro equivalenti può essere raggruppato in un'unica **classe di equivalenza**. L'insieme delle classi di equivalenza determina l'insieme degli stati della macchina minima equivalente.

---

### Riduzione del numero degli stati: partizione di equivalenza

Una partizione di equivalenza si definisce tale perché:
- Due stati appartengono alla **stessa classe** se e solo se sono equivalenti
- Due stati appartengono a **classi diverse** se e solo se non sono equivalenti
- L'insieme S si dice partizionato nelle m classi C1, …, Cm se:
```
C1 ∪ C2 ∪ ... ∪ Cm = S
Ci ∩ Cj = ∅   ∀ i,j : i ≠ j
```

Una macchina M è **minima** se non esiste nel suo insieme degli stati nessuna coppia di stati equivalenti.

*(Schema grafico: esempio di quattro stati a,b,c,d dove alcuni vengono raggruppati in un'unica classe)*

---

### Identificazione degli stati equivalenti

La definizione di indistinguibilità tra stati è di difficile applicabilità poiché richiederebbe di considerare tutte le sequenze di ingresso (a priori infinite). Si ricorre ad una **regola iterativa introdotta da Paull–Unger**:

Due stati si e sj appartenenti ad S sono indistinguibili se e solo se, per ogni simbolo di ingresso ia:
- **λ(si,ia) = λ(sj,ia)** — le uscite sono uguali per ogni simbolo di ingresso
- **δ(si,ia) ~ δ(sj,ia)** — gli stati prossimi sono indistinguibili

---

### Identificazione degli stati equivalenti (I) — tre condizioni

Applicando la regola di Paull–Unger agli stati di una macchina, si possono ottenere tre condizioni:

1. **si ✗ sj** — si e sj **non sono equivalenti**
   - Se i simboli d'uscita sono diversi e/o
   - Se gli stati prossimi sono già stati verificati come distinguibili
2. **si ~ sj** — si e sj **sono equivalenti**
   - Se i simboli di uscita sono uguali **e**
   - Se gli stati prossimi sono già stati verificati come indistinguibili
3. **si ~ sj se sk ~ sh** (vincolo)
   - Se i simboli di uscita sono uguali **e**
   - Se gli stati prossimi (sk e sh) non sono ancora stati verificati come indistinguibili

---

### Identificazione degli stati equivalenti (II) — vincoli circolari

Poiché gli insiemi S ed I hanno cardinalità finita, dopo un numero finito di passi ci si troverà a risolvere i vincoli per ogni coppia si e sj. Esistono casi di **vincoli circolari** che non vengono risolti:
- L'indistinguibilità di una coppia di stati è vincolata dall'indistinguibilità della stessa coppia di stati
- L'indistinguibilità di una coppia è vincolata all'indistinguibilità di un'altra coppia e viceversa
- L'indistinguibilità di una coppia è vincolata ad una più lunga catena: `si~sj -> sk~sh -> … -> si~sj`

In questi casi la relazione di indistinguibilità è considerata **soddisfatta per tutte le coppie coinvolte**.

---

### Tabella delle implicazioni

Le relazioni di indistinguibilità o equivalenza possono essere identificate attraverso l'uso della **tabella delle implicazioni**. La tabella:
- Mette in relazione ogni coppia di stati
- È **triangolare** per la proprietà simmetrica e priva della diagonale principale per la proprietà riflessiva

**Esempio:**

Tabella degli stati:
| | In=0 | In=1 |
|---|---|---|
| a | a/1 | b/0 |
| b | c/0 | d/0 |
| c | c/0 | d/0 |
| d | d/1 | c/0 |

Struttura vuota della tabella delle implicazioni (triangolare, righe b,c,d × colonne a,b,c):

```
b |
c |
d |
  ------
    a  b  c
```

---

### Tabella delle implicazioni — compilazione

Guardando la tabella degli stati, si compila la tabella delle implicazioni analizzando tutte le coppie di stati. Ci si ferma quando per una iterazione non vengono più risolti vincoli. Le coppie rimaste con vincoli (o marcate `~`) sono equivalenti.

**Esempio (continuazione):**

```
b |  x
c |  x    ~
d |  bc   x    x
  ------------------
     a    b    c
```
(Legenda: `x` = coppia non equivalente; `~` = coppia equivalente; `bc` = coppia vincolata all'equivalenza di b,c)

Dopo la risoluzione dei vincoli (bc si risolve consultando la cella b-c, che è `~`, quindi anche a-d diventa `~`):

```
b |  x
c |  x    ~
d |  ~    x    x
  ------------------
     a    b    c
```

**Risultato:** a~d, b~c (le altre coppie sono distinguibili).

---

### Grafo di equivalenza

La partizione di equivalenza può essere visualizzata in forma grafica tramite il **grafo di equivalenza**:
- Un nodo per ogni stato
- Un arco tra ogni coppia di stati identificati come equivalenti

Una classe di equivalenza è un **sottografo completamente connesso** del grafo di equivalenza.

**Esempio:** grafo con nodi a,b,c,d — arco tra a-d e arco tra b-c (le due classi di equivalenza risultanti sono {a,d} e {b,c}).

---

### Tabella della macchina minima

Gli stati della macchina minima sono le **classi di equivalenza** individuate:
- Lo stato prossimo è lo stato che include l'insieme degli stati prossimi della classe considerata
- L'uscita è quella associata alle uscite della classe considerata

**Esempio (continuazione):** classi di equivalenza `s0 = {a,d}`, `s1 = {c,b}`

Tabella della macchina minima:
| | In=0 | In=1 |
|---|---|---|
| s0 | s0/1 | s1/0 |
| s1 | s1/0 | s0/0 |

---

# Reti Logiche — Riduzione degli stati per le macchine completamente specificate
## Un esempio complessivo

### Esercizio

Data la seguente macchina completamente specificata con 1 ingresso e una uscita, si trovi la macchina minima equivalente sapendo che lo stato **a** è lo stato di reset:

| | In=0 | In=1 |
|---|---|---|
| a (RST) | b/0 | c/0 |
| b | a/0 | e/0 |
| c | d/0 | f/1 |
| d | e/1 | a/0 |
| e | d/0 | f/1 |
| f | b/0 | e/0 |
| g | c/1 | a/0 |
| h | d/0 | f/1 |

---

### Esercizio — Analisi di raggiungibilità

Espansione a partire dallo stato di reset **a**:
```
a(RST) -> {b; c}
{b;c}   -> {a;e}{d;f}
{e;d;f} -> {d;f}{e;a}{b;e}
```
**Stati raggiungibili:** {a, b, c, d, e, f}
**Stati irraggiungibili:** {g, h} → vengono eliminati

Tabella degli stati (ridotta ai soli raggiungibili):
| | In=0 | In=1 |
|---|---|---|
| a (RST) | b/0 | c/0 |
| b | a/0 | e/0 |
| c | d/0 | f/1 |
| d | e/1 | a/0 |
| e | d/0 | f/1 |
| f | b/0 | e/0 |

---

### Esercizio — Costruzione della tabella delle implicazioni

Struttura iniziale della tabella delle implicazioni (righe b,c,d,e,f; colonne a,b,c,d,e):

```
b |  x     x
c |  x     x    x
d |  x     x    ~    x
e |  ~     x    x    x    x
f | (ce)  (ab)  x    x    x
   ------------------------
     a     b    c    d    e
```
(Legenda: `x` = distinguibili; `~` = equivalenti immediati; `(ce)` e `(ab)` = vincoli condizionati alla verifica dell'equivalenza delle coppie c-e e a-b rispettivamente)

---

### Esercizio — Propagazione delle equivalenze e delle non equivalenze

Si risolvono progressivamente i vincoli condizionati:
- La cella `(ce)` in posizione f-a diventa `~` (poiché la coppia c-e risulta equivalente)
- La cella `(ab)` in posizione f-b diventa `~` (poiché la coppia a-b risulta equivalente)

Tabella finale delle implicazioni:
```
b |  ~
c |  x    x
d |  x    x    x
e |  x    x    ~    x
f |  ~    ~    x    x    x
   ------------------------
     a    b    c    d    e
```

**Coppie equivalenti individuate:** a~b, c~e, f~a, f~b (quindi {a,b,f} formano un'unica classe), e c~e formano un'altra classe.

---

### Esercizio — Definizione della partizione di equivalenza

Dal grafo di equivalenza risultante si individuano le classi:
- **{a, b, f}** — sottografo completamente connesso
- **{c, e}** — coppia equivalente
- **{d}** — stato singolo, non equivalente a nessun altro

---

### Esercizio — Derivazione della tabella degli stati della macchina minima

Codificando le classi come nuovi stati (es. A = {a,b,f}, B = {c,e}, e mantenendo D = {d}), si ottiene la tabella della macchina minima:

| | In=0 | In=1 |
|---|---|---|
| A (RST) | A/0 | B/0 |
| B | D/0 | B/1 |
| D | B/1 | A/0 |

> **Nota:** l'ultima pagina del materiale originale presenta alcuni elementi grafici sovrapposti/di difficile interpretazione nella trascrizione automatica (inclusi riferimenti residui a stati "g" già eliminati in precedenza come irraggiungibili); la tabella qui riportata rappresenta la ricostruzione logica coerente con il procedimento illustrato nelle slide precedenti: la macchina originale a 6 stati raggiungibili (a,b,c,d,e,f) si riduce a **3 stati** nella macchina minima equivalente.
-e 

---

# Reti Logiche — Riduzione degli stati per le macchine non completamente specificate
## Introduzione

### Macchine non completamente specificate

Come per le reti combinatorie, anche nelle reti sequenziali esistono le **condizioni di indifferenza**. Per alcune configurazioni degli stessi ingressi e dello stato presente non sono specificati gli stessi stati prossimi e/o le configurazioni d'uscita.

**Esempio:**
| | 0 | 1 | |
|---|---|---|---|
| a | e/0 | a/0 | |
| b | d/0 | b/0 | |
| c | e/- | -/- | ← esempio di **transizione non possibile** |
| d | a/1 | a/1 | |
| e | a/- | b/- | ← esempio di **uscita non osservabile** |

---

### Riduzione del numero degli stati

La riduzione del numero degli stati è ricondotta alla individuazione di una macchina ridotta **compatibile** con quella data. Il metodo di riduzione è simile a quello per macchine completamente specificate, ma si basa sulla proprietà di **compatibilità** tra stati, invece che su quella di **indistinguibilità**.

*(Domanda guida: come tratto le condizioni di indifferenza?)*

---

### Sequenza di ingresso applicabile e stati compatibili

Una **sequenza di ingresso applicabile** a partire da uno stato si è tale se la funzione stato prossimo δ è specificata per ogni simbolo d'ingresso della sequenza, tranne al più l'ultimo.

Data una macchina non completamente specificata, due stati si e sj si dicono **compatibili** se:
- Partendo da si e da sj
- Usando ogni possibile sequenza di ingresso applicabile Iα
- Si ottengono le stesse sequenze d'uscita ovunque queste siano specificate

La compatibilità tra si e sj si indica con: **si ∨ sj**

---

### Compatibilità

La compatibilità è una relazione **meno forte** della indistinguibilità: **non è una relazione di equivalenza!**

Valgono le proprietà:
- **Riflessiva:** si ∨ si
- **Simmetrica:** se si ∨ sj allora sj ∨ si

**Non vale la proprietà transitiva!** Se si ∨ sj e sj ∨ sk può **non** essere si ∨ sk.

---

### Esempio (non transitività della compatibilità)

Date sequenze applicabili, si ∨ sj e sj ∨ sk ma **NON** si ∨ sk («stesse sequenze d'uscita ovunque queste siano specificate»):

| | T=0 | T=1 | T=2 | T=3 | T=4 | T=5 |
|---|---|---|---|---|---|---|
| Sequenza di uscita – si | 0 | 1 | - | 1 | 1 | 0 |
| Sequenza di uscita – sj | 0 | 1 | 1 | - | 1 | 0 |
| Sequenza di uscita – sk | 0 | - | - | 0 | 1 | 0 |

- Confrontando si e sj: nessun conflitto sui valori specificati → **si ∨ sj**
- Confrontando sj e sk: nessun conflitto sui valori specificati → **sj ∨ sk**
- Confrontando si e sk: al tempo T=3, si=1 mentre sk=0 → conflitto → **si ✗ sk** (non compatibili)

---

# Reti Logiche — Riduzione degli stati per le macchine non completamente specificate
## Compatibilità degli stati

### Stati Compatibili: Paull-Unger

La regola di Paull-Unger è stata estesa per trattare il caso delle macchine non completamente specificate. Due stati sono **compatibili** se e solo se, per ogni simbolo di ingresso iα, valgono entrambe le seguenti relazioni:
- **λ(si,iα) = λ(sj,iα)** — i valori di uscita sono identici se ambedue specificati; se uno o entrambi non sono specificati l'uguaglianza si ritiene soddisfatta
- **δ(si,iα) ∨ δ(sj,iα)** — gli stati prossimi sono compatibili se ambedue specificati; se uno o entrambi non sono specificati la compatibilità si ritiene soddisfatta

---

### Stati Compatibili: Paull-Unger (2)

L'analisi di tutte le coppie di stati può portare ad una delle tre condizioni:
1. **si ✗ sj** — stati **non compatibili**: se i simboli d'uscita sono diversi e/o se gli stati prossimi sono già stati verificati come non compatibili
2. **si ∨ sj** — stati **compatibili**: se i simboli d'uscita sono uguali e se gli stati prossimi sono lo stesso stato o sono gli stessi stati in considerazione (si e sj)
3. **Compatibilità condizionata:** insieme di coppie di stati che devono essere (e rimanere) compatibili affinché la coppia in oggetto sia compatibile

---

### Tabella delle implicazioni

Le relazioni di compatibilità si identificano con la **tabella delle implicazioni**, costruita come nel caso della indistinguibilità.
- L'analisi della tabella consente di propagare le **incompatibilità** (distinguibilità), ma **non** di risolvere i vincoli di compatibilità condizionata

---

### Grafo delle compatibilità

La relazione di compatibilità **non è transitiva**:
- Non si può concludere che le compatibilità siano soddisfatte se non si verifica una distinguibilità
- I vincoli di compatibilità vanno mantenuti per la costruzione del **grafo delle compatibilità**

Il grafo di compatibilità **non è necessariamente composto da partizioni disgiunte** come accadeva per quello di equivalenza.

---

### Classi di compatibilità

La riduzione del numero degli stati avviene attraverso l'analisi del grafo e la ricerca del numero minimo di **classi di compatibilità** che rispettano i vincoli. Esistono tre livelli:
- **Classi di compatibilità**
- **Classi di compatibilità prime**
- **Classi di massima compatibilità**

---

### Classe di compatibilità

Insieme di stati compatibili fra di loro **a coppie**. Sul grafo di compatibilità una classe di compatibilità è rappresentata da un **sottografo completo**.

**Esempio:** grafo con nodi a, b, c, d, e e archi (compatibilità a coppie): ab, ac, ae, bc, ce, cd, de.

**Classi di compatibilità:**
- Singoli stati: a, b, c, d, e
- Coppie: ab, ac, ae, bc, ce, cd, de
- Terne: abc, aec, dec

---

### Classe di compatibilità prime

È una classe di compatibilità per la quale non esiste alcun'altra classe di compatibilità che la ricopra interamente; laddove esista un'altra classe che la ricopra interamente, quest'ultima ha un insieme di vincoli che include in maniera stretta quelli della classe in esame.

**Classi di compatibilità PRIME** (stesso esempio): a, b, c, d, e; ab, ac, ae, bc, ce, cd, de; abc, aec, dec.

---

### Classe di massima compatibilità

È una classe di compatibilità per la quale non esiste alcun'altra classe che la ricopra interamente — cioè un **sottografo completo del grafo delle compatibilità non appartenente a nessun altro sottografo completo**.

Le classi di massima compatibilità **non generano una partizione** tra gli stati (non sono disgiunte).

**Classi di MASSIMA compatibilità** (stesso esempio): abc, aec, dec (le classi singole e le coppie sono "classi non coperte" da altre più grandi, quindi non sono di massima compatibilità se già incluse in abc/aec/dec).

---

### Insieme chiuso di classi di compatibilità

Gli stati ridotti sono derivati da un **sottoinsieme delle classi di compatibilità** in cui sono presenti tutti gli stati originali. Il sottoinsieme deve essere **chiuso**:
- Per ogni classe considerata, l'insieme degli stati futuri relativi ad ogni valore di ingresso è contenuto in una stessa classe (tutti i vincoli sono rispettati dai sottoinsiemi scelti)

**Esempio di insieme chiuso:** `(abc), (de)` — le classi abc e de coprono tutti gli stati {a,b,c,d,e} e rispettano i vincoli di compatibilità (chiuso).

**Esempio di insieme NON chiuso:** `(ab), (ced)` — non tutti i vincoli richiesti dalle transizioni sono rispettati da queste classi.

---

### Tabella degli stati della macchina ridotta

Il problema della minimizzazione del numero di stati di una macchina non completamente specificata equivale a:
> Trovare il più piccolo insieme chiuso di classi di compatibilità che copre tutti gli stati della macchina

Gli stati ridotti sono le classi di compatibilità individuate. Per ogni nuovo stato:
- Lo stato prossimo è composto dallo stato che include l'insieme degli stati prossimi della classe considerata
- L'uscita è quella associata alle uscite della classe considerata

**Esempio:**

Insieme chiuso di classi: s0={a,b,c}, s1={d,e}

Tabella degli stati ridotta:
| | 0 | 1 |
|---|---|---|
| s0 | s1/0 | s0/0 |
| s1 | s0/1 | s0/1 |

---

### Tabella degli stati della macchina ridotta — casi particolari

**Caso 1 — Uscite o stati prossimi non specificati:** si mantengono le condizioni di indifferenza.

**Esempio:**
```
s0 = {X,Y}, s1 = {Z,K}, s2 = {Z,V}
```
Se sia X che Y hanno uscita non specificata per l'ingresso 0, la riga risultante S0 mantiene il don't care: `S0: (0)→ -/1, (1)→ ?/-`

**Caso 2 — Stato della macchina originaria presente in più classi di compatibilità:** è **arbitrario** scegliere la classe a cui appartiene, in caso sia l'unico stato prossimo specificato nella tabella originaria.

**Esempio:** se lo stato prossimo Z appartiene sia a s1 che a s2, e nella tabella originale è l'unico stato prossimo specificato per una data transizione, si può scegliere arbitrariamente **s1 oppure s2** come stato prossimo nella tabella ridotta: `S0: (1)→ {s1 o s2}/-`

---

### Eliminazione degli stati irraggiungibili (caso non completamente specificato)

Anche per le macchine non completamente specificate gli stati irraggiungibili devono essere eliminati. Gli stati sono definiti irraggiungibili se non sono raggiungibili dallo stato di reset con alcuna sequenza di ingresso applicabile.
- L'analisi di raggiungibilità si interrompe quando si incontra una transizione non specificata

**Esempio:**

| | In=0 | In=1 |
|---|---|---|
| Rst | b/0 | c/0 |
| b | e/0 | -/1 |
| c | Rst/0 | c/- |
| d | b/- | e/1 |
| e | c/0 | Rst/0 |

```
Rst  -> {b;c}         1° passo
{b;c} -> {e;-}{Rst;c}  2° passo
e    -> {c;Rst}        3° passo
```
**Stati raggiungibili:** {Rst, b, c, e}. Lo stato **d** (irraggiungibile) viene eliminato.

---

# Reti Logiche — Riduzione degli stati per le macchine non completamente specificate
## Identificazione delle classi di massima compatibilità

### Insieme chiuso di classi di compatibilità

Per trovare la macchina compatibile minima è necessario ricorrere ad **algoritmi esaustivi**. La macchina minima può **non essere unica**.

Esistono anche tecniche non esaustive ed **euristiche** che consentono di identificare un insieme ridotto e chiuso di classi che copre la macchina data. Uno di questi si basa sull'uso diretto delle **classi di massima compatibilità**:
- L'insieme di tutte le classi di massima compatibilità è **chiuso** e copre l'insieme S degli stati
- La soluzione porta ad un numero di stati possibilmente inferiore di quello della macchina di partenza
- La soluzione **non è necessariamente quella minima**

---

### Ricerca delle classi di massima compatibilità (I)

La definizione delle classi di massima compatibilità può avvenire individuando direttamente sul grafo tutti i **più grandi sottografi completi**.

**Esempio (stesso grafo di compatibilità a,b,c,d,e con archi ab,ac,ae,bc,ce,cd,de):**

**Classi di massima compatibilità:**
- {a,b,c} — vincolata a {(d,e)}
- {a,c,e} — vincolata a {(a,b);(b,c)}
- {c,d,e} — vincolata a {(a,b);(a,e);(a,c);(b,c)}

---

### Ricerca delle classi di massima compatibilità (II)

Lavorare direttamente sul grafo non è un approccio che scala con la sua dimensione. Uno dei metodi algoritmici che usa la tabella delle implicazioni è quello basato sulla costruzione dell'**albero dei compatibili massimi**.

---

### Albero dei compatibili massimi — costruzione

La radice dell'albero è costituita da **tutti gli stati** della macchina (elencati secondo l'ordine presente nella tabella delle implicazioni): `abcde`

**Passo 1:** si analizza il primo stato a sinistra contenuto nella radice (es. `a`). Dalla radice vengono costruiti 2 nuovi nodi:
- A sinistra: tutti gli stati della radice **tranne** lo stato corrente → `bcde`
- A destra: lo stato in esame e tutti i successivi ad esso compatibili (dedotti dalla colonna corrispondente nella tabella delle implicazioni) → `abce`

**Passo successivo:** si procede analizzando gli stati uno alla volta secondo l'ordine della tabella delle implicazioni. Ogni stato (ad eccezione dell'ultimo) genera un livello dell'albero. Ad ogni livello vengono generati 2 nuovi nodi:
- A sinistra: tutti gli stati del nodo di partenza **tranne** lo stato corrente
- A destra: tutti gli stati del nodo di partenza già analizzati, lo stato in esame, e tutti i successivi ad esso compatibili

Se lo stato corrente non è contenuto nel nodo in esame, esso viene propagato al livello successivo senza generare nuovi nodi.

**Regole di terminazione:**
- Ogni nodo è costituito da un elenco di stati possibilmente compatibili: la compatibilità è già verificata con tutti gli stati fino a quello in esame, e deve essere ancora verificata con i successivi
- Se un nodo è costituito da stati **tutti già analizzati** (tranne al più l'ultimo), l'analisi relativa a quel nodo è terminata e il nodo è una **foglia** dell'albero → tale nodo costituisce una **classe di massima compatibilità**
- Se un nodo è costituito da un insieme di stati **già compresi** in un altro nodo dello stesso livello o in un nodo foglia già trovato, il nodo può essere **eliminato** e il ramo viene tagliato
- L'algoritmo termina quando sono stati analizzati tutti gli stati tranne uno. Tutti i **nodi foglia** costituiscono le classi di massima compatibilità

**Sviluppo dell'esempio** (schematico, dalla radice `abcde`):
```
abcde
├── (elimina a) → bcde
│                  ├── (elimina b) → cde
│                  │                  ├── (elimina c) → de       [foglia? verificare]
│                  │                  └── (con c) → ce → cde     [ramo]
│                  └── (con b) → bc                    [foglia: bc]
└── (con a) → abce
              ├── (elimina b) → ace
              │                 ├── (elimina c) → ae → ace       [ramo]
              │                 └── (con c) → ac → ace           [ramo]
              └── (con b) → abc                        [foglia: abc]
```
(La struttura esatta dei rami dipende dalla tabella delle implicazioni della macchina specifica; il procedimento generale è quello sopra descritto.)

**Foglie risultanti (classi di massima compatibilità):** ad esempio `cde`, `bc`, `ace`, `abc` (a seconda dell'esempio specifico trattato).

---

### Tabella degli stati della macchina ridotta (esempio finale)

**Classi di massima compatibilità individuate:**
- S0 = {a,b,c}
- S1 = {a,c,e}
- S2 = {c,d,e}

Tabella degli stati originale:
| | 0 | 1 |
|---|---|---|
| a | e/0 | a/0 |
| b | d/0 | b/0 |
| c | e/- | c/- |
| d | a/1 | a/1 |
| e | a/- | b/- |

Tabella degli stati ridotta (usando le classi di massima compatibilità):
| | 0 | 1 |
|---|---|---|
| S0 | S2/0 | S0/0 |
| S1 | S1/0 | S0/0 |
| S2 | S1/1 | S0/1 |

> Questo esempio mostra come l'uso delle classi di massima compatibilità **non sempre porti alla forma minima**: come visto in precedenza, esisteva anche una soluzione con solo **2 stati**, S0={a,b,c} e S1={d,e}, che è quindi più compatta della soluzione a 3 stati ottenuta con l'approccio delle classi di massima compatibilità.
-e 

---

# Reti Logiche — Dispositivi Programmabili

### Logiche programmabili

Sono dispositivi hardware che mettono a disposizione componenti logici più o meno complessi che possono essere connessi tra loro (programmazione delle connessioni) a seconda delle esigenze di progetto. Dispongono di:
- Componenti logici (Porte logiche, Flip-flop, Buffer…)
- Linee di connessione

**Tipologie di dispositivi programmabili:**
- Dispositivi logici programmabili a 2 livelli:
  - **ROM** (Read-Only Memory)
  - **PLA** (Programmable Logic Array)
  - **PAL** (Programmable Array Logic)
- **CPLD**
- **FPGA**

---

### Modalità di programmazione

- **Programmabili una sola volta (One-Time Programmable - OTP):** durante la fase non attiva del dispositivo (Fuse/antifuse)
- **Riprogrammabili (Reprogrammable):** durante la fase non attiva del dispositivo (E²PROM, SRAM-based)
- **Riconfigurabili (Reconfigurable):** durante la fase attiva del dispositivo (SRAM-based)

---

### Logiche programmabili a 2 livelli

Funzioni a 2 livelli del tipo SOP a n ingressi e m uscite: `fi = fi(x1, x2, ..., xn)` con `i={1,2,...,m}`

Dispongono di:
- Un numero di ingressi fissato
- Un numero di uscite fissato
- Un **piano AND**, per la costruzione dei mintermini o degli implicanti
- Un **piano OR**, per la somma dei mintermini o degli implicanti
- Buffer di ingresso e di uscita (per ragioni elettriche e funzionali)

Schema generale: Ingresso (x1..xn) → Input Buffers → **Piano AND** → **Piano OR** → Output Buffers → Uscita (f1..fm)

---

### Logiche programmabili a 2 livelli — confronto ROM/PLA/PAL

- **Read-Only Memory (ROM):**
  - Piano AND **fissato** — implementa tutti i possibili mintermini (decoder)
  - Piano OR **adattabile**
- **Programmable Logic Array (PLA):**
  - Piano AND **programmabile** — è dato il numero di termini prodotto generabili, si programmano solo i mintermini/implicanti necessari
  - Piano OR **programmabile**
- **Programmable Array Logic (PAL):**
  - Piano AND **programmabile** — come sopra
  - Piano OR **fissato** — ogni funzione (OR) può essere costruita solo con un certo sottoinsieme (cablato) di termini prodotto

---

### Read-Only Memory (ROM)

Una Memoria a Sola Lettura (ROM) implementa la **prima forma canonica** (Somma di Prodotti - SOP) di m funzioni di uscita a n ingressi.

In una ROM, ad una configurazione di ingresso, denominata **indirizzo**, è associata una configurazione di uscita, denominata **parola**.

Schema: Configurazione delle variabili di ingresso (x1..xn) → **Decodificatore degli Indirizzi** (Piano AND Fissato) → Parola selezionata (= mintermine) → **Piano OR programmabile** → Parola (contenuto della) = valore delle funzioni f1..fm in corrispondenza del mintermine.

> **METODO DI SINTESI: seleziono i mintermini di cui ho bisogno!**

---

### ROM: decodificatore degli indirizzi

Il **decodificatore degli indirizzi** (Address decoder) nelle memorie ROM realizza tutti i **2ⁿ mintermini**, dove n sono le variabili di ingresso xi.
- Gli ingressi sono le variabili xi
- Una ed una sola uscita è attiva alla volta; le uscite del decoder sono tutti i mintermini costruiti a partire dalle variabili di ingresso

**Esempio:** decodificatore a 3 ingressi (x1,x2,x3) → 2³=8 uscite (righe da 0 a 2ⁿ-1); con x1x2x3=111 l'unica uscita attiva è quella corrispondente al mintermine 111.

---

### ROM: piano AND e decodificatore degli indirizzi

Schema logico del piano di AND che implementa l'Address Decoder (rappresentazione semplificata a croce: ogni croce indica quali variabili sono coinvolte, il tipo di porta indica schematicamente come tali variabili sono collegate tra loro).

Esempio con 3 variabili (a,b,c) e relativi complementi (Ia, Ia', Ib, Ib', Ic, Ic') che alimentano 8 linee AND, generando gli 8 mintermini (da 000 a 111, m0..m7) → **Address Decoder**.

---

### ROM: schema logico

Schema logico di una ROM a **3 ingressi e 4 uscite** (non programmata): ingressi x1,x2,x3 → **Address Decoder** → 8 mintermini (000..111) → **Piano OR** (con **Connessioni Programmabili**) → uscite f1, f2, f3, f4.

---

### ROM: Esempio 1

Si realizzi usando una ROM la funzione **f1 = a + c**

1. **Primo passo:** portarla in forma canonica → `f1 = a'b'c + a'bc + ab'c' + ab'c + abc' + abc`
2. **Secondo passo:** costruire la tabella delle verità
3. **Terzo passo:** selezionare i mintermini necessari per f1

| abc | f1 |
|---|---|
| 000 | 0 |
| 001 | 1 |
| 010 | 0 |
| 011 | 1 |
| 100 | 1 |
| 101 | 1 |
| 110 | 1 |
| 111 | 1 |

Schema: a,b,c → Piano AND (fissato, genera gli 8 mintermini 000..111) → Piano OR (programmabile, seleziona i mintermini 001,011,100,101,110,111) → f1

---

### ROM: Esempio 2

Si realizzi usando una ROM la funzione a più uscite:
```
f1 = ab + ac' + a'b'c
f2 = ab + ac + a'b'c
```

**Soluzione:**
1. Prima forma canonica della funzione a più uscite:
```
f1 = abc + abc' + ab'c' + a'b'c
f2 = abc + abc' + ab'c + a'b'c
```
2. Tabella della verità della funzione a più uscite:

| abc | f1 | f2 |
|---|---|---|
| 000 | 0 | 0 |
| 001 | 1 | 1 |
| 010 | 0 | 0 |
| 011 | 0 | 0 |
| 100 | 1 | 0 |
| 101 | 0 | 1 |
| 110 | 1 | 1 |
| 111 | 1 | 1 |

---

# Reti Logiche — Dispositivi Programmabili
## PLA, PAL e dispositivi avanzati

### Programmable Logic Array (PLA)

Un Array Logico Programmabile (PLA) consente di implementare una somma di prodotti espressa in forma **minima** a due livelli (somma di implicanti). *(Nota: l'estensione a forme non minime è naturale.)*

In generale una PLA è definita da: numero di ingressi (n° variabili delle funzioni), numero dei termini prodotto generabili, numero di uscite (n° di funzioni realizzabili).

Schema: ingressi (x1..xn) → **Piano AND programmabile** → termini prodotto → **Piano OR programmabile** → uscite (f1..fm)

> **METODO DI SINTESI: generare il minor numero di implicanti da selezionare nel piano OR!**

---

### Programmable Logic Array (PLA): schema logico

Schema logico di una PLA a **3 ingressi, 2 uscite, 4 termini prodotto** (non programmata): a,b,c (e complementi Ia,Ia',Ib,Ib',Ic,Ic') → **Piano AND** (con Connessioni Programmabili) → 4 termini prodotto (P1..P4) → **Piano OR** → uscite f1, f2.

---

### PLA: Esempio

Realizzazione delle funzioni:
```
f1 = ab + ac' + a'b'c
f2 = ab + ac + a'b'c
```

**Formato PLA** (righe = termine prodotto codificato come abc con `-` per "non coinvolto", colonne = presenza nelle uscite f1,f2):
```
11-  11
1-0  10
1-1  01
001  11
```

**Prodotti:**
```
P1 = ab
P2 = ac
P3 = ac'
P4 = a'b'c
```

**Somme:**
```
f1 = P1 + P3 + P4
f2 = P1 + P2 + P4
```

*(La pagina successiva del materiale mostra lo schema circuitale della PLA programmata secondo questi valori, con il piano AND che genera P1..P4 e il piano OR che li combina per f1 e f2.)*

---

### Programmable Array Logic (PAL)

Un Array Programmabile Logico (PAL) consente di implementare una somma di prodotti espressa in forma minima a due livelli (somma di implicanti). PLA e PAL coprono lo stesso spazio d'applicazione.

In generale una PAL è definita da: numero di ingressi, numero dei termini prodotto generabili, numero di uscite.
- Il piano OR fissato nasce da un trade-off tra il numero di ingressi per OR e il numero di OR

Schema: ingressi (x1..xn) → **Piano AND programmabile** → termini prodotto → **Piano OR fissato** → uscite (f1..fm)

> **METODO DI SINTESI: generare il minor numero di implicanti da selezionare secondo il piano degli OR**

---

### PAL: schema logico

Schema logico di una PAL a **3 ingressi, 4 termini prodotto, 2 uscite** (non programmata): a,b,c (e complementi) → **Piano AND** (Connessioni Programmabili) → P1..P4 → **Piano OR** (Connessioni **Fisse**) → f1, f2.

---

### PLA e PAL — confronto

- Nelle **PLA**, le uscite possono **condividere** termini prodotto
- Nelle **PAL**, le uscite **non possono condividere** termini prodotto e inoltre il numero di ingressi alle porte OR è fissato
  - Il piano OR fissato può implicare comunque una realizzazione multilivello

A pari funzionalità da implementare:
- La sezione AND di una PAL deve essere **più grande** (termini prodotto replicati) di quella di una PLA
- Le **PLA sono più lente** delle PAL a causa della programmabilità della sezione OR

---

### PAL: Esempio 1

Realizzazione tramite una PAL (a 3 ingressi, 6 termini prodotto, OR a 3 ingressi, 2 uscite) delle funzioni:
```
f1 = ab + ac' + a'b'c
f2 = ab + ac + a'b'c
```

**Prodotti:**
```
P1 = ab       P4 = ab
P2 = ac'      P5 = ac
P3 = a'b'c    P6 = a'b'c
```

**Formato PAL:**
```
11-  10
1-0  10
001  10
11-  01
1-1  01
001  01
```

**Somme:**
```
f1 = P1 + P2 + P3
f2 = P4 + P5 + P6
```

*(Nota: poiché nella PAL le uscite non condividono termini prodotto, P3 = a'b'c e P6 = a'b'c sono lo stesso termine logico ma replicato fisicamente due volte, una per ciascuna uscita.)*

---

### PAL: Esempio BIS — OR a 2 ingressi

**Domanda:** e se fossero disponibili solo OR a **2 ingressi**?

In tal caso, per realizzare somme con più di 2 termini, è necessario introdurre **variabili intermedie** (TMP1, TMP2) che vengono retroazionate come ulteriori ingressi al piano AND.

**Risultato:** è necessaria una **PAL con 5 ingressi primari, 4 uscite e 8 prodotti** per realizzare lo stesso esempio con OR a soli 2 ingressi (rispetto ai 3 ingressi per OR e 6 prodotti del caso precedente).

---

### PLA e PAL Avanzate

Lo schema base mostrato consente di realizzare solo **reti combinatorie a due livelli**. Questo limite è superato:
- **Introducendo delle linee di retroazione:** permette di implementare reti combinatorie **multilivello a più uscite**
- **Introducendo elementi di memoria (bistabili):** permette di implementare **macchine sequenziali sincrone** in cui la parte combinatoria è costituita da una rete multilivello a più uscite

---

### PLA avanzate: rete multilivello — esempio

Esempio di implementazione tramite PLA di una rete combinatoria multilivello a più uscite, con ingressi A,B,C,D,E e uscite Y,Z:

```
v3 = !D + !C
v1 = !v3 + !B
v4 = !E + !v3
v2 = !C + !A
Y  = !v1 + !v2
Z  = !v4 + !v1
```

**Funzioni da realizzare (piano OR):**
```
v1 = !v3 + !B
v2 = !C + !A
v3 = !D + !C
v4 = !E + !v3
Y  = !v1 + !v2   (uscita)
Z  = !v4 + !v1   (uscita)
```

**Termini prodotto da realizzare (piano AND):**
```
p1 = !A       p6 = !v1
p2 = !B       p7 = !v2
p3 = !C       p8 = !v3
p4 = !D       p9 = !v4
p5 = !E
```

---

### PLA: rete multilivello — esempio (schema completo)

Schema circuitale: ingressi A,B,C,D,E → **Piano AND Diretto e con Retroazione** (genera p1..p5 dagli ingressi diretti, e p6..p9 dai segnali retroazionati v1..v4) → **Piano OR** (combina i termini prodotto per generare v1,v2,v3,v4 e le uscite finali Y,Z) → le uscite intermedie v1..v4 vengono **retroazionate** in ingresso al piano AND per essere riutilizzate nei livelli successivi della rete multilivello.

---

### PLA e PAL Avanzate: struttura generale

Struttura logica dei dispositivi avanzati basati su PLA/PAL con retroazione e bistabili:

```
Primary Inputs ──┐
Feed-back Input ─┤→ Piano AND (Diretto e con Retroazione) → Piano OR → fi
                                                                          │
                                                                          ▼
                                                              Cella di uscita:
                                                              fi → D Q (FF) → Q'
                                                              │         │
                                                         Output enable  Output select
                                                              │         │
                                                              └── Feed-back ──┘
                                                        (Clock)
```

La cella di uscita include un Flip-Flop D (con ingresso di Clock), un multiplexer di selezione dell'uscita (Output select) tra il valore combinatorio e quello registrato, e un buffer a tre stati (Output enable) per l'uscita finale; il segnale Q (o la stessa uscita) può essere retroazionato (Feed-back) verso il piano AND.

---

### Complex Programmable Logic Devices (CPLD)

I Dispositivi Logici Programmabili Complessi (CPLD) sono una evoluzione delle PLA e PAL.

Sono caratterizzati da:
- Connessioni globali
- Logica concentrata

Rispetto a PAL e PLA:
- Hanno dimensioni molto maggiori
- Sono costituiti da celle più complesse
- Consentono di ottenere prestazioni più elevate
- Hanno una struttura più regolare e facilmente programmabile

---

### Complex Programmable Logic Devices — Esempio

**Esempio:** Cella logica della **Xilinx XC9500**.

Struttura: Ingresso (36 linee) → **Allocatore dei termini prodotto** → Flip-Flop (FF), con segnali globali di **Set/Reset Globale** e **Clock Globale** (Set, Clock, Reset) → Uscita.

---

### General FPGA Layout

Una FPGA è composta da:
- **LEs (Logic Elements):** eseguono la logica
- **IOEs (Input/Output Elements):** interfacciano con il mondo esterno
- **Programmable interconnection:** connette LE e IOE
- Alcune FPGA includono altri blocchi funzionali come **moltiplicatori** e **RAM**

---

### LE: Logic Element

Un Logic Element (esempio: Altera/Intel Cyclone IV LE) è composto da:
- **LUT (Look-Up Table):** eseguono la logica combinatoria
- **Flip-flop:** eseguono la logica sequenziale
- **Multiplexer:** connettono LUT e flip-flop
-e 

---

TUTTI I 15 FILE COMPLETATI
