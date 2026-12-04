#ReL 
# Riduzione degli stati per le macchine completamente specificate
## Introduzione

### Sintesi (richiamo del flusso)

La sintesi si svolge nei seguenti passi:
1. Realizzazione del diagramma degli stati a partire dalle specifiche informali del problema
2. Costruzione della tabella degli stati
3. **Riduzione del numero degli stati: ottimizzazione**
4. Costruzione della tabella delle transizioni - Assegnamento degli stati: Codice & codifica
5. Costruzione della tabella delle eccitazioni - Scelta degli elementi di memoria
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

# Riduzione degli stati per le macchine completamente specificate
## Relazione di Equivalenza e minimizzazione degli stati
### Macchine equivalenti

Date due macchine completamente specificate $M_{1}$ e $M_{2}$, queste si dicono **equivalenti** se e solo se:
- Per ogni stato $s_{i}$ di $M_{1}$, esiste uno stato $s_{j}$ di $M_{2}$ tale che, ponendo la macchina $M_{1}$ in $s_{i}$ e la macchina $M_{2}$ in $s_{j}$
- Applicando alle due macchine una qualunque sequenza di ingresso $I$
- Le due sequenze di uscita sono identiche
- … e viceversa per ogni stato di $M_{2}$

Nella definizione di equivalenza:
- Sono considerate solo le relazioni ingresso-uscita
- Le due macchine possono avere un insieme di stati diverso e possono essere di diversa cardinalità

---

### Stati indistinguibili di una stessa macchina

Data una macchina completamente specificata, siano:
- $I \alpha$ — una generica sequenza di ingresso $i_{j}, \dots, i_{k}$
- $U\alpha$ — la sequenza d'uscita ad essa associata ottenuta attraverso $\lambda$
- $s_{i}, s_{j}$ — due generici stati

I due stati $s_{i}$ e $s_{j}$ appartenenti ad $S$ sono **indistinguibili** se:
```
Ua,i = λ(si, Iα) = λ(sj, Iα) = Ua,j     ∀ Iα
```
- Ponendo la macchina in $s_{i}$ oppure $s_{j}$ e applicando una qualsiasi sequenza di ingresso, le uscite sono identiche
- L'indistinguibilità tra $s_{i}$ e $s_{j}$ si indica con: $s_{i} \textasciitilde s_{j}$

---

### Stati equivalenti di una stessa macchina

La relazione di indistinguibilità è una **relazione di equivalenza** e gode di tre proprietà:
- **Riflessiva:** $s_{i} \textasciitilde~ s_{i}$
- **Simmetrica:** $s_{i} \textasciitilde s_{j} \implies s_{j} \textasciitilde s_{i}$
- **Transitiva:** $s_{i} \textasciitilde s_{j} \land s_{j} \textasciitilde s_{k} ⟹ s_{i} \textasciitilde s_{k}$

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

Due stati $s_{i}$ e $s_{j}$ appartenenti ad $S$ sono indistinguibili se e solo se, per ogni simbolo di ingresso $i_{a}$:
- $\lambda(s_{i},i_{a}) = \lambda(s_{j},i_{a})$: le uscite sono uguali per ogni simbolo di ingresso
- $\delta(s_{i},i_{a}) \textasciitilde \delta(s_{j},i_{a})$: gli stati prossimi sono indistinguibili

---

### Identificazione degli stati equivalenti (I) — tre condizioni

Applicando la regola di Paull–Unger agli stati di una macchina, si possono ottenere tre condizioni:

1. $s_{i} \times s_{j}$ — $s_{i}$ e $s_{j}$ **non sono equivalenti**
	- Se i simboli d'uscita sono diversi e/o
	- Se gli stati prossimi sono già stati verificati come distinguibili
2. $s_{i} \textasciitilde s_{j}$ — $s_{i}$ e $s_{j}$ **sono equivalenti**
	- Se i simboli di uscita sono uguali **e**
	- Se gli stati prossimi sono già stati verificati come indistinguibili
3.  $s_{i} \textasciitilde s_{j} \impliedby s_{k} \textasciitilde s_{h}$
	- Se i simboli di uscita sono uguali **e**
	- Se gli stati prossimi ($s_{k}$ e $s_{h}$) non sono ancora stati verificati come indistinguibili

---

### Identificazione degli stati equivalenti (II) — vincoli circolari

Poiché gli insiemi $S$ ed $I$ hanno cardinalità finita, dopo un numero finito di passi ci si troverà a risolvere i vincoli per ogni coppia $s_{i}$ e $s_{j}$. Esistono casi di **vincoli circolari** che non vengono risolti:
- L'indistinguibilità di una coppia di stati è vincolata dall'indistinguibilità della stessa coppia di stati
- L'indistinguibilità di una coppia è vincolata all'indistinguibilità di un'altra coppia e viceversa
- L'indistinguibilità di una coppia è vincolata ad una più lunga catena: $s_{i} \textasciitilde s_{j} \implies s_{k} \textasciitilde s_{h} \implies \dots \implies s_{i} \textasciitilde s_{j}$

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
