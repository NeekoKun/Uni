#ReL 
> [!abstract]
> La trasformazione simplify() semplifica mediante le operazioni studiate un nodo alla sua forma ottimale a 2 livelli

## Esempio
Sia
$$
f(a,b,c,d) = abcd + ab'cd + abcd'
$$
Allora per ottenere $\text{simplify}(f)$ possiamo risolvere la Mappa di Karnaugh associata:
- $f(a, b,c,d) =\text{on-set}(11, 14, 15)$

| ab/cd | 00  | 01  | 11  | 10  |
| ----- | --- | --- | --- | --- |
| 00    | 0   | 0   | 0   | 0   |
| 01    | 0   | 0   | 0   | 0   |
| 11    | 0   | 0   | 1   | 1   |
| 10    | 0   | 0   | 1   | 0   |
$\implies f(a,b,c,d) = abc+acd$
