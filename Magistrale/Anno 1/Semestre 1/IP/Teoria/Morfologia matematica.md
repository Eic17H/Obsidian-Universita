---
cssclasses:
  - ip
---
Il linguaggio della ==Morfologia Matematica== è la <span class="am">[[Teoria degli Insiemi|teoria degli insiemi]]</span>. Lavoriamo su $\mathbb Z^2$, dato $A$ che è un insieme in $\mathbb Z^2$ con componenti $(x,y)$, possiamo avere $A \ni w = (x,y)$. Si applicano i soliti operatori binari, ma un nuovo operatore unario diventa rilevante, la *==riflessione==*, $\hat B$, che è proprio il riflesso che conosciamo, e la traslazione, che prende in input un insieme e un punto (trattato come vettore).

Quindi, finora abbiamo trattato le immagini come funzioni (e le funzioni come matrici). Adesso invece trattiamo le immagini come insiemi, insiemi di pixel che fanno parte dell'immagine (che possono corrispondere a quelli bianchi o quelli neri a seconda del caso).

Vediamo il caso binario, poi possiamo vedere il caso [[Morfologia grayscale|grayscale]].
## Operatori

Date due immagini, che sono due insiemi, si applicano:
- L'intersezione, $A \cap B$;
- L'unione, $A \cup B$;
- La differenza, $A \setminus B$ o $A - B$;
- Il complemento, $A^c$

Ci sono inoltre nuovi operatori:
- La riflessione, $\hat B = \{w\ |\ w=-b\ \forall\ b \in B\}$;
- La traslazione rispetto a un punto, $(B)_z=\{c\ |\ c=b+z\ \forall\ b \in B\}$.
## Elemento strutturante (SE)

Un ==elemento strutturante== è un piccolo insieme, essenzialmente una piccola immagine binaria che rappresentiamo come matrice rettangolare. Un pixel è scelto come ==centro==.

Tutti i pixel che appartengono all'SE sono essenzialmente gli input, e il centro è l'output. La nuova immagine si ottiene applicando l'SE su tutti i pixel dell'immagine. Ha più senso ora che vediamo delle trasformazioni.

Otteniamo immagini diverse in output a seconda della grandezza e della forma dell'SE.

## Trasformazioni

### Base

Le due operazioni su cui si basano le altre, l'erosione $\ominus$ e la dilatazione $\oplus$ sono i duali l'una dell'altra. Infatti $(A \ominus B)^c = A^c \oplus \hat B$ e $(A \oplus B)^c = A^c \ominus \hat B$.
#### Erosione

Per ogni pixel dell'immagine in input, posizionaci il centro dell'SE. Se *tutti* i pixel dell'SE corrispondono a pixel dell'immagine, disegna un pixel a quella coordinata in output, altrimenti niente.

![[Pasted image 20261217202658.png]]

Rende un'immagine più piccola, consumando i bordi.

L'erosione di un'immagine $A$, applicando l'SE $B$, si scrive $A \ominus B$, e si può definire in questi modi:$$A \ominus B = \{z\ |\ (B)_z \subseteq A\} \qquad A \ominus B = \{z\ |\ (B)_z \cap A^c = \emptyset\}$$
Un'immagine erosa con SE quadrati di diverse dimensioni:
![[Pasted image 20261217203208.png|333]]

L'erosione è utile per rimuovere strutture più piccole dell'SE, a seconda anche della forma, ma restringe anche le forme.
#### Dilatazione

L'opposto, se l'erosione è un $\land$, la dilatazione è un $\lor$. Nella formula, $B$ è riflesso, non so perché:$$A \oplus B = \{z\ |\ (\hat B)_z \cap A \neq \emptyset\} \qquad A \oplus B = \{z\ |\ [(\hat B)_z \cap A] \subseteq A\}$$
![[Pasted image 20261217203506.png]]

La dilatazione riempie i buchi più piccoli dell'SE, ma allarga anche le forme.

### Combinazione

Abbiamo visto come rimuovere strutture extra o tappare i buchi, ma in questo modo stiamo anche modificando la forma dell'immagine allargandola o restringendola. Per risolvere il problema possiamo combinare gli operatori.

Anche questi sono duali con la stessa formula degli altri due.

#### Apertura (opening)

L'apertura leviga i contorni, spezza i ponticelli ed elimina protrusioni sottili. È l'erosione seguita dalla dilatazione, usando lo stesso SE.$$A\circ B = (A \ominus B) \oplus B$$
![[Pasted image 20261217204321.png]]

L'apertura ha tre proprietà principali:
- $A \circ B \subset A$
- $C \subset D \to C \circ B \subset D \circ B$
- $(A \circ B) \circ B = A \circ B$
#### Chiusura (closing)

La chiusura leviga i contorni, riempie i buchi e collega protrusioni vicine. È l'opposto dell'apertura, quindi prima dilatazione e poi erosione.$$A \bullet B = (A \oplus B) \ominus B$$
![[Pasted image 20261217204621.png]]

Anche qui vediamo tre proprietà:
- $A \subset A \bullet B$
- $C \subset d \to C \bullet B \subset D \bullet B$
- $(A \bullet B) \bullet B = A \bullet B$

#### Hit-or-miss

Questo operatore si applica a un'immagine e *due* SE. Qui infatti indichiamo con $B$ una coppia di SE, $B_1$ e $B_2$. È definita così:$$A*B=(A \ominus B_1)\cap(A^c \ominus B_2)$$
Per esempio ci permette di trovare una configurazione specifica di pixel in un'immagine, mettendo quella configurazione in $B_1$ e il suo complemento in $B_2$.

![[Pasted image 20261217205343.png]]

## Algoritmi

#todo #slide