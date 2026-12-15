---
cssclasses:
  - r54
---
Cambio documento per comodità.

## 13 novembre

Non ce la faccio più con Lottery. Non capisco niente. I test non hanno senso.

Consideriamo tutti i contratti:
* Call Wrapper è talmente semplice da diventare difficile.
* Deposit ETH: C'è quel problema coi quantificatori, e vari falsi strani.
* Deposit ERC: **wd-contract-bal** non va bene, non so perché e non credo sia per la rientranza.
* SRW: **recov-implies-guardian** era il grande problema, e ovviamente **recov-succeeds** su SolCMC.

Forse riesco a fare qualcosa per **wd-contract-bal**. Non sarà elegante, non sarà rigoroso, non rispetterà la lettera della proprietà, ma funzionerà decentemente. Praticamente assumerò che il metodo che permette di rispettare la proprietà sia sempre lo stesso.

## 16 novembre

Lottery è carina, continuerò con Lottery, altro che.

## 25 novembre

Ho finalmente parlato con Bartoletti. Le risposte:
* Posso mettere più `rule` in una `.spec`.
* `satisfy` non funziona benissimo.
* Il fatto che `assert` e `satisfy` non si possano mettere nello stesso file anche in regole diverse è un bug, posso aggiustare lo script di Python.
* Per **reveal-timeout-after-isCommitted** devo cambiare la ground truth.
* Per **rel-strict-incr** e **rel-grows-linear** in effetti non ho capito bene se va bene tenere i test così e cosa fare con la ground truth. Glielo chiederò di nuovo. Però mi ha detto di fare test Forge, che sono singoli controesempi per ciascuna versione.
* Per la tesi posso fare un nuovo use case (contratto) che dia insight. Oppure posso lavorare su Social Recovery Wallet, che lui voleva buttare perché pensava fosse completamente privo di valore ma io ne ho trovato.
* Praticamente i contratti su cui ho lavorato di più ha detto che voleva già considerarli completi e poi gli ho detto che avevo trovato altro da aggiungere.
* Ha detto che sto facendo un lavoro lodevole (let's fucking go).

Mi ha fatto piacere arrivare lì e vederlo avere difficoltà con git per una cosa semplicissima (non puoi fare pull perché hai cambiamenti, non puoi fare stash perché non hai cambiamenti, quindi direttamente elimina il file e fa pull). Mi sento meno scemo per aver fatto potenzialmente casino con una rebase.

Quindi adesso devo:
* Rifinire e fare PR per:
	* Escrow
	* Crowdfund
	* Bet
	* Vesting Wallet
	* HTLC
* Correggere lo script Python e includerlo nella PR.
* Fare controesempi in Forge per VW.
* Pensare a un altro use case nuovo per la tesi, se non voglio fare SRW, e mostrare anche quale insight si ottiene dalla mia ricerca su SRW.

E onestamente godo, perché mi ero inscimmiato su SRW per la cosa dell'hash con Certora. Altrimenti posso comunque prendere gli elementi che mi hanno dato difficoltà e combinarli in un contratto.

La prossima volta (tra due settimane):
* Discutere sulla tesi.
* Chiedere meglio cosa fare per VW perché in effetti ho capito che devo fare i controesempi con Forge ma non ho capito se correggere la ground truth (anche se a questo punto mi sembra di sì).

L'altra cosa importante è che posso aggiungere nuove proprietà ai contratti se mi serve. Quindi se vedo che posso fare una versione che non funziona ma verifica tutte le proprietà, posso aggiungere proprietà.

## 26 novembre

L'altra cosa che devo chiedere a Bartoletti è se posso usare `/// @custom:nondef`.

## 30 novembre

Vediamo vediamo vediamo.

Ho finito VW (tranne Foundry), ho finito Escrow, ho finito HTLC. Mancano Bet e Crowdfund.

Adesso farò Bet e Crowdfund, questi giorni faccio Forge. Così almeno la PR è fatta.

## 1 dicembre

Ho finito tutto. Tutte le cose normali.

Stasera aggiungo i commenti a Crowdfund. Poi ricontrollo le cartelle di tutti tranne Bet perché l'ho appena fatto. E poi faccio Forge.

Ho usato la cosa di assert+satisfy per Bet. Per Bet, che sembrava il più sempliciotto. Interessante.

La pull request dovrà avere un titolo. Vedo che gli standard sono bassi, quindi non mi impegno molto.

> Update five use cases (Bet, Crowdfund, Escrow, HTLC, Vesting Wallet) and fix handling of `satisfy` statements and specs with multiple rules for Certora.

Che poi ho lavorato anche a tutti quegli altri contratti:

- Bank
- Call Wrapper
- Lottery
- Deposit (ETH)
- Deposit (ERC20)

Direi che faccio una PR per ciascuno, non li porto a termine come gli altri cinque. Anche perché adesso devo fare la tesi. Domani controllo cosa c'è da fare e dire su quelli.

Altri test da eseguire perché cambia il tipo:
- Crowdfund: qualche proprietà per v6 con Certora, non so se si può fixare.

Sì ok dopo un'ora sprecata, no non posso fare una cosa che gira codice diverso a seconda della signature del metodo.

Adesso giro i test, se ho voglia domani giro quelli che richiedono di modificare il file. Poi domani faccio anche Forge. E poi PR.

Voglio fare un contratto che è letteralmente solo tris.
- Il proprietario costruisce il contratto con la possibilità di pagare.
- Un giocatore si unisce alla partita e decide se essere cerchio o croce e se mettere soldi.
- Un altro giocatore si unisce e prende quello che si prende, paga quanto vuole.
- Poi con una macchina di stati si fa a turno normale.
- In caso di pareggio, tutti i soldi vengono restituiti. Altrimenti vanno tutti al vincitore.

È una grande cazzata. Ma mi fa molto ridere. Ti prego. Che proprietà avrebbe?
- Can win
- Can lose
- Can tie
- Correct win
- Correct lose
- Correct tie
- Win pays
- Win pays winner
- Win pays winner fairly
- Win pays only winner
- Win empties balance
- Tie pays
- Tie pays winner
- Tie pays winner fairly
- Tie pays loser
- Tie pays loser fairly
- Tie pays owner
- Tie pays owner fairly
- Tie pays only participants
- Tie empties balance
- Bal not incr after join phase
- Bal not decr before end phase
- Respect turns
- Only players play
- Player circle can play
- Player cross can play

Sono davvero tante. E che versioni farei?

- Players don't have to take turns
- Anyone can play
- Funds sent to wrong address

Potrei fare una partita a poker con questa cosa? Ti direi anche di sì. Che figo. Forse Uno è più facile. No ma non ci penso neanche per sogno, non ho neanche modo di giocarci poi. Va bene tris.

---

A Bartoletti voglio anche chiedere se per fare ore posso mettere mano anche al codice Python perché sicuramente fa abbastanza schifo. Dopo la mia operazione farà ancora più schifo, ma almeno funzionerà leggermente meglio.

Devo chiedere se `/// @custom:nondef` è deprecato, perché lo script Python non lo gestisce bene: vede ND come output e lo tratta come un negativo, scrivendo FND e TND.

Non sarebbe male invece magari includere il valore della ground truth coi non definiti.

L'altra cosa che probabilmente non so fare è rimettere le footnote.

Prima di parlare di queste cose devo vedere bene cosa fa il mio `creaReadme` e tenerlo in considerazione. Magari propongo anche di rifare i Makefile.

## 8 Dicembre

* Escrow: finito tutto + forge
* Crowdfund: finito tutto + forge
* Bet: finito tutto, non ha falsi in v1
* Vesting Wallet: finito tutto? + forge
* HTLC: finito tutto?

HTLC mi sembra ok, c'è da vedere la ground truth ma in questo momento non posso.

Per completismo, se proprio voglio fare Forge per Bet, potrei vedere i falsi nelle altre versioni.

Poi ovviamente quando riavrò un computer dovrò girare questi test e vedere se sono giusti.

Mi rendo conto che probabilmente `vm.deal` non funziona se il contratto è un `NoReceive` o un `Redirector`. Probabilmente dovrei aggiungere un metodo pagabile.

Ora rimangono da fare i controesempi per tutte le versioni, non solo v1. E mi sa che li devo fare. Ma forse è meglio se li faccio dopo aver controllato che i miei girino, e correggerli con questa nuova classe:

```Solidity
contract Selfdestructor {
	constructor() payable {}
	function destroy(address payable target) public {
		selfdestruct(target);
	}
}
```

E poi ho anche fatto una cosa stupida, non c'è bisogno di usare `vm.deal` su quei contratti. Basta farlo su `this` e poi costruire i contratti pagando. Ovviamente rendendo i costruttori pagabili.

Vorrei vedere se posso ereditare inline da più contratti. Nel senso che se voglio fare un contratto che eredita da Redirector e da Selfdestructor, vorrei poter fare `(Contract is Redirector is Selfdestructor) a = new ...` new cosa? Non credo perché sarebbe esteticamente brutto, non avrebbe senso fare una cosa del genere senza che sia leggibile.

Vediamo quindi cosa devo fare con Forge.

Crowdfund:

(avevo incollato tutta la lista qui ma la tolgo)

Eh sono tanti. Forse troppi. Sono tipo 50. Ok che alcuni saranno già fatti, ma alcuni. Li raggruppo in categorie:

- Rientranza
- Chiamata esterna reverta
- Non ha neanche tutto questo granché di senso farlo

Il peggio è che non ho capito se ho capito. L'unica cosa che cambierebbe è che tutti i booleani nei miei assert andrebbero negati.

Sto anche notando adesso che VSCode nel browser ha un "terminale". Credo sia un computer da remoto. Hai due opzioni, immagino abbia un massimo mensile di utilizzo come Copilot. Il problema è che sono in mezzo al nulla e non prende.

## 14 dicembre

Ho finito tutto con Forge. Diciamo che non ho tanta voglia di ricontrollare la ground truth di HTLC, e non so se ha senso avere dubbi. Cedo e chiedo a Copilot. Ok c'era roba vacua, il solito.

Adesso posso davvero far girare tutti i test, e fare la PR.

Come siamo messi a `UNK`? Crowdfund ed Escrow stanno bene. HTLC pure. Bet pure. Vesting Wallet. Ok dai. Lo farei girare volentieri sul computer più potente su WSL ma non so se voglio sprecare tempo a compilare solc che poi tanto non funziona. Nel peggiore dei casi ci vogliono 6 ore. Spero di no.

Cosa scrivo nella PR?

> Update Bet (tokenless), Crowdfund, Escrow, HTLC, Vesting Wallet; fix Certora parser to support `satisfy` and multiple rules.

Se è troppo lungo:

> Update five use cases, fix Certora parser to support `satisfy` and multiple rules.

Se è troppo lungo:

> Update five use cases, fix Certora parser to support `satisfy`.

Nella descrizione, se il titolo va abbreviato:

> Update five use cases:
> - Bet (tokenless)
> - Crowdfund
> - Escrow
> - HTLC
> - Vesting Wallet
>
> Fix Certora parser to correctly parse results from files containing `satisfy` and from files containing multiple rules.

Ti dico che z3 è troppo lento, anche con 120 secondi dà tutto `UNK`, quindi faccio con eld e mi tengo gli unk su z3.

Nel mentre mi conviene pianificare cosa fare dopo. Essenzialmente vediamo le altre branch:
- Call Wrapper
- Deposit (ETH)
- Deposit (ERC20)
- Lottery
- Bank (tokenless)

Call Wrapper c'è poco e niente da fare. A Deposit mancano test SolCMC che vedo se fare. Chiederò a Bartoletti se ne vale la pena. Lottery ho finito, non è perfetto ma va benissimo. Bank fa quasi pena, a seconda di quello che dice Bartoletti vedo se aggiustarlo o tenerlo così.

Nel mentre, VW è tutto `UNK` anche con Eldarica a 120s. Non proprio tutto ma quasi. Magari anche questo può essere considerato un risultato interessante.

Le altre branch sono i miei contratti: Murra, Tris e SRW. A Murra mancano molte specifiche, anche a Tris. Quindi se voglio darmi da fare posso fare quello. Non in questo momento perché stanno girando quelli di VW.

SRW ovviamente ne parlo col professore e vediamo.

È il momento. Pull request.

![[Pasted image 20261214235418.png]]

Speriamo bene. Direi che è meglio il titolo corto.

![[Pasted image 20261214235757.png]]

E ora vediamo.

![[Pasted image 20261215000007.png]]

Questa è la mia attività prima, voglio vedere dopo.

## 15 dicembre

Ho trovato la schermata che volevo della pull request. Volevo vedere se c'erano modifiche fuori dalle cartelle dei contratti che mi interessavano. C'erano, ma erano correzioni di typo e creazioni dei readme, quindi va comunque bene.

Oggi farei il porting delle vecchie versioni di SRW sulla nuova implementazione, perché mancano ancora tutte quelle creative.