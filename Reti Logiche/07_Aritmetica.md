#ReL 
# Operazioni
- [[Reti Logiche - Addizioni|Addizioni]]
- [[Reti Logiche - Addizioni#Addizionatori per numeri relativi|Sottrazioni]]
- [[Reti Logiche - Moltiplicazioni|Moltiplicazioni]]
- [[Reti Logiche - Divisioni|Divisioni]]

# Rappresentazione dei Numeri in Virgola Fissa

### Numeri in virgola fissa

Fino a questo punto abbiamo assunto che un vettore di bit rappresentasse sempre un numero intero, eventualmente con segno. Tutte le considerazioni e i metodi esposti continuano a valere se si attribuisce ai vettori di bit il significato di **numeri in virgola fissa**.

Un sistema di numerazione in virgola fissa è quello in cui:
- La posizione della virgola decimale è **implicita**
- La posizione della virgola decimale è **uguale in tutti i numeri**

---

### Numeri in virgola fissa: fattore di scala

La posizione della virgola equivale alla interpretazione del valore intero moltiplicato per un fattore di scala. Vettore di $k+n$ bit ($k$ bit parte intera, $n$ bit parte frazionaria):
```
B = bk-1 ... b0,b-1 ... b-n
VVF(B) = VI(B) × Sn = VI(B) × 2^(-n)
```
Il valore è dato da:
```
V(B) = bk-1·2^(k-1) + ... + b0·2⁰ + b-1·2^(-1) + ... + b-n·2^(-n)
```

> [!example] Lettura della VIrgola FIssa
> `B = 01010110` con 5 bit di parte frazionaria → `010.10110`
> 
> ```
> VI(B) = 2⁶+2⁴+2²+2¹ = 64+16+4+2 = 86
> S5 = 2⁻⁵ = 1/32 = 0.03125
> VVF(B) = VI(B) × S5 = 86 × 0.03125 = 2.6875
> ```
> 
> **Calcolo diretto:**
> ```
> 0 1 0 . 1 0 1 1 0
> VVF(B) = 2¹+2⁻¹+2⁻³+2⁻⁴ = 2 + 1/2 + 1/8 + 1/16 = 43/16 = 2.6875
> ```

> [!warning] Operazioni con la Virgola FIssa
>Tutte le operazioni aritmetiche con numeri rappresentati in virgola fissa saranno eseguite come se fossero numeri  interi. I circuiti aritmetici sono gli stessi. Attenzione andrà posta alla posizione della virgola:
>- **Somma e sottrazione:** necessario allineamento delle parti frazionarie
>- **Moltiplicazione:** posizione della virgola nel risultato è pari alla somma del numero dei bit delle due parti frazionarie

# Rappresentazione dei Numeri in Virgola Mobile

> [!warning] Virgola fissa vs virgola mobile
> Nella rappresentazione in virgola mobile (**floating point**) la posizione della virgola è mobile ed è indicata dal valore di un fattore moltiplicativo:
> ```
> ± Mantissa × Base^Esponente
> ```
> 
> A pari numero di bit disponibili:
> - con la rappresentazione intera o in virgola fissa, i valori rappresentati sono distribuiti **uniformemente** nel campo di rappresentabilità
> - con la rappresentazione in virgola mobile, i valori rappresentati sono distribuiti **non uniformemente** — "più fitti" vicino allo 0 e "più radi" per valori assoluti grandi

## Codifica
### Mantissa

La mantissa è rappresentata in modulo e segno (un bit per il segno). La biunivocità della rappresentazione del numero viene ottenuta tramite la **forma normalizzata**:
- La prima cifra della mantissa è sempre **1**
- Il primo uno non viene rappresentato esplicitamente → **Mantissa = 1.M** dove M è il valore rappresentato
- `1 ≤ MANTISSA < 2`
- Impossibilità di rappresentare il valore 0, gestito con una codifica ad hoc

---

### Esponente in Singola Precisione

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

# Operazioni in virgola mobile

- [[Reti Logiche - Addizioni#Addizioni in Virgola Mobile|Addizioni]]
- [[Reti Logiche - Addizioni#Addizioni in Virgola Mobile|Sottrazioni]]
- [[Reti Logiche - Moltiplicazioni#Moltiplicazioni in Virgola Mobile|Moltiplicazioni]]
- [[Reti Logiche - Divisioni#Divisioni in $ mathbb{R}$|Divisioni]]
- [[Reti Logiche - Normalizzazione|Normalizzazione]]
- [[Reti Logiche - Troncamento|Troncamento]]
