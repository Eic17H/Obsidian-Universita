Anche se i computer si basano sui numeri, i linguaggi di programmazione come JavaScript ci permettono di ignorare la verità fisica dei circuiti in favore di qualcosa di più familiare.

Si parla di *tipi* di valori. In certi linguaggi, valori di un tipo non possono interagire direttamente con valori di altri tipi. In JavaScript, la distinzione tra tipi è meno rigida, che può fare comodo perché permette di essere disordinati, ma è un problema perché permette di essere disordinati.

## Tipi semplici

### Numeri

Ci sono due tipi di numeri: interi e razionali.

I numeri interi possono essere positivi o negativi. Hanno un limite massimo e un limite minimo, perché siamo comunque limitati dalla memoria fisica del computer. A seconda di come usi i numeri, i limiti cambiano. Un limite che va bene per tutti gli utilizzi è $2^{53}-1$, sia in positivo che in negativo.

Non possiamo rappresentare tutti i numeri razionali. I numeri non interi vengono rappresentati fisicamente con un metodo detto *virgola mobile* (*floating point*). È simile alla notazione scientifica, che è più familiare. Per comprendere il concetto, questa è una spiegazione che unisce le due:

> **Virgola mobile** decimale
> I numeri si rappresentano nel formato $\pm a \times 10 ^ b$, assicurandosi che $0.1 \leq a \lt 10$. Per esempio, $53 = 5.3 \times 10^1$. C'è un numero fisso e limitato di cifre disponibili per $a$, e un altro numero fisso per $b$; in più, c'è spazio per memorizzare il segno. $a$ è detta *mantissa* e $b$ è detto *esponente*.

Visto che c'è un numero limitato di cifre, c'è una precisione limitata. La precisione è maggiore quando un numero è vicino allo $0$, e minore quando è lontano. Per esempio, se la precisione fosse di una cifra per la mantissa e una per l'esponente, allora potremmo rappresentare tutti i numeri tra $0$ e $9$, ma tra $10$ e $90$ dovremmo andare di dieci in dieci, perché possiamo memorizzare solo una cifra della mantissa, e tutte quelle dopo sono $0$ (ci sono infinite cifre dopo la virgola).

Per quello che vedremo in questa guida, la precisione della virgola mobile non è importante.

[[Aritmetica|Abbiamo già visto]] come si rappresentano e che operazioni ammettono. Esistono però tre numeri speciali:
- `Infinity`: qualunque numero più alto del numero più alto disponibile.
- `-Infinity`: qualunque numero più basso del numero più basso disponibile.
- `NaN`: il risultato delle operazioni invalide, come `0/0`.
### Booleani

Semplicemente qualcosa che può essere vero o falso. Prendono il nome da George Boole.

Vero si rappresenta con `true`, e falso con `false`. In realtà però, come menzionato le distinzioni tra tipi non sono molto rigide, e per questo `0` e `NaN` equivalgono a falso, e tutti gli altri numeri equivalgono a vero. [[Falsy|Le regole sono un po' più contorte di così]].

Gli operatori che si applicano a booleani e hanno booleani come risultati sono detti *porte logiche*:
- Congiunzione (*e*, *and*) `a&&b`: è vero se `a` e `b` sono entrambi veri.
- Disgiunzione (*o*, *or*) `a||b`: è vero se `a` o `b` (o entrambi) sono veri.
- Negazione (*non*, *not*) `!a`: è vero se `a` è falso.

*In realtà*, in realtà, è un po' più complicato di così. La differenza si nota solo se usi valori veridici o falsidici anziché booleani normali. I risultati delle operazioni che ha senso usare in contesti booleani sono booleani normali.

Ci sono anche operatori che si applicano ad altri tipi ma hanno risultati booleani:
- Uguaglianza `==`: doppio uguale, molto importante.
- Uguaglianza stretta `===`: triplo uguale, (l'uguaglianza normale fa certe conversioni in più).
- Disuguaglianza `>`, `<`, `>=`, `<=`, `!=`: sarebbero $>$, $<$, $\ge$, $\le$, $\not =$.

Per vedere un esempio di uguaglianza stretta:

```log
>> "4" == 4
 ← true
>> "4" === 4
 ← false
```

### Stringhe

Testo essenzialmente.

```log
>> "stringa"
 ← "stringa"
```

Si può fare l'addizione tra due stringhe per metterle una dopo l'altra. Le altre operazioni aritmetiche sono invalide:

```log
>> "stringa" + "stranga"
 ← "stringastranga"
>> "stringa" - "stranga"
 ← NaN
```

Si possono anche combinare coi numeri:

```log
>> "stringa" + 3
 ← "stringa3"
>> "4" + 3
 ← "43"
>> 3 + "4"
 ← "34"
>> "4" - 3
 ← 1
>> "4" + 3 - 3
 ← 40
```

Molte persone odiano JavaScript,

**[[Variabili|Prossima lezione]]**