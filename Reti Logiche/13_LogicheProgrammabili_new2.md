# Reti Logiche — Dispositivi Programmabili

### Logiche programmabili

Sono dispositivi hardware che mettono a disposizione componenti logici più o meno complessi che possono essere connessi tra loro (programmazione delle connessioni) a seconda delle esigenze di progetto. Dispongono di:
- Componenti logici (Porte logiche, Flip-flop, Buffer…)
- Linee di connessione

**Tipologie di dispositivi programmabili:**
- Dispositivi logici programmabili a 2 livelli:
  - **ROM** (Read-Only Memory)
  - **PLA** (Programmable Logic Array)
  - **PAL** (Programmable Array Logic)
- **CPLD**
- **FPGA**

---

### Modalità di programmazione

- **Programmabili una sola volta (One-Time Programmable - OTP):** durante la fase non attiva del dispositivo (Fuse/antifuse)
- **Riprogrammabili (Reprogrammable):** durante la fase non attiva del dispositivo (E²PROM, SRAM-based)
- **Riconfigurabili (Reconfigurable):** durante la fase attiva del dispositivo (SRAM-based)

---

### Logiche programmabili a 2 livelli

Funzioni a 2 livelli del tipo SOP a n ingressi e m uscite: `fi = fi(x1, x2, ..., xn)` con `i={1,2,...,m}`

Dispongono di:
- Un numero di ingressi fissato
- Un numero di uscite fissato
- Un **piano AND**, per la costruzione dei mintermini o degli implicanti
- Un **piano OR**, per la somma dei mintermini o degli implicanti
- Buffer di ingresso e di uscita (per ragioni elettriche e funzionali)

Schema generale: Ingresso (x1..xn) → Input Buffers → **Piano AND** → **Piano OR** → Output Buffers → Uscita (f1..fm)

---

### Logiche programmabili a 2 livelli — confronto ROM/PLA/PAL

- **Read-Only Memory (ROM):**
  - Piano AND **fissato** — implementa tutti i possibili mintermini (decoder)
  - Piano OR **adattabile**
- **Programmable Logic Array (PLA):**
  - Piano AND **programmabile** — è dato il numero di termini prodotto generabili, si programmano solo i mintermini/implicanti necessari
  - Piano OR **programmabile**
- **Programmable Array Logic (PAL):**
  - Piano AND **programmabile** — come sopra
  - Piano OR **fissato** — ogni funzione (OR) può essere costruita solo con un certo sottoinsieme (cablato) di termini prodotto

---

### Read-Only Memory (ROM)

Una Memoria a Sola Lettura (ROM) implementa la **prima forma canonica** (Somma di Prodotti - SOP) di m funzioni di uscita a n ingressi.

In una ROM, ad una configurazione di ingresso, denominata **indirizzo**, è associata una configurazione di uscita, denominata **parola**.

Schema: Configurazione delle variabili di ingresso (x1..xn) → **Decodificatore degli Indirizzi** (Piano AND Fissato) → Parola selezionata (= mintermine) → **Piano OR programmabile** → Parola (contenuto della) = valore delle funzioni f1..fm in corrispondenza del mintermine.

> **METODO DI SINTESI: seleziono i mintermini di cui ho bisogno!**

---

### ROM: decodificatore degli indirizzi

Il **decodificatore degli indirizzi** (Address decoder) nelle memorie ROM realizza tutti i **2ⁿ mintermini**, dove n sono le variabili di ingresso xi.
- Gli ingressi sono le variabili xi
- Una ed una sola uscita è attiva alla volta; le uscite del decoder sono tutti i mintermini costruiti a partire dalle variabili di ingresso

**Esempio:** decodificatore a 3 ingressi (x1,x2,x3) → 2³=8 uscite (righe da 0 a 2ⁿ-1); con x1x2x3=111 l'unica uscita attiva è quella corrispondente al mintermine 111.

---

### ROM: piano AND e decodificatore degli indirizzi

Schema logico del piano di AND che implementa l'Address Decoder (rappresentazione semplificata a croce: ogni croce indica quali variabili sono coinvolte, il tipo di porta indica schematicamente come tali variabili sono collegate tra loro).

