#ReL 
# Reti Logiche — Elementi di Memoria (versione estesa)
## I Bistabili

> Nota: questo file (`08_Bistabili_new.pdf`) è una versione estesa di `08_Bistabili.pdf`: contiene tutte le stesse slide iniziali sui bistabili SR asincroni, ma aggiunge una sezione dedicata al **Sincronismo/Segnale di Clock** e ai **Latch** (SR, D, JK) prima della sezione Flip-Flop.

### Circuiti sequenziali

- Nei circuiti sequenziali il valore delle uscite in un determinato istante dipende sia dal **valore degli ingressi** in quello stesso istante sia da quelli precedenti.
  - Una stessa configurazione di ingresso applicata in due istanti di tempo successivi può produrre due valori d'uscita differenti.
- Un circuito sequenziale **ha memoria degli eventi passati** e, quindi, richiede degli elementi in grado di conservare informazioni.
  - In un generico istante *t* l'informazione relativa al "contenuto" di questa memoria è rappresentata nel concetto di **stato**.

---

### Circuiti sequenziali e bistabili

- Gli elementi in grado di conservare informazioni sono detti **bistabili**.
  - Il termine bistabile deriva dal fatto che tale elemento è stabile in due stati (0 e 1) e che le transizioni di stato sono forzate da un segnale di ingresso
    - Nota: i bistabili sono caratterizzati dalla **volatilità**, cioè rispettano quanto indicato solo se continuamente alimentati.
- La differenza principale tra i vari tipi di elementi di memoria è costituita da:
  - **Modo** in cui gli ingressi ne determinano lo stato
  - **Numero di ingressi** dell'elemento di memoria
  - **Momento** in cui gli ingressi possono cambiare lo stato
    - **Bistabili asincroni**: privi di un segnale di sincronizzazione, modificano il loro stato rispondendo direttamente ad eventi sui segnali di ingresso
    - **Sincroni**: sensibili ad un segnale di controllo, la transizione da uno stato all'altro avviene solo in corrispondenza di un impulso del segnale di controllo

---

### Il bistabile "Zero"

- Blocco logico fondamentale per gli altri elementi di memoria
- Due uscite Q e Q' e **nessun ingresso**
- Struttura: due invertitori (I1, I2) incrociati, equivalenti a una coppia "a farfalla"
- Ha 2 condizioni stabili (**Bi-Stabile**): Q=0/Q'=1 e Q=1/Q'=0
- Ha la capacità di memorizzare un bit (detta variabile di stato, Q) **ma non ha alcun ingresso** per controllare il valore dello stato

---

### Dal bistabile "Zero" al bistabile SR

Come rendere il bistabile controllabile? Sostituendo gli invertitori con porte NOR a due ingressi (N1, N2), inizialmente con secondo ingresso forzato a 0 (equivalenza col bistabile zero).

Tabella di verità porta NOR:

| In1 | In2 | Out |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

---

### Bistabili asincroni: SR

Il bistabile asincrono più semplice è il **bistabile SR** (*Set-Reset*), blocco base per bistabili più complessi.

Struttura: due porte NOR incrociate (N1: S + Q → Q'; N2: R + Q' → Q).

**Costruzione della tabella delle transizioni:**

| S | R | Q* | Q'* |
|---|---|---|---|
| 0 | 0 | Q | Q' | *(hold)*
| 0 | 1 | 0 | 1 | *(reset)*
| 1 | 0 | 1 | 0 | *(set)*
| 1 | 1 | 0 | 0 → **non ammesso (–)** |

---

### Descrizione del comportamento dei bistabili

**Tabella delle transizioni** (ingressi: i(t), Q(t); uscita: Q(t+1)):

| S | R | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | - |

**Equazione di funzionamento:**
```
Q* = S + R'Q
```

**Tabella delle eccitazioni** (ingressi: Qt, Qt+1; uscita: configurazione S,R che realizza la transizione):

| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

---

## Elementi di memoria — Latch

