#ReL 
# Architetture
## Half adder

Blocco HA con ingressi X, Y e uscite S (somma), C (riporto):

| X | Y | S | C |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

---

## Full adder

Un sommatore bit-slice è strutturato in modo che in posizione i-esima:
- Riceve in ingresso i bit $x_{i}$ e $y_{i}$ degli operandi ed il riporto ci del modulo precedente
- Produce la somma si ed il riporto $c_{i+1}$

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

### Circuiti Equivalenti

Equazioni (forma canonica e semplificata):
```
si = xi'yi'ci + xi'yici' + xiyi'ci' + xiyici
ci+1 = xiyi + xici + yici
```

*(Schema: due implementazioni equivalenti — a somma di prodotti diretta, e come blocco "Full Adder" con ingressi xi,yi,ci e uscite ci+1, si)*

---

## Ripple-Carry a $n$ bit

**Architettura a propagazione di riporto (Ripple-Carry):** catena di Full Adder $\text{FA}_{0}, …, \text{FA}_{n-1}$, dove il riporto ci in uscita da $\text{FA}_{i-1}$ entra in $FA_{i}$.

> [!warning] RItardo
> Siano $T_{s}$ e $T_{r}$ i ritardi per il calcolo della somma e del riporto $i$-esimi rispettivamente. Il ritardo totale per ottenere tutti i bit della somma è dato da:
> $$
> T_{tot} = (n-1)T_{r} + T_{s}
> $$
> Il ==Percorso Critico== è quindi quello del **riporto**.

### Architettura a Blocchi

- **N-bit Ripple-Carry Adder:** blocco singolo con ingressi $x_{n-1}, \dots, x_{0}$, $y_{n-1}, \dots, y_{0}$, $c_{0}$ → uscite $s_{n-1}, \dots, s_{0}$, $c_{n}$
- **Ripple-Carry Block Architecture:** più blocchi ripple-carry a n bit concatenati (il carry-out di un blocco entra come carry-in nel successivo) per formare sommatori di dimensione maggiore (es. kn bit)

---

# Addizionatori veloci per numeri naturali

### Addizione veloce e funzioni di generazione e di propagazione

Le espressioni di somma e riporto per lo stadio $i$ sono:
$$
s_{i} = x_{i}'y_{i}'c_{i} + x_{i}'y_{i}c_{i}' + x_{i}y_{i}'c_{i}' + x_{i}y_{i}c_{i} \\
c_{i+1} = x_{i}y_{i} + x_{i}c_{i} + y_{i}c_{i} = x_{i}y_{i} + (x_{i} + y_{i})c_{i}
$$

L'espressione del riporto in uscita può essere riscritta come:
$$
c_{i+1} = G_{i} + P_{i}·c_{i}\ \ \ \ \ \ \ \text{con}\ \ \ \ \ G_{i} = x_{i}y_{i},\ \ \ P_{i} = x_{i} + y_{i}
$$

Le funzioni Gi e Pi sono dette **funzioni di generazione e propagazione**:
- $G_{i}$: se $x_{i}=y_{i}=1$, allora il riporto in uscita deve essere generato
- $P_{i}$: se $x_{i}$ o $y_{i}=1$ e $c_{i}=1$, allora il riporto in ingresso deve essere propagato
- Possono essere ==calcolate in parallelo==, per tutti gli stadi, rispetto alle rispettive somme

---

### Calcolo dei riporti in parallelo

L'espressione $c_{i+1} = G_{i} + P_{i}c_{i}$ può essere calcolata in modo iterativo. Sostituendo $c_{i} = G_{i-1} + P_{i-1}c_{i-1}$:
$$
c_{i+1} = G_{i} + P_{i}(G_{i-1} + P_{i-1}c_{i-1}) = G_{i} + P_{i}G_{i-1} + P_{i}P_{i-1}c_{i-1}
$$
Continuando con l'espansione fino a c0:
$$
c_{i+1} = G_{i} + P_{i}G_{i-1} + P_{i}P_{i-1}G_{i-2} + \dots + P_{i}P_{i-1} \dots P_{1}G_{0} + P_{i}P_{i-1} \dots P_{1}P_{0}c_{0}
$$

I riporti in uscita di ogni singolo stadio possono essere calcolati tutti in parallelo e con ritardo identico (realizzazione SoP) tramite le funzioni $G_{i}$ e $P_{i}$ e il riporto in ingresso allo stadio 0, $c_{0}$.

I sommatori che sfruttano il meccanismo della generazione dei riporti in anticipo sono detti **Carry-Look-Ahead Adders** o ==CLA Adders==.

---

### Struttura di un CLA a 4 bit

