---
cssclasses:
  - r54
---
Il mio primo obiettivo è di rendere Escrow, un contratto vecchio, agli standard di Bank.

Abbiamo il `v1` con `/// @custom:version conformant to specification.` e il `v2` con `/// @custom:version allow arbitrate in any state.` riferito alla proprietà:

> **auth-in-agree**: in the Agree state, only the buyer and the seller can perform actions.

Appunto quello che cambia è che nel `v2` è stato rimosso un modificatore a una funzione:

```Solidity
function arbitrate(address dst) instate(State.DISPUTE) public {...}
```

Se vediamo cos'è quel modificatore:

```Solidity
modifier instate(State expected_state){         
	require(state == expected_state);
	_;
}
```

Quindi appunto, l'arbitro non richiede più lo stato di disputa, cioè è permesso negli altri stati, cioè l'opposto di quello che dice la proprietà.

Appunto noi in `ground-truth.csv`, che è uno spreadsheet che ci dice le cose vere sul contratto, vediamo:

| Property      | Version | Truth |
| ------------- | ------- | ----- |
| auth-in-agree | v1      | 1     |
| auth-in-agree | v2      | 0     |
Cioè, `auth-in-agree` *non vale* nella versione v2.

---

Per Escrow v8, devo ricordarmi che `///@custom:negate` esiste.

---

Poi carino per Escrow, mettere che `instate` ha `!=` anziché `==`.

---

Ritorno con molta più saggezza.

Prepariamoci alla PR.

Quali sono i falsi?

* **arbitrate-send** e **redeem-send** FN con SolCMC: Il recipiente della chiamata può rifiutare il pagamento, errore nella ground truth.
* **auth-in-agree** FN con SolCMC: Il test è sbagliato, non richiede lo stato.
* **dispute-if-agree** FPv8v15 con SolCMC: Tutto positivo, credo di dover usare `negate`.
* **recipient-buyer-or-seller** FPv12v14: Stranissimo, provo a usare una ghost.

C'è sicuramente da fare. Non sapevo usare Certora molto bene quando ho fatto queste regole.

SolCMC era abbastanza semplice, ora è tutto vero. Però **no-send-in-agree** ha ERRv11. Ok è perché manca la variabile `deposit`, visto che non è inclusa nella specifica.

Quello che devo fare è sicuramente provare a usare ghost persistenti. Almeno per **recipient-buyer-or-seller** di sicuro visto che ha due FP.

Ho provato così:

```CVL
persistent ghost bool correctRecipient { init_state axiom correctRecipient == false; }
hook CALL(uint g, address addr, uint value, uint argsOffset, uint argsLength, uint retOffset, uint retLength) uint rc {
    correctRecipient = (addr == currentContract.buyer || addr == currentContract.seller);
}

rule recipient_buyer_or_seller {
    env e;
    method f;
    calldataarg args;

    // Calling a different method first, to ensure that redeem() is called in a state where it can be called
    require f.selector != sig:redeem().selector;
    f(e,args);

    redeem(e);
    assert correctRecipient;
}
```

Potrebbe essere che le chiamate ad `address(0)` falliscono sempre secondo Certora. Controllo:

```Solidity
function redeem() instate(State.AGREE) public {
	address(0).call{value: 1}("");
}
```

```CVL
rule test {
    env e;
    redeem@withrevert(e);
    satisfy !lastReverted;
}
```

E Certora dà errore. Questa cosa è molto interessante. A Certora non piace che la chiamata sia esplicitamente a `0x00`. Dopo vari tentativi, ho trovato quest'altra soluzione:

```Solidity
address zero = address(0);
function redeem(address dst) instate(State.AGREE) public {
	(bool success,) = dst.call{value: 1}("");
	require(success);
}
```

```CVL
rule test {
    env e;
    address dst;
    require(dst == currentContract.zero);
    redeem@withrevert(e, dst);
    satisfy !lastReverted;
}
```

Solo in questo caso Certora non dà errore. `satisfy !lastReverted` e `satisfy lastReverted` danno entrambe positivo, ovviamente `assert !lastReverted` dà negativo.

L'altra cosa che posso provare è non assegnare `zero` nel contratto. In quel caso dà errore. Sembra che dia errore solo perché sto provando ad accedere a `zero` da dentro Certora,  perché se rimuovo quello e metto `zero.call` nel contratto invece è sia soffisfacibile che contraddicibile.

Ma quindi.

No no. No no no no no. Come fai a dirmi. È tonto. Vediamo che mi dice se non assegno `recipient` da nessuna parte dai vediamo. No testa di cazzo. Prima mi dici che puoi non revertare se il destinatario è vuoto, e poi passi. Ma che testa di cazzo dai basta.

Cosa.

```CVL
assert lastReverted;
assert correctRecipient;
assert recipient == currentContract.buyer || recipient == currentContract.seller;
```
Questo, senza assegnare il recipiente, non passa. Capito. Però la prima da sola passa. Questo significa che se provo a metterlo nel test intero, un recipiente non assegnato non reverta. Ma se controllo effettivamente il comportamento di questo test, reverta.

