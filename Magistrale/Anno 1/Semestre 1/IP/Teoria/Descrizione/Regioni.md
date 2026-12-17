---
cssclasses:
  - ip
---
## Area

Puoi dire l'area e basta (contare i pixel che appartengono all'immagine), l'area della forma coi buchi riempiti, o l'area dell'<span class="ga">[[Convex hull|inviluppo convesso]]</span> della forma.

## Perimetro

Anche qui, perimetro totale (incluso il perimetro dei buchi), perimetro coi buchi riempiti, e perimetro dell'inviluppo convesso.

## Assi

L'asse maggiore è il segmento più lungo interamente contenuto nella forma. Controintuitivamente, l'asse minore è il segmento più lungo interamente contenuto nella forma *perpendicolare all'asse minore*.

### Rapporto d'aspetto (aspect ratio)

Dal rapporto tra la lunghezza degli assi si può calcolare il rapporto d'aspetto. Si sceglie l'asse maggiore come altezza, e$$aspect\ ratio=\dfrac{height}{width}$$
Quindi il rapporto d'aspetto è sempre $\geq 1$.

## Compattezza

Il cerchio è la forma che, a parità di area, ha il minore perimetro, è la forma più compatta. La compattezza si calcola confrontando area e perimetro con la forma ideale, il cerchio, dando al cerchio un punteggio perfetto di $1$:$$compactness=\dfrac{4\pi A}{p^2}$$
### Rotondezza

Concetto simile, ma considerando l'inviluppo convesso. Quindi essenzialmente la compattezza dell'inviluppo convesso. Ignora le "ammaccature".

## Convessità

Confrontiamo la forma col suo inviluppo convesso, confrontandone i perimetri:$$convexity=\dfrac{p_{CH}}{p_{ext}}$$
Importante notare che confrontiamo il perimetro esterno, quindi ignoriamo i buchi.

Ovviamente se la forma è convessa, la sua convessità è $1$. Se non lo è, ha un perimetro più alto del suo inviluppo convesso, quindi la convessità scende.

## Solidità

Stessa cosa, ma con l'area anziché il perimetro:$$solidity=\dfrac{A}{A_{CH}}$$
Qua usiamo tutta l'area, quindi consideriamo anche i buchi. Quindi una forma bucata è poco solida, così come una forma concava.

# Altro

Basta. Sarà importante per il progetto ma la parte topologica e la parte delle tessiture non riesco a farla prima del parziale.