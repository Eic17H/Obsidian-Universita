---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Lab/Descrizione/Bordi|Lab]]

Vediamo sei metodi diversi.

## Chain code

### Metodi

È un concetto molto semplice. Tu prendi 4 o 8 direzioni, le numeri, poi parti da un pixel del bordo e vai in senso orario. Se ti sposti per esempio a destra, scrivi `0`, se ti sposti in alto scrivi `1` e così via.

![[Pasted image 20261217235535.png]]

Questo metodo è molto suscettibile al rumore, e risulta in un codice molto lungo. Questo si può mitigare usando una griglia più spaziata dei pixel del bordo, quantizzando i punti del bordo ai punti della griglia, al costo di una precisione inferiore.

![[Pasted image 20261217235838.png]]

C'è una terza opzione, simile alla seconda. Questo metodo consiste nel quantizzare il bordo non nelle coordinate, ma nella lunghezza dei segmenti, e poi quantizzare gli angoli.

![[Pasted image 20261217235957.png]]

### Normalizzazione

La stessa forma con lo stesso metodo può avere un codice diverso a seconda del vettore di partenza (diverse rotazioni della stessa stringa). Per normalizzare il codice, bisogna scegliere un metodo che permetta di selezionare una sola rotazione della stringa; per esempio, leggere il codice come numero intero e selezionare la rotazione che corrisponde all'intero più basso, quindi `210` diventa `021`.

La stessa forma può avere codici diversi a seconda della rotazione. Per esempio, una linea dritta può essere `00` o `11` o `22` e così via. Per normalizzare in questo senso, si porta la prima cifra a `0`, cioè si ruota la forma finché il primo segmento non punta a destra. Ovviamente questo si ripercuote anche sul resto della forma, semplicemente nel codice normalizzato $C'$, $C'_i=C_i-C_{i-1}$, di cui poi facciamo il modulo $4$ o $8$ a seconda del metodo usato.

![[Pasted image 20261218000555.png]]

E poi la stessa forma deve essere riconosciuta come tale anche se diventa più grande o più piccola. Semplicemente scaliamo la lunghezza di un singolo vettore sulla base della grandezza totale della forma, per esempio dicendo che la forma va analizzata sempre perché entri in un quadrato di $16 \times 16$ vettori.

### Difetti

Ovviamente il metodo più semplice deve avere molti difetti.
- I codici sono lunghi
- Bisogna correggere per il rumore
- Bisogna correggere per la scala
- Bisogna correggere per la rotazione della stringa
- Bisogna correggere per la rotazione della forma

## Run length code

A prescindere dalla complessità della regione, la rappresentazione si ottiene in una singola passata. Rende semplice calcolare l'area, il diametro semplice, il diametro massimo e minimo, e il minimo rettangolo circoscritto. Il metodo è semplice:
- Disegna linee orizzontali sull'immagine
- Per ogni linea, conta quanti pixel dell'oggetto vi giaciono
- Crea una lista di segmenti (coppia di estremi, o una coppia estremo-lunghezza)

Per esempio:
![[Pasted image 20261218001847.png]]

E non ho capito come estrarre le informazioni quindi ecco un'immagine:

![[Pasted image 20261218002055.png]]

## Signature (firma)

Riduciamo l'immagine bidimensionale a una funzione monodimensionale che ne rappresenta il bordo. Vediamo due metodi diversi.

### Distanza in funzione dell'angolo

Prendi il centroide, e per ogni angolo $\theta$, $f(\theta)$ è la distanza tra il punto a cui punta quell'angolo e il centroide.

Per chi sa qualcosa in più di quello che facciamo ad analisi, sono le coordinate radiali dei numeri complessi. E per chi ha mai giocato con Desmos, è come quando fai una funzione $r=f(\theta)$ anziché $y=f(x)$:
![[Pasted image 20261218002948.png]]

![[Pasted image 20261218003016.png]]

Ha dei pregi:
- È invariante alla traslazione
- Si può normalizzare l'angolo di partenza, come scegliendo quello con raggio massimo o minimo
- Si può normalizzare per la scala, fissando a un valore costante il raggio massimo o medio.
- È facile da computare
- Resiste al rumore

Ma ha dei grossi difetti con le forme convesse. La convessità può spostare molto il centroide e distorcere la funzione, rendendo molto diverse forme che dovrebbero essere simili:

![[Pasted image 20261218003253.png]]

### Slope density function

Essenzialmente parti da un punto sul bordo, ti segni l'angolo, e più cammini lungo il bordo più ti segni l'angolo. La $x$ del grafico è quanto hai camminato, la $y$ è l'angolo in quel punto.

![[Pasted image 20261218003353.png]]

## Altri

No basta