Mi arrendo.

E non ci posso fare assolutamente niente. Vaffancvulo.

E non c'è altro da fare con Escrow.

Ok però questa proprietà è interpretabile. "The recipient of the redeem call" significa la variabile `recipient` o chi effettivamente riceve i soldi? Io direi la seconda, e la spec Certora controlla quello. Prima controllavo la variabile, e avevo interpretato così la proprietà. Direi che cambio la ground truth, mi sembra più giusto così.

Se avrò voglia farò la versione che non ha codice, la versione che reverta sempre e non ha codice, la versione che non ha codice e reverta quando deve insomma le solite. Ma non mi sembra necessario.

---

Vediamo Forge. Devo fare **arbitrate-send** e **redeem-send**. Sono entrambe di tipo redirect, la prima per l'arbitro e la seconda per il compratore e il venditore.

In entrambi i casi dovrò usare questi contratti:

```Solidity
contract Receiver {
	constructor() external {}
	receive() external payable {}
}

contract Redirector {
	address receiver;
	constructor() external {
		Receiver r = new Receiver();
		receiver = address(r);
	}
	receive() external payable {
		receiver.call{value: msg.value}("");
	}
}
```

Il costruttore di Escrow ha come compratore il mittente, e prende in input il venditore, l'arbitro, e la fee. Viene pagata e il valore è il deposito. Molto semplicemente, metterei la fee a $1$ e come deposito $2$.

L'ordine degli stati è agree, (dispute), redeem, end.

Per la prima, devo fare `constructor`, `open_dispute` e `arbitrate`. Per la seconda, `constructor`, `approve_payment` o `refund`, e poi `redeem`.

Proviamola.

```Solidity
contract EscrowTest is Test {
	function setUp() public {}
	
	function test_arbitrate_send() {
		address buyer = address(new Redirector());
		address seller = address(new Redirector());
		address arbiter = address(new Redirector());
		
		// Opening the dispute as the buyer
		vm.prank(buyer);
		vm.deal(buyer, 2);
		Escrow escrow = new Escrow{value: 2}(seller, arbiter, 1);
		escrow.open_dispute();
		
		// Arbitrating as the arbiter
		uint oldbal = arbiter.balance;
		vm.prank(arbiter);
		escrow.arbitrate(buyer);
		uint newbal = arbiter.balance;
		
		assertEq(1, newbal-oldbal);
	}
}
```

```Solidity
contract EscrowTest is Test {
	function setUp() public {}
	
	function test_redeem_send(bool isSeller) {
		address buyer = address(new Redirector());
		address seller = address(new Redirector());
		address arbiter = address(new Redirector());
		
		// Opening the dispute as the buyer
		vm.prank(buyer);
		vm.deal(buyer, 2);
		Escrow escrow = new Escrow{value: 2}(seller, arbiter, 1);
		escrow.open_dispute();
		
		if(isSeller) {
			// Refunding as the seller
			vm.prank(seller);
			escrow.refund();
		} else {
			// Approving as the buyer
			vm.prank(buyer);
			escrow.approve_payment();
		}
		
		uint oldbal = isSeller ? buyer.balance : seller.balance;
		escrow.redeem();
		uint newbal = isSeller ? buyer.balance : seller.balance;
		
		assertEq(2, newbal-oldbal);
	}
}
```

---

Vediamo i falsi da fare con Forge:

  

- v2 **auth-in-agree**: An arbitrate, where the arbiter can perform actions, can happen in any state.
- v2 **no-send-in-agree**: An arbitrate, where the arbiter redeems ETH, can happen in any state.
- v3 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v4 **recipient-buyer-or-seller**: Anyone can be the recipient of the Redeem call.
- v4 **redeem-send**: Anyone can redeem the ETH.
- v5 **arbitrate-send**: The arbitrate sends ETH to the seller rather than the to arbiter.
- v6 **auth-in-dispute**: Anyone can perform actions in the Dispute state.
- v7 **dispute-onlyif-agree**: A dispute can be opened in any state other than Dispute.
- v8 **auth-in-agree**: Only the arbiter can open disputes in the Agree state.
- v8 **dispute-if-agree**: Only the arbiter can open disputes.
- v9 **recipient-buyer-or-seller**: `redeem` sends the balance to the arbiter, disregarding the `recipient` variable.
- v9 **redeem-send**: The arbiter redeems the ETH instead of the buyer or the seller.
- v12 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v12 **recipient-buyer-or-seller**: `redeem` requires the `AGREE` state, where the recipient may not have been set.
- v13 **auth-in-agree**: `redeem` requires `AGREE` state but does not require a specific sender.
- v13 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v14 **auth-in-agree**: `redeem` requires `AGREE` state but does not require a specific sender.
- v14 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v14 **recipient-buyer-or-seller**: `redeem` requires the `AGREE` state, where the recipient may not have been set.
- v15 **dispute-if-agree**: Disputes cannot be opened.

