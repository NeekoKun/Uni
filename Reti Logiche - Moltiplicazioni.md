#ReL 
# Moltiplicazione in $\mathbb{Z}$
## Calcolo

> [!abstract]
> La moltiplicazione di numeri senza segno si esegue con lo stesso metodo usato per la moltiplicazione decimale. Il prodotto di due numeri binari di $n$ e $k$ bit è un numero binario di $n+k$ bit. Ogni prodotto parziale deve essere esteso a $n+k$ bit tramite $0$.

> [!example] Esempio
> ```
>     1101  ×      Moltiplicando M = 13
>     1011  =      Moltiplicatore Q = 11
> 00001101
> 0001101        Matrice dei
> 000000         prodotti parziali
> 01101
> 10001111       Prodotto P = 143
> ```

---

### Matrice dei prodotti parziali

Esempio: prodotto di due numeri positivi di 4 bit `a3a2a1a0` × `b3b2b1b0`. Matrice di prodotti parziali costituita da n righe (bi·aj per ogni i,j), sommate a formare il risultato p7..p0.

---

## Architetture

Le architetture sono definite a seconda del "meccanismo" di somma e propagazione dei riporti delle righe della matrice di prodotti parziali. Tre architetture principali:
- **Somma per righe:** i riporti si propagano per righe
- **Somma per diagonali:** i riporti si propagano per diagonali
- **Somma per colonne:** i riporti si propagano per colonne

Le architetture risultanti sono caratterizzate da strutture regolari.

---

### Moltiplicatore con somma per righe

$n-1$ sommatori a $n$ bit che lavorano sulle righe della matrice dei prodotti parziali.
Latenza: $3n-4$

### Moltiplicatore con somma per diagonali

$n$ sommatori a $n-1$ bit in diagonale sulla matrice dei prodotti parziali. 
Latenza: $2n-2$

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

# Moltiplicazione in $\mathbb{N}$
## Metodo Naïve
1. Si moltiplicano i **valori assoluti**
2. Si ricava il segno dagli operandi

> [!warning] Complemento a 2
> Nel caso di moltiplicazioni tra numeri codificati in complemento a 2, è necessaria una differente gestione della matrice dei prodotti parziali.
> Nel complemento a due il valore della cifra associata al bit più significativo ha segno negativo ($-m_{n-1}\cdot 2^{n-1}$)

> [!example] Codifica del complemento a due
> Consideriamo -5:
> $$
> -5 = 1011 \to -5 = -2^3+2^1+2^0 = -8+2+1
> $$

> [!info] Algoritmo
> Consideriamo moltiplicando $M$ e moltiplicatore $Q$ in complemento a due a $4$ bit:
> $$
> M = (-m_{3})2^3+m_{2}2^2+m_{1}2^1+m_{0}2^0 \\
> Q = (-q_{3})2^3+q_{2}2^2+q_{1}2^1+q_{0}2^0
> $$
> Il segno di $M$ e $Q$ è portato rispettivamente nei bit $m_{3}$ e $q_{3}$ nella matrice dei prodotti:
> 
> ```
>                                    -q0m3   q0m2   q0m1   q0m0
>                          -q1m3     q1m2    q1m1   q1m0
>               -q2m3      q2m2      q2m1    q2m0
>    q3m3      -q3m2      -q3m1     -q3m0
> ```
> Si scompone quindi la matrice dei prodotti in due sottomatrici con segni concordi.
> $P$:
> ```
>                               0      q0m2   q0m1   q0m0
>                     0         q1m2   q1m1   q1m0
>           0         q2m2      q2m1   q2m0
> q3m3      0         0         0
> ```
> $N$
> ```
>                               q0m3   0      0      0
>                     q1m3      0      0      0
>           q2m3      0         0      0
> 0         q3m2      q3m1      q3m0
> ```
> Il risultato finale è ottenuto dalla differenza tra i risultati intermedi delle due matrici prodotto

