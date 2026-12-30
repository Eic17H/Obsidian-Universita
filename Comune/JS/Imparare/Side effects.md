Perché il `++` e il `--` si possono mettere sia prima che dopo? Si comportano diversamente quando li usi in un certo modo in cui **non vanno mai usati**. È altamente consigliato **non usarli come segue**:

```log
>> let x = 1
>> x
 ← 1
>> let y = x++
>> x
 ← 2
>> y
 ← 1
>> let z = ++x
>> x
 ← 3
>> z
 ← 3
```

Sì, stiamo usando `x++` e `++x` sia per modificare il valore di `x`, **sia come espressione che ha un certo valore**. `x++` ha il valore che aveva `x` prima che venisse cambiato (*leggi `x` e poi aumentalo*), `++x` ha il valore che ha `x` dopo essere cambiato (*aumenta `x` e poi leggilo*).

Sembra una cosa stupida avere qualcosa che *cambia* il valore di una variabile, ma allo stesso tempo *ha* un valore. Questa cosa stupida è detta *side effect*, e compie questo peccato anche un operatore all'apparenza innocente:

```log
>> let x = 1
>> x
 ← 1
>> let y = (x = 5)
>> x
 ← 5
>> y
 ← 5
>> let z = (2*(y=3)+2)
>> y
 ← 3
>> z
 ← 8
```

Sì, quando scrivi `y=3`, questa dicitura dalla lunghezza di tre caratteri ha valore `3`. È brutto, ma è anche comodo per fare questa cosa:

```log
>> let x
>> let y
>> let z
>> let a
>> let b
>> let c
>> x = y = z = a = b = c = 5
```

Adesso valgono tutti `5`, senza bisogno di scriverlo in sei righe separate.

Tecnicamente, quando si parla di side effects, l'effetto principale è di *avere* un valore, e l'effetto collaterale è di *cambiare* un valore. Da questo punto di vista, `x=y` è qualcosa che ti dice il valore di `y`, e *per coincidenza* cambia anche il valore di `x`.

Ha più senso quando parliamo di funzioni.