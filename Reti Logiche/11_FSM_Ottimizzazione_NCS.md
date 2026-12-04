# Reti Logiche — Riduzione degli stati per le macchine non completamente specificate
## Introduzione

### Macchine non completamente specificate

Come per le reti combinatorie, anche nelle reti sequenziali esistono le **condizioni di indifferenza**. Per alcune configurazioni degli stessi ingressi e dello stato presente non sono specificati gli stessi stati prossimi e/o le configurazioni d'uscita.

**Esempio:**
| | 0 | 1 | |
|---|---|---|---|
| a | e/0 | a/0 | |
| b | d/0 | b/0 | |
| c | e/- | -/- | ← esempio di **transizione non possibile** |
| d | a/1 | a/1 | |
| e | a/- | b/- | ← esempio di **uscita non osservabile** |

---

### Riduzione del numero degli stati

La riduzione del numero degli stati è ricondotta alla individuazione di una macchina ridotta **compatibile** con quella data. Il metodo di riduzione è simile a quello per macchine completamente specificate, ma si basa sulla proprietà di **compatibilità** tra stati, invece che su quella di **indistinguibilità**.

*(Domanda guida: come tratto le condizioni di indifferenza?)*

---

### Sequenza di ingresso applicabile e stati compatibili

Una **sequenza di ingresso applicabile** a partire da uno stato si è tale se la funzione stato prossimo δ è specificata per ogni simbolo d'ingresso della sequenza, tranne al più l'ultimo.

Data una macchina non completamente specificata, due stati si e sj si dicono **compatibili** se:
- Partendo da si e da sj
- Usando ogni possibile sequenza di ingresso applicabile Iα
- Si ottengono le stesse sequenze d'uscita ovunque queste siano specificate

La compatibilità tra si e sj si indica con: **si ∨ sj**

---

### Compatibilità

La compatibilità è una relazione **meno forte** della indistinguibilità: **non è una relazione di equivalenza!**

Valgono le proprietà:
- **Riflessiva:** si ∨ si
- **Simmetrica:** se si ∨ sj allora sj ∨ si

**Non vale la proprietà transitiva!** Se si ∨ sj e sj ∨ sk può **non** essere si ∨ sk.

---

### Esempio (non transitività della compatibilità)

