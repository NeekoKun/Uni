#ReL 
> [!abstract] 
> La "trasformazione" cost() è meramente una funzione che calcola il costo di un circuito in termini del **Numero di Letterali**

## Example
Considerando
$$
d = a + b + c \\
x = de + ef \\
y = df + e
$$
allora 
$$
\text{cost}(x, y) = \text{cost}(d) + \text{cost}(x) + \text{cost}(y) = 3 + 4 + 3 = \boxed{10}
$$