Schema: 4 blocchi CLAi in cascata con logica di generazione dei riporti (CLA logic), che riceve i segnali $G_{i}$, $P_{i}$ propagati da destra; ciascun blocco alimenta un Full Adder ($\text{FA}_{0}, \dots, \text{FA}_{3}$) che produce $s_{i}$.

Equazioni dei riporti (calcolati tutti in parallelo):
$$
c_{1} = G_{0} + P_{0}c_{0} \\
c_{2} = G_{1} + P_{1}G_{0} + P_{1}P_{0}c_{0} \\
c_{3} = G_{2} + P_{2}G_{1} + P_{2}P_{1}G_{0} + P_{2}P_{1}P_{0}c_{0} \\
c_{4} = G_{3} + P_{3}G_{2} + P_{3}P_{2}G_{1} + P_{3}P_{2}P_{1}G_{0} + P_{3}P_{2}P_{1}P_{0}c_{0}
$$
dove $G_{i} = x_{i}y_{i}$, $P_{i} = x_{i}+y_{i}$

---

### Sommatori Carry Look-Ahead

Schema generale: blocco "**Carry Look-Ahead Logic**" che riceve $x_{n-1}, \dots, x_{0}$, $y_{n-1}, \dots, y_{0}$ e $c_{0}$, produce tutti i riporti intermedi in parallelo, alimentando n Full Adder che producono le somme $s_{n-1}, \dots, s_{0}$ e il riporto finale $c_{n}$.

---

### Addizione veloce: Calcolo delle prestazioni

Il ritardo totale per ottenere tutte le somme ed il riporto più a sinistra $c_{i+1}$ è dato dalla somma di:
- Un ritardo di porta per il calcolo delle funzioni di generazione e propagazione ($G_{i}=x_{i}y_{i}$, $P_{i}=x_{i}+y_{i}$)
- Due ritardi di porta logica per calcolare il riporto $i$-esimo (SoP)
- Due ritardi di porta logica per calcolare la somma $i$-esima (SoP)

**Totale: 5 ritardi di porta logica.** Il ritardo è costante e **indipendente dalla lunghezza degli operandi**.

**Problema:** la realizzazione circuitale dei moduli che calcolano i riporti per operandi lunghi (es. 32 bit) fa uso di porte con un **fan-in molto elevato**: non praticabile! **Soluzione:** addizionatore veloce a blocchi.

---

### Addizione veloce a blocchi

Il sommatore completo a $n$ bit è ottenuto utilizzando un insieme di blocchi costituiti da CLA a $m$ bit e della logica CLA. La struttura del sommatore a blocchi può essere di tipo Ripple-Carry o nuovamente di tipo Carry-Look-Ahead.

> [!info] Esempio
> Blocco costituito da un sommatore CLA a 4 bit. Il riporto finale del blocco:
> ```
> c4 = G3 + P3G2 + P3P2G1 + P3P2P1G0 + P3P2P1P0·c0
> ```
> che può essere riscritta come `c_uscita = G + P·c0`, con:
> ```
> P = P3P2P1P0
> G = G3 + P3G2 + P3P2G1 + P3P2P1G0
> ```
> Il tempo di ritardo per il calcolo di $P$ e $G$ è pari a **2 e 3 porte logiche**.

**Esempio di Sommatore Ripple-Carry con blocchi CLA a 4-bit:** più blocchi "4-bit CLA" concatenati tramite riporto (Cin→Cout tra blocchi), ciascuno gestisce 4 bit degli operandi (es. B31:28/A31:28, …, B3:0/A3:0) e produce i segnali Gi, Pi che alimentano la logica CLA interna al blocco.

---

# Addizionatori per numeri relativi

### Addizione e Sottrazione in complemento a 2
> [!abstract]
> **Regole per la somma e sottrazione di due numeri in complemento a 2:**
> - **Per calcolare x+y:** fornire ad un sommatore binario naturale le codifiche in complemento a due degli operandi; ignorare il bit di riporto in uscita; il risultato è in complemento a due
> - **Per calcolare x-y:** ricavare la rappresentazione dell'opposto di y (complemento a due); sommare i valori così ottenuti come x+(-y); il risultato è in complemento a due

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

# Addizioni in Virgola Mobile
> [!abstract]
> Una volta allineati i due addendi rispetto alla virgola, si può risolvere la somma normalmente, per poi inserire la virgola nella posizione iniziale.

## Algoritmo
1. Si sceglie il numero con esponente minore
2. Si fa scorrere la sua mantissa a destra un numero di volte pari alla differenza tra i due esponenti
3. Si assegna all'esponente del risultato il maggiore degli esponenti degli operandi
4. Si esegue l'operazione di somma tra le mantisse
5. Se necessario, si [[Reti Logiche - Normalizzazione|Normalizza]] il risultato ottenuto