> [!example] Moltiplicazioni di Numeri Relativi a 5 bit
> Siano
> $$
> A = 00101\ (5);\ \ \ \ B = 10101\ (-11)
> $$
> Otteniamo le matrici di contibuti positivi e negativi:
> $$
> P = 000011001\ (25);\ \ \ \ N = 1110110000\ (-80)
> $$
> Il risultato vale
> $$
> R = P + N = 1111001001\ (-55)
> $$

## Algoritmo di Booth
> [!abstract]
> L'algoritmo di booth semplifica il moltiplicatore come differenza di potenze di due. Svolge le due moltiplicazioni, ed il risultato è la differenza

### Booth Radix-2
> [!info] Codifica del Moltiplicatore
> Si scorre il moltiplicatore da sinistra verso destra. Il moltiplicatore codificato $QB$ si ottiene così:
> - Se $q_{i} = q_{i-1}$ si utilizza il simbolo $0$
> - Se $q_{i} = 0\ \land\ q_{i-1} = 1$ si utilizza il simbolo $1$
> - Se $q_{i} = 1\ \land\ q_{i-1} = 0$ si utilizza il simbolo $-1$
> - Per l'ultima cifra a destra, si considera uno zero di "padding" inesistente alla fine

> [!example] Codifica di 30
> ```
> Q  =   0 0 1 1 1 1 0
> QB =   0+1 0 0 0-1 0
> ```

> [!example] 13  $\cdot$ -9 con Booth Radix-2
> 
> ```
> 13  = 01101
> -13 = 10011
> -9  = 10111  →  -9_Booth = -1+100-1
> 
>                                 0 1 1 0 1  ×    Moltiplicando M = 13
> estensione del segno
> Estensione a n+k bit                          Moltiplicatore Q = -9
> necessaria tramite
>                                -1+1 0 0-1 =
>                   M(-)   1 1 1 1 1 1 0 0 1 1
>                   0      0 0 0 0 0 0 0 0 0
>                   0      0 0 0 0 0 0 0 0
>                   M      0 0 0 1 1 0 1
>                   M(-)   1 1 0 0 1 1
>                          1 1 1 0 0 0 1 0 1 1    Prodotto P = -117
> ```

### Booth Radix-4
> [!info] Codifica del Moltiplicatore
> Nel caso di codifica per radix-4, si utilizzano 3 bit di $Q$ per ogni bit di $QB$, e la codifica salta un bit. Se necessario, si aggiunge un bit 0 a destra
> Per calcolare il valore del moltiplicatore codificato, si può utilizzare la formula
> $$-2 q_{i+1} + q_{i} + q_{i-1}$$

> [!example] Codifica di 30
> ```
> Q  = 0 0 0 1 1 1 1 0 0
> QB =   0  +2   0  -2
> ```

> [!example] 13 $\cdot$ -9 con Booth Radix-4
> ```
> 13 = 01101
> -9 = 10111 → estesa a 1101110 → gruppi: -9B = 110;011;110 = -1; +2; -1
> 
>               0 1 1 0 1  ×    Moltiplicando M = 13
>                 -1+2-1 =      Moltiplicatore Q = -9
>     1 1 1 1 1 1 0 0 1 1
>     0 0 0 1 1 0 1 0 - -
>     1 1 0 0 1 1 - - - -
>     1 1 1 0 0 0 1 0 1 1        Prodotto P = -117
> ```

# Moltiplicazioni in $\mathbb{R}$
> [!info] Codifica
> Per codificare i numeri in $\mathbb{R}$, si utilizza la virgola fissa o la [[07_Aritmetica#Rappresentazione dei Numeri in Virgola Mobile|Virgola Mobile]].

Per moltiplicare due numeri relativi, si può svolgere normalmente una moltiplicazione ignorando la virgola, e per ottenere il prodotto, considerare come lunghezza del valore decimale il prodotto tra le lunghezze dei valori decimali dei moltiplicatori

## Algoritmo
1. Si sommano gli esponenti e si sottrae 127 (se in singola precisione)
2. Si calcola il risultato della moltiplicazione delle mantisse
3. Si determina il segno del risultato
4. Si normalizza il risultato così ottenuto