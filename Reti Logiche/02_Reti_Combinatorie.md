#ReL 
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

#### AND

| a   | b   | ab  |
| --- | --- | --- |
| 0   | 0   | 0   |
| 0   | 1   | 0   |
| 1   | 0   | 0   |
| 1   | 1   | 1   |

#### OR

| a   | b   | a+b |
| --- | --- | --- |
| 0   | 0   | 0   |
| 0   | 1   | 1   |
| 1   | 0   | 1   |
| 1   | 1   | 1   |

#### NOT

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

### Controllabilità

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

### Osservabilità

Un don't care può esser dovuto al fatto che per una data configurazione di ingresso l'uscita della funzione verrà **«ignorata»** dal circuito a valle (uscita non osservabile).

**Esempio:** funzione f(a,b,c) all'interno di un circuito più complesso con ingressi a,b,c (più x,y esterni) e uscita o generata come:
```
o = f + a
```

Per tutti i casi in cui a=1, allora o=1 a prescindere dal valore di f. Quindi:
- f non è osservabile per a=1
- Il dc-set dovuto all'osservabilità di f(a,b,c) è **{4,5,6,7}**

---

#### Regole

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

#### Analisi del Percorso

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
