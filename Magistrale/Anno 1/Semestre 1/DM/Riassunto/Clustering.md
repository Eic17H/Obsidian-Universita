Col clustering raggruppiamo oggetti non etichettati in gruppi formati da oggetti che sono simili tra loro e diversi dagli oggetti degli altri gruppi. È simile alla classificazione, ma le categorie sono scelte dal modello sulla base dei dati, anziché essere scelte in anticipo. Vedi per esempio <span class="ip">[[Otsu]]</span>, che clustera livelli di grigio in "chiari" e "scuri".

I cluster sono scelti sulla base di:
- Gruppi compatti, con punti vicini
- Gruppi ben separati, lontani tra loro
- Regioni dense circondate da spazi sparsi
- Regioni connesse
- Componenti probabilistiche

Possiamo descrivere i metodi sulla base di diverse caratteristiche:
- Idea del cluster: centroide, similarità, ...
- Forma: convessa, arbitraria, ellittica, flessibile, compatta, ...
- Rumore
- Membership: soft (un oggetto può appartenere a più cluster), hard (uno solo).
- $k$: non ho capito cos'è, ma può essere sì, no, di solito, o opzionale

Vediamo diversi metodi.

## K-Means

Partizioniamo i dati in un numero fisso $k$ di partizioni. Poi si cicla:

- Calcola il centroide di ciascuna partizione.
- Assegna ogni oggetto al centroide più vicino.
- Se le partizioni sono rimaste uguali, termina.

Nessuno dei due passi può aumentare l'SSE, quindi l'algoritmo termina in un minimo locale. Non necessariamente in un minimo globale.

C'è una versione migliorata, K-Means++, che sceglie i centroidi in modo migliore, in modo tale da convergere più in fretta e su una soluzione tendenzialmente migliore:
- Il primo centroide è un data point a caso.
- Ripeti:
	- Per ogni data point, trova il centroide più vicino, e assegna al data point la distanza al quadrato tra il data point e il centroide.
	- Seleziona un nuovo centroide usando come probabilità quei valori.
	- Ripeti finché non ci sono abbastanza centroidi.

Se $k$ è troppo basso, raggruppi insieme gruppi diversi (sottosegmentazione). Se è troppo alto, separi gruppi (sovrasegmentazione).

I difetti sono forme particolari dei gruppi. Infatti, usando i centroidi, assumiamo gruppi compatti, sferici, convessi, e di taglie simili.

- Forme strane come due mezzelune che si incrociano sono tagliate perché assumiamo confini dritti tra i cluster (simile a <span class="ga">[[Voronoi diagram|Voronoi]]</span>).
- Cluster di grandezze o densità diverse sono separati o uniti quando non dovrebbero.
- Gli outlier spostano i centroidi.
- Le feature con più range hanno più influenza.
- Ogni punto è in un solo cluster, quindi non ammette incertezza o rumore.

## Clustering gerarchico

Essenzialmente <span class="ip">[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Segmentazione/Regioni|region growing e split-and-merge]]</span>:
- Agglomerativo (bottom-up, più comune): all'inizio ogni punto è un cluster, poi ogni cluster si fonde col cluster più vicino finché non siamo soddisfatti.
- Divisivo (top-down): all'inizio c'è un unico cluster, poi lo si separa finché non si è soddisfatti.

Si fondono due cluster quando la *distanza tra gruppi* è bassa. Questa distanza va definita, ed è detta *linkage*. La scelta del linkage determina il risultato. Dati i due cluster $A$ e $B$ visti come insiemi:
- Singolo: il minimo delle distanze tra ogni coppia $(a,b)$, dà lunghe catene.
- Completo: il massimo delle distanze, dà cluster compatti.
- Medio: la media delle distanze, compromesso bilanciato.
- Ward: $SSE(A \cup B)-SSE(A)-SSE(B)$, tra i merge possibili, facciamo quello che aumenta meno l'SSE, creando cluster compatti e bilanciati, nello spirito di K-Means.

