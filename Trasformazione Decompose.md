#ReL 
> [!abstract]
> La Trasformazione $\text{decompose}(f, a, b, \dots)$ estrae dal nodo $f$ $2^k$ nuovi nodi mediante il [[Teorema di Espansione di Shannon]]

## Esempio
$$
f = a'b + c + ad
$$
$$
\implies \text{decompose}(f, a) = \begin{cases}
f   & = a \cdot fa + a' \cdot fa' \\
fa  & = c + d \\
fa' & = b + c
\end{cases}
$$