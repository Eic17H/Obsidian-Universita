---
cssclasses:
  - r54
---
Ho fatto controllare l'intera repo a Copilot e sembra che SolCMC ignori la differenza tra indirizzi qualunque e EOA, anche in Bank.

Imparo da Lottery come affrontare le proprietà che richiedono di rilevare le revert. Se io voglio che $b \to (f() \to rev)$, allora basta fare `preghost f: flag = !b` e `postghost f: assert(flag)`. Quindi se $b$ è vera, allora il test passa solo se la funzione reverta.

Idea. Idea derivata da quello. Che sicuramente non funzionerà perché non funziona così. No infatti non funziona ora che ci penso, ma idea. No ma in effetti il problema è che una revert è una revert. Metti che metto come ghost `executed=false;` come preghost `ok=false; executed=true;` e come postghost `ok=true;`. Non ha senso neanche in concetto. Ma immagina eh non ha senso. Però l'idea era mettere `assert(!executed || ok)` in un'invariante. Però ovviamente la revert funziona che questo non funziona.

Preghost e postghost si applicano al contratto in generale. Sembra una cosa stupida però metti che hai una funzione `attiva() {require(!attivo); attivo=true;}` e una `azione() {require(attivo);}`, se tu metti `require(attivo)` come preghost a tutte, allora `attiva()` non girerà mai, e quindi non girerà mai neanche `azione()`. Se vuoi controllare che un metodo si comporti in un certo modo in una certa situazione, anziché richiedere quella situazione, metti come preghost `bool flag = (condizione)` e nella postghost AHH ECCO PERCHÉ È PIENO DI QUESTE COSE DAPPERTUTTO NEI TEST, è esattamente quello che fanno loro, la chiamano `pre` e fanno `assert (!pre || quelloCheVoglioAsserire)`. L'ho riscoperto da 0 quando era lì pronto per me e dovevo solo accettarlo come corretto. Chissà quanti test devo rifare adesso.

La cosa a cui stare attenti è che se cambi il tipo di un attributo tra due versioni, non potrai usarlo nei test. Quello che puoi usare e l'overloading, quindi se hai una variabile `x` che è `uint` in v1 e `int` in v2, anziché fare per esempio `assert(x<N)` fai `assert(property(x))`, dove `property` è definita sia con un tipo che con l'altro.

Vedo se funziona una cosa interessante. Se una funzione ha un metodo in più, o lo stesso metodo con parametri diversi, devi girare il test, riscriverlo, e rigirarlo. DeepSeek consiglia di fare, per esempio per `clawback()`:
```Solidity
(bool ran,) = address(this).delegatecall(
	abi.encodeWithSignature("clawback()")
)
```

`ran` sarà vero se e solo se `clawback()` esiste e non ha revertito.