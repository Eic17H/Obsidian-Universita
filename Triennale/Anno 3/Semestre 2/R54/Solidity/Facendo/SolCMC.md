---
cssclasses:
  - r54
---
## SolCMC

SolCMC è un [[Checker simbolico|checker simbolico]] che modella un contratto come insieme di [[Clausole di Horn|clausole di Horn]]. È incluso con solc, il compilatore di Solidity. Fa uso di `assert`: se esiste un input che fallisce l'assert, il test fallisce.

Lo usiamo coi solver Z3 ed Eldarica.

Nel nostro caso, usiamo dei file separati dal contratto in cui scriviamo solo il codice relativo agli assert di una proprietà. Uno script python poi inietta il codice nel contratto e lo fa analizzare a SolCMC.

È possibile segnare una specifica con `/// @custom:negate` per invertirne il risultato. Questo inverte il risultato finale, quindi con la negate, otteniamo un positivo se esiste un input che fallisce l'assert.
### Iniezione

Ci sono due tipi principali di iniezioni: dentro un metodo e fuori dai metodi. A loro volta si dividono in due ciascuna: all'inizio o alla fine del corpo del metodo, e all'inizio o alla fine del corpo del contratto. Tutti e quattro i tipi di iniezione possono coesistere in un file.

Il primo tipo si fa con `/// @custom:preghost function METODO` e `/// @custom:postghost function METODO`, dove `METODO` è il nome del metodo. Il codice viene inserito dentro il corpo del metodo, da tenere a mente per lo scope. Per farlo al costruttore, puoi mettere `constructor` al posto di `function METODO`. A dire il vero funziona con qualunque stringa, se trova quella stringa nella riga allora inserisce il codice prima o dopo la riga.

Il secondo tipo si fa con `/// @custom:ghost` e `/// @custom:invariant`. Tendenzialmente nella prima sezione mettiamo variabili globali e funzioni utili, mentre nella seconda mettiamo il metodo invariante, che vedremo dopo.

Se non viene specificata una sezione, il default è l'invariante.

Forse. Forse. Al posto di `function METODO` puoi mettere `constructor` per 

### Strategie

Ci sono due strategie principali: aggiungere assert dentro i metodi, e creare un nuovo metodo che contiene un assert. Questo metodo si chiama invariante appunto, che semanticamente ci fa pensare a un'espressione logica che deve rimanere invariantemente vera sempre.

Al checker non piace che ci siano tanti assert sparsi in giro per il codice, preferisce un singolo assert, altrimenti diventa lento. Quindi se bisogna controllare sempre la stessa condizione alla fine di ogni metodo, anziché mettere un `assert(condizione)` alla fine del metodo è meglio mettere una variabile globale `ok`, mettere `ok = condizione` alla fine del metodo, e mettere `assert(ok)` nell'invariante.

### Revert

Se un input (modello) reverta, viene trattato come positivo. In negate ovviamente viene trattato come negativo (ma in negate basta un modello positivo per trattare la proprietà come positiva).

Questo rende molto difficile modellare proprietà del tipo "se faccio questo, il contratto **non** reverta". Con la negate basta un singolo controesempio per renderla positiva, quindi bisogna stare attenti con le require.

### Assert e require

In un certo senso intuitivo, le assert "tirano" la specifica verso la negatività, e le require la "tirano" verso la positività. Ovviamente questo è invertito nella negate.

Se una specifica dà risultati positivi a troppe versioni, può essere utile aggiungere assert. Se dà troppi negativi, può essere utile aggiungere require.
## Log

### EOA

Ho fatto controllare l'intera repo a Copilot e sembra che SolCMC ignori la differenza tra indirizzi qualunque e EOA, anche in Bank.

### Rilevazione delle revert

Imparo da Lottery come affrontare le proprietà che richiedono di rilevare le revert. Se io voglio che $b \to (f() \to rev)$, allora basta fare `preghost f: flag = !b` e `postghost f: assert(flag)`. Quindi se $b$ è vera, allora il test passa solo se la funzione reverta.

Idea. Idea derivata da quello. Che sicuramente non funzionerà perché non funziona così. No infatti non funziona ora che ci penso, ma idea. No ma in effetti il problema è che una revert è una revert. Metti che metto come ghost `executed=false;` come preghost `ok=false; executed=true;` e come postghost `ok=true;`. Non ha senso neanche in concetto. Ma immagina eh non ha senso. Però l'idea era mettere `assert(!executed || ok)` in un'invariante. Però ovviamente la revert funziona che questo non funziona.

Preghost e postghost si applicano al contratto in generale. Sembra una cosa stupida però metti che hai una funzione `attiva() {require(!attivo); attivo=true;}` e una `azione() {require(attivo);}`, se tu metti `require(attivo)` come preghost a tutte, allora `attiva()` non girerà mai, e quindi non girerà mai neanche `azione()`. Se vuoi controllare che un metodo si comporti in un certo modo in una certa situazione, anziché richiedere quella situazione, metti come preghost `bool flag = (condizione)` e nella postghost AHH ECCO PERCHÉ È PIENO DI QUESTE COSE DAPPERTUTTO NEI TEST, è esattamente quello che fanno loro, la chiamano `pre` e fanno `assert (!pre || quelloCheVoglioAsserire)`. L'ho riscoperto da 0 quando era lì pronto per me e dovevo solo accettarlo come corretto. Chissà quanti test devo rifare adesso.

### Overloading

La cosa a cui stare attenti è che se cambi il tipo di un attributo tra due versioni, non potrai usarlo nei test. Quello che puoi usare e l'overloading, quindi se hai una variabile `x` che è `uint` in v1 e `int` in v2, anziché fare per esempio `assert(x<N)` fai `assert(property(x))`, dove `property` è definita sia con un tipo che con l'altro.

### Rilevazione delle revert

Vedo se funziona una cosa interessante. Se una funzione ha un metodo in più, o lo stesso metodo con parametri diversi, devi girare il test, riscriverlo, e rigirarlo. DeepSeek consiglia di fare, per esempio per `clawback()`:
```Solidity
(bool ran,) = address(this).delegatecall(
	abi.encodeWithSignature("clawback()")
)
```

`ran` sarà vero se e solo se `clawback()` esiste e non ha revertito.

Il problema con questo approccio è che SolCMC non sa modellare queste chiamate, e le tratta come black box che potrebbero fare qualunque cosa, incluso qualcosa che non rispetta la proprietà.

### Errore di iniezione

Avevo scritto `/// @custom:postghost executeRecovery` anziché `/// @custom:postghost function executeRecovery` e ha messo il codice all'inizio del corpo del contratto. Però quando metto un metodo che non esiste, semplicemente si rifiuta di eseguire niente.