Date sequenze applicabili, si ∨ sj e sj ∨ sk ma **NON** si ∨ sk («stesse sequenze d'uscita ovunque queste siano specificate»):

| | T=0 | T=1 | T=2 | T=3 | T=4 | T=5 |
|---|---|---|---|---|---|---|
| Sequenza di uscita – si | 0 | 1 | - | 1 | 1 | 0 |
| Sequenza di uscita – sj | 0 | 1 | 1 | - | 1 | 0 |
| Sequenza di uscita – sk | 0 | - | - | 0 | 1 | 0 |

- Confrontando si e sj: nessun conflitto sui valori specificati → **si ∨ sj**
- Confrontando sj e sk: nessun conflitto sui valori specificati → **sj ∨ sk**
- Confrontando si e sk: al tempo T=3, si=1 mentre sk=0 → conflitto → **si ✗ sk** (non compatibili)

---

# Reti Logiche — Riduzione degli stati per le macchine non completamente specificate
## Compatibilità degli stati

### Stati Compatibili: Paull-Unger

La regola di Paull-Unger è stata estesa per trattare il caso delle macchine non completamente specificate. Due stati sono **compatibili** se e solo se, per ogni simbolo di ingresso iα, valgono entrambe le seguenti relazioni:
- **λ(si,iα) = λ(sj,iα)** — i valori di uscita sono identici se ambedue specificati; se uno o entrambi non sono specificati l'uguaglianza si ritiene soddisfatta
- **δ(si,iα) ∨ δ(sj,iα)** — gli stati prossimi sono compatibili se ambedue specificati; se uno o entrambi non sono specificati la compatibilità si ritiene soddisfatta

---

### Stati Compatibili: Paull-Unger (2)

L'analisi di tutte le coppie di stati può portare ad una delle tre condizioni:
1. **si ✗ sj** — stati **non compatibili**: se i simboli d'uscita sono diversi e/o se gli stati prossimi sono già stati verificati come non compatibili
2. **si ∨ sj** — stati **compatibili**: se i simboli d'uscita sono uguali e se gli stati prossimi sono lo stesso stato o sono gli stessi stati in considerazione (si e sj)
3. **Compatibilità condizionata:** insieme di coppie di stati che devono essere (e rimanere) compatibili affinché la coppia in oggetto sia compatibile

---

### Tabella delle implicazioni

Le relazioni di compatibilità si identificano con la **tabella delle implicazioni**, costruita come nel caso della indistinguibilità.
- L'analisi della tabella consente di propagare le **incompatibilità** (distinguibilità), ma **non** di risolvere i vincoli di compatibilità condizionata

---

### Grafo delle compatibilità

La relazione di compatibilità **non è transitiva**:
- Non si può concludere che le compatibilità siano soddisfatte se non si verifica una distinguibilità
- I vincoli di compatibilità vanno mantenuti per la costruzione del **grafo delle compatibilità**

Il grafo di compatibilità **non è necessariamente composto da partizioni disgiunte** come accadeva per quello di equivalenza.

---

### Classi di compatibilità

La riduzione del numero degli stati avviene attraverso l'analisi del grafo e la ricerca del numero minimo di **classi di compatibilità** che rispettano i vincoli. Esistono tre livelli:
- **Classi di compatibilità**
- **Classi di compatibilità prime**
- **Classi di massima compatibilità**

---

### Classe di compatibilità

Insieme di stati compatibili fra di loro **a coppie**. Sul grafo di compatibilità una classe di compatibilità è rappresentata da un **sottografo completo**.

**Esempio:** grafo con nodi a, b, c, d, e e archi (compatibilità a coppie): ab, ac, ae, bc, ce, cd, de.

**Classi di compatibilità:**
- Singoli stati: a, b, c, d, e
- Coppie: ab, ac, ae, bc, ce, cd, de
- Terne: abc, aec, dec

---

### Classe di compatibilità prime

È una classe di compatibilità per la quale non esiste alcun'altra classe di compatibilità che la ricopra interamente; laddove esista un'altra classe che la ricopra interamente, quest'ultima ha un insieme di vincoli che include in maniera stretta quelli della classe in esame.

**Classi di compatibilità PRIME** (stesso esempio): a, b, c, d, e; ab, ac, ae, bc, ce, cd, de; abc, aec, dec.

---

### Classe di massima compatibilità

È una classe di compatibilità per la quale non esiste alcun'altra classe che la ricopra interamente — cioè un **sottografo completo del grafo delle compatibilità non appartenente a nessun altro sottografo completo**.

Le classi di massima compatibilità **non generano una partizione** tra gli stati (non sono disgiunte).

**Classi di MASSIMA compatibilità** (stesso esempio): abc, aec, dec (le classi singole e le coppie sono "classi non coperte" da altre più grandi, quindi non sono di massima compatibilità se già incluse in abc/aec/dec).

---

### Insieme chiuso di classi di compatibilità

Gli stati ridotti sono derivati da un **sottoinsieme delle classi di compatibilità** in cui sono presenti tutti gli stati originali. Il sottoinsieme deve essere **chiuso**:
- Per ogni classe considerata, l'insieme degli stati futuri relativi ad ogni valore di ingresso è contenuto in una stessa classe (tutti i vincoli sono rispettati dai sottoinsiemi scelti)

**Esempio di insieme chiuso:** `(abc), (de)` — le classi abc e de coprono tutti gli stati {a,b,c,d,e} e rispettano i vincoli di compatibilità (chiuso).

**Esempio di insieme NON chiuso:** `(ab), (ced)` — non tutti i vincoli richiesti dalle transizioni sono rispettati da queste classi.

---

### Tabella degli stati della macchina ridotta

Il problema della minimizzazione del numero di stati di una macchina non completamente specificata equivale a:
> Trovare il più piccolo insieme chiuso di classi di compatibilità che copre tutti gli stati della macchina

Gli stati ridotti sono le classi di compatibilità individuate. Per ogni nuovo stato:
- Lo stato prossimo è composto dallo stato che include l'insieme degli stati prossimi della classe considerata
- L'uscita è quella associata alle uscite della classe considerata

**Esempio:**

Insieme chiuso di classi: s0={a,b,c}, s1={d,e}

Tabella degli stati ridotta:
| | 0 | 1 |
|---|---|---|
| s0 | s1/0 | s0/0 |
| s1 | s0/1 | s0/1 |

---

### Tabella degli stati della macchina ridotta — casi particolari

**Caso 1 — Uscite o stati prossimi non specificati:** si mantengono le condizioni di indifferenza.

**Esempio:**
```
s0 = {X,Y}, s1 = {Z,K}, s2 = {Z,V}
```
Se sia X che Y hanno uscita non specificata per l'ingresso 0, la riga risultante S0 mantiene il don't care: `S0: (0)→ -/1, (1)→ ?/-`

**Caso 2 — Stato della macchina originaria presente in più classi di compatibilità:** è **arbitrario** scegliere la classe a cui appartiene, in caso sia l'unico stato prossimo specificato nella tabella originaria.

**Esempio:** se lo stato prossimo Z appartiene sia a s1 che a s2, e nella tabella originale è l'unico stato prossimo specificato per una data transizione, si può scegliere arbitrariamente **s1 oppure s2** come stato prossimo nella tabella ridotta: `S0: (1)→ {s1 o s2}/-`

---

### Eliminazione degli stati irraggiungibili (caso non completamente specificato)

Anche per le macchine non completamente specificate gli stati irraggiungibili devono essere eliminati. Gli stati sono definiti irraggiungibili se non sono raggiungibili dallo stato di reset con alcuna sequenza di ingresso applicabile.
- L'analisi di raggiungibilità si interrompe quando si incontra una transizione non specificata

**Esempio:**

| | In=0 | In=1 |
|---|---|---|
| Rst | b/0 | c/0 |
| b | e/0 | -/1 |
| c | Rst/0 | c/- |
| d | b/- | e/1 |
| e | c/0 | Rst/0 |

```
Rst  -> {b;c}         1° passo
{b;c} -> {e;-}{Rst;c}  2° passo
e    -> {c;Rst}        3° passo
```
**Stati raggiungibili:** {Rst, b, c, e}. Lo stato **d** (irraggiungibile) viene eliminato.

---

# Reti Logiche — Riduzione degli stati per le macchine non completamente specificate
## Identificazione delle classi di massima compatibilità

### Insieme chiuso di classi di compatibilità

Per trovare la macchina compatibile minima è necessario ricorrere ad **algoritmi esaustivi**. La macchina minima può **non essere unica**.

Esistono anche tecniche non esaustive ed **euristiche** che consentono di identificare un insieme ridotto e chiuso di classi che copre la macchina data. Uno di questi si basa sull'uso diretto delle **classi di massima compatibilità**:
- L'insieme di tutte le classi di massima compatibilità è **chiuso** e copre l'insieme S degli stati
- La soluzione porta ad un numero di stati possibilmente inferiore di quello della macchina di partenza
- La soluzione **non è necessariamente quella minima**

---

### Ricerca delle classi di massima compatibilità (I)

La definizione delle classi di massima compatibilità può avvenire individuando direttamente sul grafo tutti i **più grandi sottografi completi**.

**Esempio (stesso grafo di compatibilità a,b,c,d,e con archi ab,ac,ae,bc,ce,cd,de):**

**Classi di massima compatibilità:**
- {a,b,c} — vincolata a {(d,e)}
- {a,c,e} — vincolata a {(a,b);(b,c)}
- {c,d,e} — vincolata a {(a,b);(a,e);(a,c);(b,c)}

---

### Ricerca delle classi di massima compatibilità (II)

Lavorare direttamente sul grafo non è un approccio che scala con la sua dimensione. Uno dei metodi algoritmici che usa la tabella delle implicazioni è quello basato sulla costruzione dell'**albero dei compatibili massimi**.

---

### Albero dei compatibili massimi — costruzione

La radice dell'albero è costituita da **tutti gli stati** della macchina (elencati secondo l'ordine presente nella tabella delle implicazioni): `abcde`

