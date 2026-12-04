#ReL 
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