Sono 20. Diciamo che la maggior parte sono abbastanza semplici.

---

Per **no-send-in-agree** v3, non so. Mi sembra in realtà irraggiungibile come stato. Lo stato è la coppia $(state, recipient)$, vediamo le transizioni di stato.$$\begin{matrix*}[l]
&\xrightarrow{constructor}& (AGREE, 0) \\
(AGREE, \_) &\xrightarrow{approve}& (REDEEM,seller) \\
(AGREE, \_) &\xrightarrow{refund}& (REDEEM, buyer) \\
(AGREE, \_) &\xrightarrow{dispute}& (DISPUTE, \_) \\
(DISPUTE, \_) &\xrightarrow{arbitrate_s}& (REDEEM, seller) \\
(DISPUTE, \_) &\xrightarrow{arbitrate_b}& (REDEEM, buyer) \\
(AGREE, buyer) &\xrightarrow{redeem}& (END, buyer) \\
(AGREE, seller) &\xrightarrow{redeem}& (END, seller)
\end{matrix*}$$
Notiamo che non esiste nessuna transizione di stato che ci porta ad $AGREE$ permettendo che il recipiente sia diverso da $0$. Però io non voglio cambiare la ground truth. C'è un modo?

Posso aggiungere una transizione di stato che fa sì che. Ok faccio sì che `arbitrate` porti ad `AGREE`. E non vïola nessuna proprietà.$$\begin{matrix*}[l]
&\xrightarrow{constructor}& (AGREE, 0) \\
(AGREE, \_) &\xrightarrow{approve}& (REDEEM,seller) \\
(AGREE, \_) &\xrightarrow{refund}& (REDEEM, buyer) \\
(AGREE, \_) &\xrightarrow{dispute}& (DISPUTE, \_) \\
(DISPUTE, \_) &\xrightarrow{arbitrate_s}& (AGREE, seller) \\
(DISPUTE, \_) &\xrightarrow{arbitrate_b}& (AGREE, buyer) \\
(AGREE, buyer) &\xrightarrow{redeem}& (END, buyer) \\
(AGREE, seller) &\xrightarrow{redeem}& (END, seller)
\end{matrix*}$$
Quindi faccio $\xrightarrow{constructor} (AGREE, 0) \xrightarrow{dispute} (DISPUTE, 0) \xrightarrow{arbitrate_s} (AGREE, seller) \xrightarrow{redeem} (END, seller)$.

Sono arrivato a v6 **auth-in-dispute** e non ne posso più. Incollo la lista di quelli che rimangono per comodità.

- v7 **dispute-onlyif-agree**: A dispute can be opened in any state other than Dispute.
- v8 **auth-in-agree**: Only the arbiter can open disputes in the Agree state.
- v8 **dispute-if-agree**: Only the arbiter can open disputes.
- v9 **recipient-buyer-or-seller**: `redeem` sends the balance to the arbiter, disregarding the `recipient` variable.
- v9 **redeem-send**: The arbiter redeems the ETH instead of the buyer or the seller.
- v12 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v12 **recipient-buyer-or-seller**: `redeem` requires the `AGREE` state, where the recipient may not have been set.
- v13 **auth-in-agree**: `redeem` requires `AGREE` state but does not require a specific sender.
- v13 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v14 **auth-in-agree**: `redeem` requires `AGREE` state but does not require a specific sender.
- v14 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v14 **recipient-buyer-or-seller**: `redeem` requires the `AGREE` state, where the recipient may not have been set.
- v15 **dispute-if-agree**: Disputes cannot be opened.

E quelli più facili.

- v15 **dispute-if-agree**: assume revert
- v8 **dispute-if-agree**: assume revert
- v14 **auth-in-agree**: uguale agli altri
- v13 **no-send-in-agree**: simile a un altro forse
- v9 **recipient-buyer-or-seller**: simile a un altro
- v12 **recipient-buyer-or-seller**: simile a quello ma vediamo come funziona

Sono 6 dai, per cominciare bastano

Ok in realtà la v13 è da correggere come la v3.

- v7 **dispute-onlyif-agree**: A dispute can be opened in any state other than Dispute.
- v8 **auth-in-agree**: Only the arbiter can open disputes in the Agree state.
- v9 **redeem-send**: The arbiter redeems the ETH instead of the buyer or the seller.
- v12 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v13 **auth-in-agree**: `redeem` requires `AGREE` state but does not require a specific sender.
- v14 **no-send-in-agree**: A redeem, where either the buyer or the seller redeems ETH, can only happen in the Agree state.
- v14 **recipient-buyer-or-seller**: `redeem` requires the `AGREE` state, where the recipient may not have been set.

Ne mancano davvero poche.

Ho finito tutto lo stesso giorno.