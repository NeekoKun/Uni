#ReL 
> [!abstract]
> La normalizzazione di un numero in virgola mobile serve per passare da un numero senza l'1 implicito davanti alla mantissa, ad uno con.

## Algoritmo
Per normalizzare un numero con mantissa M' e esponente n:
1. Si shifta M' a sinistra fino al primo 1, incluso, per ottenere M
2. Sia k il numero di posizioni shiftate di M, si sottrae k ad n per ottenere il nuovo esponente E