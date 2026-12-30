Informalmente, programmare significa far fare qualcosa a un computer. Un programma è una serie di comandi che vengono dati al computer perché faccia qualcosa.

"Algoritmo" è una parola abbastanza nota, cosa che non si può dire della sua definizione. Il concetto di algoritmo è alla base della programmazione. È un concetto che esiste dal 1200, ma che è diventato molto utile con l'avvento dei computer.

> Definizione
> **Algoritmo**
> Un insieme finito (non infinito) e ordinato (con una sequenza precisa) di passi univoci (interpretabili solo in un modo), ciascuno eseguibile in una quantità finita di tempo, che definiscono un processo che termina (non si ripete all'infinito).

Il concetto di algoritmo si applica anche fuori dai computer e dai linguaggi di programmazione. Puoi programmare un essere umano in italiano, o con delle immagini. Degli esempi sono le istruzioni dei lego, le istruzioni dell'IKEA, e le ricette. Le ricette sono un esempio di algoritmo che tornerà utile quando entreremo più nei dettagli.

Si può avere un algoritmo che non termina mai, anche se ha un numero finito di passi. Un passo può essere infinito:
1. Prendi un cacciavite.
2. Aspetta $\infty$ secondi.
3. Rimetti a posto il cacciavite.

Oppure l'algoritmo si può ripetere all'infinito:
1. Prendi un cacciavite.
2. Rimetti a posto il cacciavite.
3. Se hai rimesso a posto un cacciavite, torna al passo 1.

Quest'ultimo ci fa notare due tipi importanti di passaggi (*istruzioni*):
- Se A, fai B.
- Torna al passo X.

Queste sono dette *istruzioni condizionali* e *istruzioni di salto*, due concetti alla base della programmazione.

Se con un linguaggio di programmazione possiamo scrivere condizionali e salti, il linguaggio è detto *Turing-completo*, o *Turing-compatibile*. I computer moderni sono basati sulla Turing-compatibilità, cioè se un linguaggio (o macchinario) è Turing-compatibile, allora può fare tutti i calcoli che può fare un computer (anche se scomodamente).

In JavaScript, un algoritmo è semplicemente una serie di istruzioni. Con quello che abbiamo visto ora, non possiamo ancora scrivere algoritmi che contengono salti e condizionali, solo algoritmi molto semplici come:

```JS
let nome = "Aldo"
let cognome = "Baglio"
let nomeCompleto = nome + " " + cognome
```

Questo è un algoritmo che ti dice come capire il nome completo sapendo il nome e il cognome.

**[[Comune/JS/Imparare/Condizionali|Prossimo capitolo]]**