---
cssclasses:
  - ip
---
Riprendiamo dalla [[Morfologia matematica|versione binaria]].

Usiamo funzioni discrete, chiamiamo l'immagine $f(x,y)$ e l'SE $b(x,y)$. L'SE può essere piatto (binario) o non-piatto, ma il primo caso è più comune.

## Operatori

### Erosione e dilatazione

Dobbiamo ridefinire gli operatori perché si applichino ad avere più di due possibili valori per pixel.

#### SE piatto

Erosione: il minimo nella regione dell'immagine definita dall'SE$$[f \ominus b](x,y)=\min\limits_{(s,t)\in b}\{f(x+s,y+t)\}$$
Dilatazione: il massimo della regione dell'immagine definita dal riflesso dell'SE$$[f \oplus b](x,y)=\max\limits_{(s,t)\in b}\{f(x-s,y-t)\}$$
Erosione e dilatazione con un disco piatto:
![[Pasted image 20261217210448.png]]
#### SE non piatto

Erosione:$$[f \ominus b](x,y)=\min\limits_{(s,t)\in b}\{f(x+s,y+t)-b(s,t)\}$$
Dilatazione:$$[f \oplus b](x,y)=\max\limits_{(s,t)\in b}\{f(x-s,y-t)+b(s,t)\}$$
Se trattiamo un SE piatto come non piatto, la formula si riduce a quella di prima.

### Apertura e chiusura

L'apertura appiattisce i picchi di luminosità, la chiusura appiattisce le valli.

![[Pasted image 20261217211017.png|323]]

Proprietà: #todo #slide 

## Algoritmi

### Smoothing

Applicando opening e closing e opening e closing e così via ingrandendo l'SE, si ottiene uno smoothing dell'immagine.

![[Pasted image 20261217211348.png]]

### Gradiente

La differenza tra la dilatazione e l'erosione, $(f \oplus b)-(f \ominus b)$, mostra il gradiente. Se pensiamo ai bordi ha intuitivamente senso, perché se dilatiamo ed erodiamo, l'interno resta, lo sfondo resta, ma ci sono cambiamenti lungo i bordi.

![[Pasted image 20261217211615.png]]


### Top-hat e bottom-hat

La formula è semplice:$$T_{hat}(f)=f-(f \circ b) \qquad B_{hat}(f)=(f \bullet b)-f$$
Queste due trasformazioni fanno circa la stessa cosa: rimuovono oggetti più piccoli dell'SE. Per esempio, la possiamo usare per estrarre lo sfondo, e con esso l'illuminazione, per dare un'illuminazione più uniforme a un'immagine in modo tale da poter applicare una soglia globale:
![[Pasted image 20261217211921.png]]

### Granulometria

#todo #slide 

### Ricostruzione

Molto figo #todo #slide