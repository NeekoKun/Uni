#ReL 
> [!abstract]
> La trasformazione factor() fattorizza l'espressione di un nodo, espressa su 2 livelli, ottenendo un'espressione su più livelli

## Algoritmo
1. Individuare il letterale che compare più volte nel nodo
2. Raccogliere a fattor comune il letterale
3. Si ripete ricorsivamente la trasformazione sulle due SoP rimanenti

## Esempio
$f(a,b,c,d) = acd + a'bc' + a'bd' + b'cd$

| Mintermine | a   | a'  | b   | b'  | c   | c'  | d   | d'  |
| ---------- | --- | --- | --- | --- | --- | --- | --- | --- |
| acd        | 1   | 0   | 0   | 0   | 1   | 0   | 1   | 0   |
| a'bc'      | 0   | 1   | 1   | 0   | 0   | 1   | 0   | 0   |
| a'bd'      | 0   | 1   | 1   | 0   | 0   | 0   | 0   | 1   |
| b'cd       | 0   | 0   | 0   | 1   | 1   | 0   | 1   | 0   |
1. cd compare 2 volte
	- Raccogliamo cd ottenendo $$f(a,b,c,d) = cd(a + b') + a'bc' + a'bd'$$
2. a'b compare 2 volte
	- Raccogliamo a'b ottenendo $$f(a,b,c,d) = cd(a + b') + a'b(c' + d')$$
Costo = 8