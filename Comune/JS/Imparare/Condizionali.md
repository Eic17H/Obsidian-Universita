Abbiamo parlato di condizionali e salto. Le pure istruzioni di salto non si usano più perché rendono il codice più difficile da capire a occhio, ci sono invece istruzioni che includono insieme condizionali e salto.

Prima però, [[Stampa|guarda come ho mentito sul modo in cui si vede il valore di qualcosa]].
## Condizionali

Se è vero X, allora fai A, altrimenti fai B. Molto semplice, traduci in inglese, "se" diventa `if` e "altrimenti" diventa `else`.

```JS
let x = 5
if(x % 2 == 0) {
	console.log("x è pari")
} else {
	console.log("x è dispari")
}
```

Vediamo che l'istruzione da eseguire condizionatamente è racchiusa tra parentesi graffe `{}`. Questo permette di metterci più istruzioni. Del codice tra parentesi graffe è detto *blocco di codice*. Quando il blocco contiene solo un'istruzione, non c'è bisogno delle parentesi graffe.

```JS
let x = 5
if(x % 2 == 0)
	console.log("x è pari")
else
	console.log("x è dispari")
```

Il problema di non metterle è che se ci sono tanti `if` ed `else` insieme, diventa difficile tenere traccia di quale `if` corrisponde a quale `else`.

Tra l'altro, l'`else` non è obbligatorio:

```JS
let x = 5
if(x % 2 == 0)
	console.log("x è pari")
```
## Cicli

### Semplice

### Iterazione