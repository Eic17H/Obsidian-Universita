---
cssclasses:
  - r54
---
## L'inizio della fine

È il momento di pensare alla tesi. Parte del lavoro è già fatta, è in questi appunti. Tra l'altro, li ho aperti davanti a Bartoletti e mi sono fermato per coincidenza su [[Triennale/Anno 3/Semestre 2/R54/Contratti/Social Recovery Wallet#Le cose interessanti|questa parte]] e, benché avessi detto che è solo la prima bozza di quello che gli ho detto, mi è sembrato che stesse trattenendo un sorriso e l'ha voluta leggere. Va be', questi appunti sono fatti anche per essere simpatici.

Ecco cosa devo mettere nella tesi:
- Spiegazione di Solidity, EVM e blockchain.
- Parte già fatta (circa):
	- Spiegazione del contratto (`spec.md`).
	- Spiegazione delle proprietà (`skeleton.json`).
	- Semplice tabella di versioni e risultati dei tool.
- Analisi ed interpretazione~ dei risultati (actual insight).
- Regression test.

Il regression test è una versione estremamente semplificata del contratto. Prendo "la parte interessante", tolgo tutto il resto, e tengo solo il singolo fenomeno di cui parlo. Il regression test è come un caso d'uso che non è un contratto con un'utilità pratica, non è collegato ad un utilizzo concreto, ma mostra un singolo comportamento.

Nel mio caso, sarebbe un semplice showcase della differenza tra "indirizzo ruolo" e "indirizzo che si comporta come ruolo".

Le correzioni che ha dato all'approccio sono principalmente tre:
- Se la definizione in prosa della proprietà non è definibile in Certora o in SolCMC, non bisogna considerarla come non definibile, bisogna ritrattare la definizione in prosa perché sia compatibile con una formalizzazione. È quello che stavo facendo con SRW.
- Finora per capire come fare la ground truth sono andato ad occhio, ragionandoci, coi miei schemi brutti in linguaggio pseudoformale. Il metodo corretto è fare PoC in Forge, così siamo sicuri che il falso sia falso.
- Il readme non va fatto come lo sto facendo io. Bisogna mettere i link a i CSV, perché, come ho notato, le tabelle enormi sono scomodissime.

E quindi ci siamo, la tesi.

Quello che devo fare ora è continuare a fare quello che stavo facendo, cioè scrivere specifiche quanto riesco, sperando che le mie previsioni per quali si possono fare e quali no siano corrette.

Devo anche provare a far funzionare queste cose nella WSL. Credo a questo punto semplicemente di fare un'immagine del disco del portatile e usarla come base per la WSL sull'altro portatile.

Non ho chiesto quanto deve essere lunga la tesi ma credo venga da sé.

Quindi cose da fare nell'immediato:
- Certora e SolCMC
- Vedere cosa sono i regression test e come funzionano
- Farmi una spiegazione di EVM

Terrò tutte e tre in parallelo per avere varietà. Gli appunti credo di metterli nella cartella della tesi e non in quella del tirocinio.

## 19 dicembre

Vediamo questi regression test. In poche parole sono dei contratti molto semplice, come aveva detto Bartoletti. Per esempio, ce n'è uno che controlla che, date due variabili $a$ e $b$, e una costate $c=3$, se $b=c$, allora $ab=ac$.

Alcuni hanno la v1 nella root del test, altri in `/versions`. Mi pare che il primo caso sia quello più recente.

Come i contratti, i regression test hanno proprietà e specifiche in SolCMC e Certora (e Hardhat e Halmos).