### Sincronismo – Segnale di Clock

- Un bistabile asincrono modifica il proprio stato solo in relazione ad eventi sugli ingressi
- Il progetto di circuiti digitali può richiedere che la **modifica dello stato avvenga in modo controllato**, e questo implica la necessità dell'aggiunta di un **ingresso di controllo** al bistabile
- Il segnale applicato all'ingresso di controllo può essere di due tipi: **aperiodico** o **periodico**
- Quando è periodico prende il nome di **clock**

Forma d'onda del clock: livello 0/1, con fronte di salita e fronte di discesa; periodo T_CK composto da T_L (tempo basso) e T_H (tempo alto).

- **T_H / T_CK** è detto ***duty-cycle***
- **1/T_CK** è detta ***frequenza di clock F_CK***

---

### Latch: SR

Il **latch SR** è ottenuto aggiungendo al bistabile asincrono SR un circuito di controllo (due porte AND che condizionano S e R con il segnale C).

- Sul livello alto di C una variazione sugli ingressi modifica lo stato interno e lo stato interno modifica le uscite Q e Q'
  - **C=1** → modalità ***trasparente***
  - **C=0** → modalità ***opaca***

**Tabella delle transizioni:**

| C | S | R | Q* | |
|---|---|---|---|---|
| 0 | - | - | Q | |
| 1 | 0 | 0 | Q | hold |
| 1 | 0 | 1 | 0 | reset |
| 1 | 1 | 0 | 1 | set |
| 1 | 1 | 1 | - | not allowed |

**Tabella delle eccitazioni:**

| Q | Q* | C | S | R |
|---|---|---|---|---|
| 0 | 0 | 0 | - | - |
| 1 | 1 | 0 | - | - |
| 0 | 0 | 1 | 0 | - |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | - | 0 |

**Espressione logica:**
```
Q* = C'Q + C(S + R'Q)
```

---

### Latch: D

Il **latch D** è ottenuto a partire da un latch SR imponendo che `S = R'`.

- **C=1** → modalità ***trasparente***, Q segue l'ingresso
- **C=0** → modalità ***opaca***, Q mantiene l'ultimo ingresso letto

**Tabella delle transizioni:**

| C | D | Q* |
|---|---|---|
| 0 | - | Q |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Tabella delle eccitazioni:**

| Q | Q* | C | D |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 1 | 1 | 0 | - |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 |

**Espressione logica:**
```
Q* = C'Q + CD
```

---

### Latch: JK

Il **latch JK** è simile ad un SR, ma con la configurazione **J=K=1** (con C=1) il valore dello stato viene invertito.
- Per J=K=1 si ottiene `Q* = Q'`

**Tabella delle transizioni:**

| C | J | K | Q* | |
|---|---|---|---|---|
| 0 | - | - | Q | |
| 1 | 0 | 0 | Q | hold |
| 1 | 0 | 1 | 0 | reset |
| 1 | 1 | 0 | 1 | set |
| 1 | 1 | 1 | Q' | toggle |

**Tabella delle eccitazioni:**

| Q | Q* | C | J | K |
|---|---|---|---|---|
| 0 | 0 | 0 | - | - |
| 1 | 1 | 0 | - | - |
| 0 | 0 | 1 | 0 | - |
| 0 | 1 | 1 | 1 | - |
| 1 | 0 | 1 | - | 1 |
| 1 | 1 | 1 | - | 0 |

**Espressione logica:**
```
Q* = C'Q + C(K'Q + JQ')
```

---

### Tempi di Hold e Set-Up

Per essere riconosciuto correttamente, un ingresso primario di un bistabile deve rimanere stabile all'interno di una **finestra di tempo** nell'intorno di un fronte del clock.

- **Tempo di Set-Up (T_su)**: intervallo minimo che precede l'evento di clock durante il quale l'ingresso deve essere mantenuto stabile
- **Tempo di Hold (T_H)**: intervallo minimo che segue l'evento di clock durante il quale l'ingresso deve essere mantenuto stabile