Esempio con 3 variabili (a,b,c) e relativi complementi (Ia, Ia', Ib, Ib', Ic, Ic') che alimentano 8 linee AND, generando gli 8 mintermini (da 000 a 111, m0..m7) → **Address Decoder**.

---

### ROM: schema logico

Schema logico di una ROM a **3 ingressi e 4 uscite** (non programmata): ingressi x1,x2,x3 → **Address Decoder** → 8 mintermini (000..111) → **Piano OR** (con **Connessioni Programmabili**) → uscite f1, f2, f3, f4.

---

### ROM: Esempio 1

Si realizzi usando una ROM la funzione **f1 = a + c**

1. **Primo passo:** portarla in forma canonica → `f1 = a'b'c + a'bc + ab'c' + ab'c + abc' + abc`
2. **Secondo passo:** costruire la tabella delle verità
3. **Terzo passo:** selezionare i mintermini necessari per f1

| abc | f1 |
|---|---|
| 000 | 0 |
| 001 | 1 |
| 010 | 0 |
| 011 | 1 |
| 100 | 1 |
| 101 | 1 |
| 110 | 1 |
| 111 | 1 |

Schema: a,b,c → Piano AND (fissato, genera gli 8 mintermini 000..111) → Piano OR (programmabile, seleziona i mintermini 001,011,100,101,110,111) → f1

---

### ROM: Esempio 2

Si realizzi usando una ROM la funzione a più uscite:
```
f1 = ab + ac' + a'b'c
f2 = ab + ac + a'b'c
```

**Soluzione:**
1. Prima forma canonica della funzione a più uscite:
```
f1 = abc + abc' + ab'c' + a'b'c
f2 = abc + abc' + ab'c + a'b'c
```
2. Tabella della verità della funzione a più uscite:

| abc | f1 | f2 |
|---|---|---|
| 000 | 0 | 0 |
| 001 | 1 | 1 |
| 010 | 0 | 0 |
| 011 | 0 | 0 |
| 100 | 1 | 0 |
| 101 | 0 | 1 |
| 110 | 1 | 1 |
| 111 | 1 | 1 |

---

# Reti Logiche — Dispositivi Programmabili
## PLA, PAL e dispositivi avanzati

### Programmable Logic Array (PLA)

Un Array Logico Programmabile (PLA) consente di implementare una somma di prodotti espressa in forma **minima** a due livelli (somma di implicanti). *(Nota: l'estensione a forme non minime è naturale.)*

In generale una PLA è definita da: numero di ingressi (n° variabili delle funzioni), numero dei termini prodotto generabili, numero di uscite (n° di funzioni realizzabili).

Schema: ingressi (x1..xn) → **Piano AND programmabile** → termini prodotto → **Piano OR programmabile** → uscite (f1..fm)

> **METODO DI SINTESI: generare il minor numero di implicanti da selezionare nel piano OR!**

---

### Programmable Logic Array (PLA): schema logico

Schema logico di una PLA a **3 ingressi, 2 uscite, 4 termini prodotto** (non programmata): a,b,c (e complementi Ia,Ia',Ib,Ib',Ic,Ic') → **Piano AND** (con Connessioni Programmabili) → 4 termini prodotto (P1..P4) → **Piano OR** → uscite f1, f2.

---

### PLA: Esempio

Realizzazione delle funzioni:
```
f1 = ab + ac' + a'b'c
f2 = ab + ac + a'b'c
```

**Formato PLA** (righe = termine prodotto codificato come abc con `-` per "non coinvolto", colonne = presenza nelle uscite f1,f2):
```
11-  11
1-0  10
1-1  01
001  11
```

**Prodotti:**
```
P1 = ab
P2 = ac
P3 = ac'
P4 = a'b'c
```

**Somme:**
```
f1 = P1 + P3 + P4
f2 = P1 + P2 + P4
```

*(La pagina successiva del materiale mostra lo schema circuitale della PLA programmata secondo questi valori, con il piano AND che genera P1..P4 e il piano OR che li combina per f1 e f2.)*

---

### Programmable Array Logic (PAL)

Un Array Programmabile Logico (PAL) consente di implementare una somma di prodotti espressa in forma minima a due livelli (somma di implicanti). PLA e PAL coprono lo stesso spazio d'applicazione.

In generale una PAL è definita da: numero di ingressi, numero dei termini prodotto generabili, numero di uscite.
- Il piano OR fissato nasce da un trade-off tra il numero di ingressi per OR e il numero di OR

Schema: ingressi (x1..xn) → **Piano AND programmabile** → termini prodotto → **Piano OR fissato** → uscite (f1..fm)

> **METODO DI SINTESI: generare il minor numero di implicanti da selezionare secondo il piano degli OR**

---

### PAL: schema logico

Schema logico di una PAL a **3 ingressi, 4 termini prodotto, 2 uscite** (non programmata): a,b,c (e complementi) → **Piano AND** (Connessioni Programmabili) → P1..P4 → **Piano OR** (Connessioni **Fisse**) → f1, f2.

---

### PLA e PAL — confronto

- Nelle **PLA**, le uscite possono **condividere** termini prodotto
- Nelle **PAL**, le uscite **non possono condividere** termini prodotto e inoltre il numero di ingressi alle porte OR è fissato
  - Il piano OR fissato può implicare comunque una realizzazione multilivello

A pari funzionalità da implementare:
- La sezione AND di una PAL deve essere **più grande** (termini prodotto replicati) di quella di una PLA
- Le **PLA sono più lente** delle PAL a causa della programmabilità della sezione OR

---

### PAL: Esempio 1

Realizzazione tramite una PAL (a 3 ingressi, 6 termini prodotto, OR a 3 ingressi, 2 uscite) delle funzioni:
```
f1 = ab + ac' + a'b'c
f2 = ab + ac + a'b'c
```

**Prodotti:**
```
P1 = ab       P4 = ab
P2 = ac'      P5 = ac
P3 = a'b'c    P6 = a'b'c
```

**Formato PAL:**
```
11-  10
1-0  10
001  10
11-  01
1-1  01
001  01
```

**Somme:**
```
f1 = P1 + P2 + P3
f2 = P4 + P5 + P6
```

*(Nota: poiché nella PAL le uscite non condividono termini prodotto, P3 = a'b'c e P6 = a'b'c sono lo stesso termine logico ma replicato fisicamente due volte, una per ciascuna uscita.)*

---

### PAL: Esempio BIS — OR a 2 ingressi

**Domanda:** e se fossero disponibili solo OR a **2 ingressi**?

In tal caso, per realizzare somme con più di 2 termini, è necessario introdurre **variabili intermedie** (TMP1, TMP2) che vengono retroazionate come ulteriori ingressi al piano AND.

**Risultato:** è necessaria una **PAL con 5 ingressi primari, 4 uscite e 8 prodotti** per realizzare lo stesso esempio con OR a soli 2 ingressi (rispetto ai 3 ingressi per OR e 6 prodotti del caso precedente).

---

### PLA e PAL Avanzate

Lo schema base mostrato consente di realizzare solo **reti combinatorie a due livelli**. Questo limite è superato:
- **Introducendo delle linee di retroazione:** permette di implementare reti combinatorie **multilivello a più uscite**
- **Introducendo elementi di memoria (bistabili):** permette di implementare **macchine sequenziali sincrone** in cui la parte combinatoria è costituita da una rete multilivello a più uscite

---

### PLA avanzate: rete multilivello — esempio

Esempio di implementazione tramite PLA di una rete combinatoria multilivello a più uscite, con ingressi A,B,C,D,E e uscite Y,Z:

```
v3 = !D + !C
v1 = !v3 + !B
v4 = !E + !v3
v2 = !C + !A
Y  = !v1 + !v2
Z  = !v4 + !v1
```

**Funzioni da realizzare (piano OR):**
```
v1 = !v3 + !B
v2 = !C + !A
v3 = !D + !C
v4 = !E + !v3
Y  = !v1 + !v2   (uscita)
Z  = !v4 + !v1   (uscita)
```

**Termini prodotto da realizzare (piano AND):**
```
p1 = !A       p6 = !v1
p2 = !B       p7 = !v2
p3 = !C       p8 = !v3
p4 = !D       p9 = !v4
p5 = !E
```

---

### PLA: rete multilivello — esempio (schema completo)

Schema circuitale: ingressi A,B,C,D,E → **Piano AND Diretto e con Retroazione** (genera p1..p5 dagli ingressi diretti, e p6..p9 dai segnali retroazionati v1..v4) → **Piano OR** (combina i termini prodotto per generare v1,v2,v3,v4 e le uscite finali Y,Z) → le uscite intermedie v1..v4 vengono **retroazionate** in ingresso al piano AND per essere riutilizzate nei livelli successivi della rete multilivello.

---

### PLA e PAL Avanzate: struttura generale

Struttura logica dei dispositivi avanzati basati su PLA/PAL con retroazione e bistabili:

```
Primary Inputs ──┐
Feed-back Input ─┤→ Piano AND (Diretto e con Retroazione) → Piano OR → fi
                                                                          │
                                                                          ▼
                                                              Cella di uscita:
                                                              fi → D Q (FF) → Q'
                                                              │         │
                                                         Output enable  Output select
                                                              │         │
                                                              └── Feed-back ──┘
                                                        (Clock)
```

La cella di uscita include un Flip-Flop D (con ingresso di Clock), un multiplexer di selezione dell'uscita (Output select) tra il valore combinatorio e quello registrato, e un buffer a tre stati (Output enable) per l'uscita finale; il segnale Q (o la stessa uscita) può essere retroazionato (Feed-back) verso il piano AND.

---

### Complex Programmable Logic Devices (CPLD)

I Dispositivi Logici Programmabili Complessi (CPLD) sono una evoluzione delle PLA e PAL.

Sono caratterizzati da:
- Connessioni globali
- Logica concentrata

Rispetto a PAL e PLA:
- Hanno dimensioni molto maggiori
- Sono costituiti da celle più complesse
- Consentono di ottenere prestazioni più elevate
- Hanno una struttura più regolare e facilmente programmabile

---

### Complex Programmable Logic Devices — Esempio

**Esempio:** Cella logica della **Xilinx XC9500**.

Struttura: Ingresso (36 linee) → **Allocatore dei termini prodotto** → Flip-Flop (FF), con segnali globali di **Set/Reset Globale** e **Clock Globale** (Set, Clock, Reset) → Uscita.

---

### General FPGA Layout

Una FPGA è composta da:
- **LEs (Logic Elements):** eseguono la logica
- **IOEs (Input/Output Elements):** interfacciano con il mondo esterno
- **Programmable interconnection:** connette LE e IOE
- Alcune FPGA includono altri blocchi funzionali come **moltiplicatori** e **RAM**

---

### LE: Logic Element

Un Logic Element (esempio: Altera/Intel Cyclone IV LE) è composto da:
- **LUT (Look-Up Table):** eseguono la logica combinatoria
- **Flip-flop:** eseguono la logica sequenziale
- **Multiplexer:** connettono LUT e flip-flop
