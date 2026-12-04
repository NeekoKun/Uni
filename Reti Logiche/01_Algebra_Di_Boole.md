#ReL 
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
- $(x_{1}'...x_{n}'), (x_{1}'...x_{n}), ..., (x_{1}...x_{n})$ sono tutti i possibili $2^n$ termini prodotto in cui compaiono tutte le n variabili della funzione f prese in forma naturale o negata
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
