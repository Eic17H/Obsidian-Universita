I computer sono calcolatori. La cosa più semplice che puoi farci è fare calcoli. Apri la console (`Ctrl+Shift+J` su Chrome e `Ctrl+Shift+I` su Firefox) per cominciare ad usare JavaScript. Quando digiti un'espressione valida e premi invio, la console visualizzerà (*stamperà*) il risultato. [[Stampa|(Non è del tutto vero)]].

```log
>> 3+2;
 ← 5
```

È buona abitudine mettere il `;` alla fine di una riga per dire che il comando finisce lì, ma il bello di JavaScript è che non è obbligatorio:

```log
>> 3+2
 ← 5
```

Le operazioni di base sono:
- Addizione `+`
- Sottrazione `-`
- Moltiplicazione `*`
- Divisione `/`
- Resto della divisione (*modulo*) `%`
- Elevazione a potenza `**`

> **Termine**
> L'addizione, la sottrazione e la moltiplicazione sono dette *operazioni*. I simboli `+`, `-` e `*` sono detti *operatori*.
> In `3 + 2`, `3` e `2` sono detti *operandi*.

Anche `^` è un operatore in JavaScript, ma fa qualcosa di completamente diverso. Per capire come funziona, servono dei concetti più avanzati che vedremo più avanti.

```log
>> 3+2
 ← 5
>> 3-2
 ← 1
>> 3*2
 ← 6
>> 3/2
 ← 1.5
>> 3%2
 ← 1
>> 3**2
 ← 9
```

Notiamo che i numeri decimali si scrivono col punto.

Come si fa la radice quadrata? Non c'è un operatore apposito, ma matematicamente sappiamo che $\root y \of x = x^{\frac1y}$, quindi:

```log
>> 9**(1/2)
 ← 3
```

Questi sono solo numeri, ma ci sono anche altri tipi di valori.

**[[Comune/JS/Imparare/Valori|Prossimo capitolo]]**