**Passo 1:** si analizza il primo stato a sinistra contenuto nella radice (es. `a`). Dalla radice vengono costruiti 2 nuovi nodi:
- A sinistra: tutti gli stati della radice **tranne** lo stato corrente → `bcde`
- A destra: lo stato in esame e tutti i successivi ad esso compatibili (dedotti dalla colonna corrispondente nella tabella delle implicazioni) → `abce`

**Passo successivo:** si procede analizzando gli stati uno alla volta secondo l'ordine della tabella delle implicazioni. Ogni stato (ad eccezione dell'ultimo) genera un livello dell'albero. Ad ogni livello vengono generati 2 nuovi nodi:
- A sinistra: tutti gli stati del nodo di partenza **tranne** lo stato corrente
- A destra: tutti gli stati del nodo di partenza già analizzati, lo stato in esame, e tutti i successivi ad esso compatibili

Se lo stato corrente non è contenuto nel nodo in esame, esso viene propagato al livello successivo senza generare nuovi nodi.

**Regole di terminazione:**
- Ogni nodo è costituito da un elenco di stati possibilmente compatibili: la compatibilità è già verificata con tutti gli stati fino a quello in esame, e deve essere ancora verificata con i successivi
- Se un nodo è costituito da stati **tutti già analizzati** (tranne al più l'ultimo), l'analisi relativa a quel nodo è terminata e il nodo è una **foglia** dell'albero → tale nodo costituisce una **classe di massima compatibilità**
- Se un nodo è costituito da un insieme di stati **già compresi** in un altro nodo dello stesso livello o in un nodo foglia già trovato, il nodo può essere **eliminato** e il ramo viene tagliato
- L'algoritmo termina quando sono stati analizzati tutti gli stati tranne uno. Tutti i **nodi foglia** costituiscono le classi di massima compatibilità

**Sviluppo dell'esempio** (schematico, dalla radice `abcde`):
```
abcde
├── (elimina a) → bcde
│                  ├── (elimina b) → cde
│                  │                  ├── (elimina c) → de       [foglia? verificare]
│                  │                  └── (con c) → ce → cde     [ramo]
│                  └── (con b) → bc                    [foglia: bc]
└── (con a) → abce
              ├── (elimina b) → ace
              │                 ├── (elimina c) → ae → ace       [ramo]
              │                 └── (con c) → ac → ace           [ramo]
              └── (con b) → abc                        [foglia: abc]
```
(La struttura esatta dei rami dipende dalla tabella delle implicazioni della macchina specifica; il procedimento generale è quello sopra descritto.)

**Foglie risultanti (classi di massima compatibilità):** ad esempio `cde`, `bc`, `ace`, `abc` (a seconda dell'esempio specifico trattato).

---

### Tabella degli stati della macchina ridotta (esempio finale)

**Classi di massima compatibilità individuate:**
- S0 = {a,b,c}
- S1 = {a,c,e}
- S2 = {c,d,e}

Tabella degli stati originale:
| | 0 | 1 |
|---|---|---|
| a | e/0 | a/0 |
| b | d/0 | b/0 |
| c | e/- | c/- |
| d | a/1 | a/1 |
| e | a/- | b/- |

Tabella degli stati ridotta (usando le classi di massima compatibilità):
| | 0 | 1 |
|---|---|---|
| S0 | S2/0 | S0/0 |
| S1 | S1/0 | S0/0 |
| S2 | S1/1 | S0/1 |

> Questo esempio mostra come l'uso delle classi di massima compatibilità **non sempre porti alla forma minima**: come visto in precedenza, esisteva anche una soluzione con solo **2 stati**, S0={a,b,c} e S1={d,e}, che è quindi più compatta della soluzione a 3 stati ottenuta con l'approccio delle classi di massima compatibilità.
