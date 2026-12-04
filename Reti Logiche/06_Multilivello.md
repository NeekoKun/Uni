#ReL 
# Reti Logiche — Sintesi di reti combinatorie a più livelli
## Introduzione

### Da sintesi a due livelli a sintesi multilivello

- Il **riuso di sottoparti di un circuito** permette notevoli riduzioni del costo di sistemi multi-uscita
  - La sintesi a due livelli sfrutta in modo limitato il riuso solo sui termini prodotto
- I sistemi digitali sono in genere **descritti a livello register-transfer** come uno schematico che interconnette varie unità funzionali
  - Tale schematico si adatta poco ad un modello di circuito a due livelli
- Si abbandona quindi il modello di riferimento a due livelli per considerare un modello più generale, detto **circuito multilivello**

**Esempio di circuito multilivello:**
```
a ─┐
   ├─[AND]─┐
b ─┘       ├─────[OR]──┬── out1
c ─┐       │           │
   ├─[AND]─┘           ├─[AND]── out2
d ─┴───┐               │
       ├─[OR]─┐        │
e ─────┘      │        │
              ├─[AND]──┘
	          │
f ────────────┘
```
(Rete con ingressi a,b,c,d,e,f: AND(a,b) OR AND(c,d) → out1; out1 AND [OR(d,e) AND f] → out2)

---

### Implicazioni del modello multilivello

- Il rilassamento del vincolo dei due livelli porta ad un aumento considerevole del numero di possibili circuiti che realizzano una data funzione
	- La sintesi non può più esser affrontata mediante metodi esatti
	- Si adottano perciò **metodi euristici**
- Il processo di ottimizzazione multilivello può avere impatti contrastanti su area e latenza del circuito
	- Nella sintesi a due livelli l'ottimizzazione della complessità porta ad una minimizzazione dell'area e implicitamente anche della latenza
	- Nella sintesi a più livelli le due metriche non procedono nella stessa direzione. Possiamo quindi:
		- Minimizzare l'area (con vincolo sulla latenza)
		- Minimizzare la latenza (con vincolo sull'area)

---

### Modello

La sintesi multilivello adotta una rappresentazione del circuito combinatorio basata su un **grafo diretto aciclico**.

```
i1 ─┬──────► a = i1 + i2 ─┐
i2 ─┼──┬──────────────────┼──► b = a·i3 + i2 ──► d = b·c ───► o1
i3 ─┴──┴───► c = i1 + i3 ─┴─────────────────────────────────► o2
```

- **Nodi di ingresso**: rappresentano gli ingressi principali del circuito (i1, i2, i3)
- **Nodi interni**: sono sottoparti della rete combinatoria a cui è associata una funzione logica a singola uscita (a, b, c, d)
- **Nodi di uscita**: rappresentano le uscite principali del circuito (o1, o2)
- Gli archi rappresentano le connessioni dal nodo che definisce una variabile al nodo che la usa

**Modello comportamentale/strutturale:**
- **Strutturale**: rappresenta le connessioni tra sottoparti
- **Comportamentale**: ad ogni nodo è associata una funzione logica espressa mediante un'espressione a due livelli con una sola uscita

**Elenco di equazioni equivalente al grafo:**
```
a  = i1 + i2
c  = i1 + i3
b  = a·i3 + i2
d  = b·c
o1 = d
o2 = c
```

---

### Sintesi multilivello

- La sintesi di circuiti multilivello si basa sull'applicazione iterativa di una sequenza di **trasformazioni** per manipolare la rete
- Ciascun tipo di trasformazione è descritto mediante un algoritmo
	- Si basa sulle regole dell'algebra booleana per modificare la rete
	- **Preserva l'equivalenza logica del circuito ai morsetti**
- La sequenza di trasformazioni da applicare non è prefissata
	- Differenti sequenze portano a risultati differenti
- La sintesi si ferma quando le trasformazioni non portano più ad alcun beneficio

---

### Figure di merito

La rete è valutata mediante due figure di merito:
- **Area**: numero di letterali
- **Latenza**: lunghezza del percorso critico dagli ingressi alle uscite assumendo che ciascun nodo abbia un ritardo unitario

**Esempio** (stesso grafo di sopra: i1,i2,i3 → a,c → b → d → o1,o2):
```
Area = 2 + 3 + 2 + 2 = 9
Latenza = 3 (il percorso critico va da i1 a o1)
```

---

### Trasformazioni

Esistono due classi di trasformazioni:
- **Trasformazioni locali**: modificano l'espressione all'interno di un nodo lasciando invariata la topologia complessiva della rete
- **Trasformazioni globali**: modificano sia l'espressione di uno o più nodi che anche la topologia complessiva della rete

---

## Trasformazioni (dettaglio)

### Elenco delle operazioni

- **Valutazione del costo**
	- [[Trasformazione Cost|cost()]]
- **Trasformazioni locali**
	- [[Trasformazione Simplify|simplify()]]
	- [[Trasformazione Factor|factor()]]
- **Trasformazioni globali**
	- [[Trasformazione Eliminate|eliminate()]]
	- [[Trasformazione Sweep|sweep()]]
	- [[Trasformazione Substitute|substitute()]]
	- [[Trasformazione Extract|extract()]]
	- [[Trasformazione Decompose|decompose()]]
