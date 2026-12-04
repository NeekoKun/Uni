#ReL 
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

| Etichetta | Binario | Maschera                      |
| --------- | ------- | ----------------------------- |
| 0,1       | 000-    | 00 (scartato, maschera nulla) |
| 0,2       | 00-0    | 10                            |
| 0,4       | 0-00    | 10                            |
| 1,5       | 0-01    | 01                            |
| 4,5       | 010-    | 11                            |
| 4,12      | -100    | 10 ✓                          |
| 5,13      | -101    | 11                            |
| 12,13     | 110-    | 10 ✓                          |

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

|     | f: 0 | f: 2 | f: 5 | f: 12 | f: 13 | g: 1 | g: 5 | g: 13 |
| --- | ---- | ---- | ---- | ----- | ----- | ---- | ---- | ----- |
| P1  | x    | x    |      |       |       |      |      |       |
| P2  | x    |      |      |       |       |      |      |       |
| P3  |      |      |      |       |       | x    | x    |       |
| P4  |      |      | x    |       |       |      | x    |       |
| P5  |      |      | x    |       | x     |      | x    | x     |
| P6  |      |      | x    | x     | x     |      |      |       |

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
