#ReL 
# Reti Logiche — Reti Sequenziali Sincrone
## Introduzione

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
- **I – Alfabeto di Ingresso:** insieme finito dei simboli di ingresso ($n$ linee → $2^n$ simboli)
- **U – Alfabeto d'Uscita:** insieme finito dei simboli d'uscita ($m$ linee → $2^m$ simboli)
- **S – Insieme degli Stati:** insieme finito e non vuoto degli stati, che include lo stato di reset
- **δ – Funzione stato prossimo** (δ: S×I → S): definisce l'evoluzione della macchina in risposta agli eventi in ingresso
- **λ – Funzione d'uscita:** genera il simbolo d'uscita in funzione dello stato presente e del simbolo di ingresso (Macchina di Mealy), o del solo stato presente (Macchina di Moore)

---

### Macchine di Mealy e Macchine di Moore

**Macchine di Mealy:**
- L'uscita dipende dallo stato presente e dall'ingresso: $\lambda : S\cdot I \to U$
- Risposta della macchina quando, trovandosi in un certo stato presente, riceve un simbolo di ingresso

**Macchine di Moore:**
- L'uscita dipende dallo stato presente: $\lambda: S \to U$
- La funzione di uscita costituisce la risposta della macchina associata allo stato in cui si trova

==È possibile trasformare una macchina di **Mealy** in una macchina di **Moore** equivalente, e viceversa.==

---

# Reti Logiche — Reti Sequenziali Sincrone
## Modello

### Architettura generale: Modello di Huffman

Schema generale: ingressi $x_{1}\dots x_{n}$ entrano in una **Rete Combinatoria** (che realizza $\delta$ e $\lambda$) insieme allo stato presente $S_{t}$ (variabili $y_{1}\dots y_{k}$, uscite dei Flip-Flop $FF_{1}\dots FF_{k}$); la rete produce le uscite $z_{1}\dots z_{n}$ e lo stato prossimo $S_{t+1}$ (variabili $Y_{1}\dots Y_{k}$), che tramite il segnale di **Clock** viene caricato nei registri di stato ($FF_1 \dots FF_k$), richiudendo l'anello di retroazione.

> **Nota:** l'ingresso dei registri di stato è lo stato prossimo solo nel caso di bistabili di tipo D.

---

### Architettura generale: Macchina di Mealy

Come il modello di Huffman, ma con la rete combinatoria suddivisa esplicitamente in due blocchi distinti:
- **Rete Combinatoria $\lambda$:** riceve ingressi $x_1 \dots x_{n}$ **e** stato presente $y_{1}\dots y_{k}$ → produce le uscite $z_{1}\dots z_{n}$
- **Rete Combinatoria $\delta$:** riceve ingressi $x_{1}\dots x_{n}$ e stato presente $y_{1}\dots y_{k}$ → produce lo stato prossimo $Y_{1}\dots Y_{k}$

Entrambe le reti alimentano gli stessi registri di stato ($FF_{1}\dots FF_{k}$) sincronizzati dal Clock.

---

### Architettura generale: Macchina di Moore

Come sopra, ma la **Rete Combinatoria $\lambda$** riceve **solo** lo stato presente $y_{1}\dots y_{k}$ (non gli ingressi) per produrre le uscite $z_{1}\dots z_{n}$. La **Rete Combinatoria $\delta$** riceve invece sia gli ingressi $x_{1}\dots x_{n}$ sia lo stato presente $y_{1}\dots y_{k}$ per produrre lo stato prossimo $Y_{1}\dots Y_{k}$.

---

### Sintesi della rete sequenziale

La sintesi comportamentale di una rete sequenziale consiste nella:
- Identificazione delle funzioni $\delta$ e $\lambda$.
- Sintesi della rete combinatoria che le realizza.

I registri di stato sono costituiti da **Flip-Flop**. I flip-flop D sono quelli usati più comunemente ma non sono gli unici. La sintesi della funzione di stato prossimo δ dipende dal tipo di bistabili utilizzati.

---

### Architettura generale (dipendenza dal tipo di bistabile)

La funzione $\delta$ dipende dai bistabili utilizzati: un blocco **FUNZIONI $\delta$;$\lambda$** produce, oltre allo stato prossimo/uscite, gli **INGRESSI FLIP-FLOP** necessari per realizzare la transizione desiderata.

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
