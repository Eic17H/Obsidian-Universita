Alcuni valori sono detti *veridici* (*truthy*), altri sono detti *falsidici* (*falsy*). I primi sono quelli che, se trattati come booleani, vengono convertiti in `true`, i secondi in `false`.

I progettisti di JavaScript sono simpatici.

Questi sono tutti valori veridici:

```JS
if (true) "vero";
if ({}) "vero";
if ([]) "vero";
if (42) "vero";
if ("0") "vero";
if ("false") "vero";
if (new Date()) "vero";
if (-42) "vero";
if (12n) "vero";
if (3.14) "vero";
if (-3.14) "vero";
if (Infinity) "vero";
if (-Infinity) "vero";
```

Sì, anche `"false"`, perché nonostante il JavaScript si basi sull'inglese, non parla davvero una lingua umana, e quindi una stringa come `"false"` è semplicemente *qualcosa diverso dal niente*, e quindi è vero. Come fa `[]`, una lista vuota, ad essere *diverso dal niente*? Tecnicamente c'è un contenitore, anche se è vuoto.

Invece però `""`, la stringa vuota, è falsidica.

```JS
if (false) "bugia";
if (null) "bugia";
if (undefined) "bugia";
if (0) "bugia";
if (-0) "bugia";
if (0n) "bugia";
if (NaN) "bugia";
if ("") "bugia";
```

Vediamo infatti che questo codice non stampa niente.