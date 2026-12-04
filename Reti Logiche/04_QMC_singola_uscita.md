#ReL 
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