**Ad esempio** (diagramma temporale con Clock, D-ingresso, Q-stato):
- T_H : tempo di Hold
- T_su : tempo di Set-Up
- T_pro : tempo di propagazione (ritardo tra fronte di clock e stabilizzazione di Q)

---

## Elementi di memoria — Flip-Flop

### Dai Latch ai Flip-Flop

I latch, spesso, non consentono di garantire un comportamento affidabile nella realizzazione di una data funzionalità.

**Esempio 1: analisi del comportamento del latch JK**

Diagramma temporale: con J=1,K=0 → Set; poi J=0,K=1 → Reset. Nella regione finale evidenziata, con **J=K=1** e C alto, Q e Q' oscillano ("◻◻◻◻") con esito incerto (?).

- Per **J=K=1** il bistabile ha un comportamento instabile
  - Le uscite Q e Q' hanno un comportamento oscillatorio ed il valore risultante quando J, K o C cambiano non è noto a priori (**corsa critica**)

---

### Flip-Flop

- I **Flip-Flop** consistono in una modifica dei bistabili sincroni in modo che lo stato possa modificare le uscite solo in corrispondenza di un **evento (fronte)** del segnale di controllo
- Realizzati utilizzando **due latch in cascata** con clock in contro-fase:
  - Latch principale (**master**)
  - Latch ausiliario (**slave**)

Schema: Latch SR (Master) con S, C(invertito), R → Q', Q intermedi → alimentano (incrociati) il Latch SR (Slave) con C diretto → Q', Q finali.

Simbolo standard: blocco **FF-SR** (S, C, R → Q', Q)

---

### Tabelle delle Transizioni e delle Eccitazioni dei FF più comuni

> ⚠️ Nella Tabella delle Transizioni e nella Tabella delle Eccitazioni, il segnale di clock non è più presente perché è implicito che l'evoluzione avviene sul fronte.

**Flip-Flop SR**

Transizioni:

| S | R | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | - |

Eccitazioni:

| Q | Q* | S | R |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | - | 0 |

**Flip-Flop JK**

Transizioni:

| J | K | Q* |
|---|---|---|
| 0 | 0 | Q |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | Q' |

Eccitazioni:

| Q | Q* | J | K |
|---|---|---|---|
| 0 | 0 | 0 | - |
| 0 | 1 | 1 | - |
| 1 | 0 | - | 1 |
| 1 | 1 | - | 0 |

**Flip-Flop D**

Transizioni:

| D | Q* |
|---|---|
| 0 | 0 |
| 1 | 1 |

Eccitazioni:

| Q | Q* | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Flip-Flop T**

> Il Flip-Flop di tipo T è un ulteriore tipo di Flip-Flop dove l'uscita viene invertita nel caso in cui l'ingresso T=1.

Transizioni:

| T | Q* |
|---|---|
| 0 | Q |
| 1 | Q' |

Eccitazioni:

| Q | Q* | T |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Slide di riepilogo finale** (Eccitazioni FF D con don't care):

| Q | Q* | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | - |
| 1 | 1 | - |

---

### Latch & Flip-Flop: Pre-set e Clear

- Spesso, nei Flip Flop e nei Latch sono presenti degli **ingressi diretti** utilizzati per scavalcare gli ingressi dati e forzare particolari valori sulle uscite
  - Gli ingressi diretti sono **asincroni**
  - Sono utili per:
    - Stabilire lo stato iniziale del Flip-Flop o del Latch
    - Mantenere il Flip-Flop o il Latch in uno stato particolare indipendentemente dai dati presenti ai terminali di ingresso

**Esempio di simbolo standard** con ingressi diretti di Pre-Set e Clear (attivi bassi) — FF D su fronte di discesa:
- Ingressi: D, C (clock, fronte di discesa), Pre-Set (attivo basso), Clear (attivo basso)
- Uscite: Q, Q'
