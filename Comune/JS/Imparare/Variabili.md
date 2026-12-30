Abbiamo dei valori, ci facciamo dei calcoli, ma per ora è solo una calcolatrice. Il bello dei computer è che in confronto a un abaco sono programmabili: possiamo fare un calcolo e riutilizzarlo più volte. Per riutilizzare qualcosa, possiamo dargli un nome.

Un concetto generale nella programmazione sono le *variabili*. Semplificando, sono pezzi di RAM a cui diamo provvisoriamente un nome. Possiamo anche vederli come contenitori. Creare una variabile è detto *dichiarare* una variabile.

Per dichiarare una variabile scriviamo `let` e poi il nome che vogliamo darle. È anche possibile usare `var`, ma non va fatto (le variabili dichiarate con `var` funzionano in un modo che ti asseconda se scrivi codice disordinato, facciamo finta che non esista).

I nomi delle variabili hanno dei limiti. Senza entrare nei dettagli, possono contenere lettere, numeri e trattini bassi, e non possono iniziare con un numero.

```log
>> let x
>> x
 ← undefined
```

Ricordando dagli esempi con l'aritmetica, questo significa che il valore di `x` è `undefined`. Questo significa che non abbiamo definito quanto vale, ed è vero perché abbiamo solo detto che esiste. Significa essenzialmente che è un contenitore vuoto.

Per dare un valore a una variabile (mettere qualcosa dentro il contenitore), usiamo `=` (è per questo che l'operatore booleano è `==`).

```log
>> let x = 2
>> x
 ← 2
```

Possiamo anche cambiare il valore di una variabile dopo averla dichiarata.

```log
>> let x = 1
>> x
 ← 1
>> x = 3
>> x
 ← 3
```

In matematica, $x = x+1$ è semplicemente un'affermazione falsa. Qui invece è valido. Diciamo che all'inizio `x` vale 3, quindi `x+1` vale 4. Con quell'`=` cambiamo il valore di `x`, e ora `x` vale 4.

```log
>> let x = 1
>> x
 ← 1
>> x = x + 1
>> x
 ← 2
>> let y = 5
>> x = x + y - 3
>> x
 ← 4
```

Ci sono delle abbreviazioni per assegnamenti comuni come `x=x+1`:
- `x += y` equivale a `x = x + y`
	- Lo stesso si applica agli altri operatori aritmetici
- `x++` e `++x` equivalgono a `x = x + 1`
- `x--` e `--x` equivalgono a `x = x - 1`

Perché il `++` e il `--` si possono mettere sia prima che dopo? Se scrivi codice con la coscienza pulita, non c'è differenza, ma se proprio ti interessa, ha a che fare coi [[Side effects|side effect]].