La gerarchia si disegna come diagramma ad albero, o se vuoi essere figo come *dendrogramma* (TN: dendro significa albero). Ogni livello (generazione insomma) raddoppia il numero di cluster, e possiamo fare un clustering *flat* tagliando tutti i rami allo stesso livello.

## Clustering basato sulla densità

Cambiamo la definizione di cluster. Un cluster è una regione connessa (contigua) dove i punti sono *densi*, e i cluster sono separati da regioni in cui i punti sono sparsi. Non usiamo centroidi né forme, quindi vanno bene anche forme strane. In più, i punti nelle regioni sparse non appartengono a nessun cluster, ma al rumore.

### DBSCAN

**Density-Based Spatial Clustering of Applications with Noise** trasforma il concetto in un algoritmo con due parametri:
- Il raggio $\varepsilon$ definisce l'intorno (neighborhood) di un punto: $N_\varepsilon(p)=\{q\ :\ d(p,q)\leq\varepsilon\}$
- $MinPts$ è la soglia minima di punti all'interno dell'intorno di un punto perché l'intorno sia considerato denso (il punto stesso contribuisce al conteggio).

Così ci sono tre tipi di punto, categorizzati sulla base dei loro intorni:
- *Core*: $|N_\varepsilon|\geq MinPts$, densi
- *Border*: $0 < |N_\varepsilon| < MinPts$
- *Noise*: $|N_\varepsilon|=0$, completamente isolati

Un border nell'intorno di un core si unisce al cluster di quel core.

L'algoritmo si espande dai punti core:
- Scegli un punto $p$ non visitato, e se è core fai partire un cluster.
- Aggiungi $N_\varepsilon(p)$ al cluster.
- Per ogni $q \in N_\varepsilon(p)$, se $q$ è core, aggiungi $N_\varepsilon$ al cluster e ricorri su $q$.
- Ripeti finché tutti i punti core sono stati visitati.

Se $\varepsilon$ è piccolo, si separano i cluster che dovrebbero essere uniti, e si trattano molti punti come rumore quando non dovrebbero. Se invece è grande, si uniscono cluster che dovrebbero essere separati e si tratta il rumore come dati. Se $MinPts$ è piccolo si creano molti cluster, anche cluster piccoli dove dovrebbe esserci rumore. Se invece è grande etichettiamo troppi punti come rumore.

Limiti:
- Un singolo $\varepsilon$ non è adatto a un dataset che contiene sia gruppi densi che sparsi.
- Con tante dimensioni le distanze si concentrano e c'è troppa poca differenza tra densità alta e bassa.
- Undefined behavior quando un punto border fa parte dell'intorno di più core, dipende dall'ordine in cui vengono processati i dati.
- Se il dataset non è ordinato correttamente, computare $N_\varepsilon()$ è molto dispendioso.

#### HDBSCAN

HDBSCAN rimuove la necessità di avere un solo $\varepsilon$. Non ho capito. Fa una gerarchia di cluster su tutti i livelli di densità e poi tiene i cluster più *stabili*, cioè quelli che persistono su più livelli di densità.

Ok forse praticamente fa cluster con tanti $\varepsilon$ diversi e tiene quelli che esistono con tanti $\varepsilon$ diversi. Non farò il disegno ma è come una sfera che passa per un piano, e cerchiamo il volume maggiore (o l'altezza maggiore?).

## Altro

Gaussian Mixture Model è probabilistico, facciamo finta che i dati siano generati da gaussiane e poi capiamo quali gaussiane sarebbero (concettualmente simile alla <span class="csmn">[[Triennale/Anno 2/Semestre 2/CSMN/Teoria/Equazioni non lineari/Serie di Taylor|Serie di Taylor]]</span> credo).

Mean shift clustering è interessante, non riscrivo la spiegazione ma [il concetto è interessante e l'ho mezzo capito da un video di teoria dei colori spiegato da un geologo usando Minecraft](https://www.youtube.com/watch?v=HuW9qJbL0xM).

## Come si valuta il clustering

Boh. Basta.