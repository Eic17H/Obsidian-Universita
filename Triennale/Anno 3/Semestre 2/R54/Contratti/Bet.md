---
cssclasses:
  - r54
---
Vedo molti molti molti molti molti molti molti falsi. Capiamoci

|        | ab-gte0 | ab-lte2 | bb-gte0 | bb-lte2 | candep | cannotdep | cb-gte0 | cb-lte2 |
| ------ | ------- | ------- | ------- | ------- | ------ | --------- | ------- | ------- |
| **v1** | TP!     | **FN**  | TP!     | **FN**  | TP!    | **FN**    | TP!     | **FN**  |
| **v2** | TP!     | TN      | TN      | **FN**  | TP!    | TN        | TP!     | TN      |
| **v3** | TN      | **FN**  | TP!     | TN      | TN     | **FN**    | TP!     | **FN**  |
| **v4** | TP!     | **FN**  | TP!     | **FN**  | TN     | **FN**    | TP!     | TP!     |
| **v5** | TP!     | **FN**  | TP!     | **FN**  | TP!    | **FN**    | TN      | **FN**  |

Vediamo. Le regole **lte2** sono sbagliatissime, e anche **cannotdep**. Ci sono anche un paio di falsi negativi condivisi con SolCMC, namely **cannotdep**-v3 e **cb-lte2**-v3. v3 è quella in cui il giocatore A può depositare e avere un bilancio negativo. La seconda è un errore mio, la prima è il test che non controlla il sender.

Il problema è che le regole **lte2** sono implementate nel modo più semplice possibile:

```CVL
invariant ab_lte2()
	currentContract.balance_a<=2;
```

Io non capisco come risolvere. Forse con qualcosa che non è un'invariant ma un test più normale con require eccetera.

Ho introdotto un falso positivo creando v6 che reverta con tutto.

Quindi, concettualmente: mettere più require, controllare il sender, non usare invariant.

Vorrei fare una versione che soddisfa le proprietà, ma in modo stupido. In realtà fa tutt'altro, ma per coincidenza soddisfa anche le proprietà. E ora ci penso. Ho tre variabili con tre valori possibili, cioè ho tre trit, cioè ho 9 stati possibili lavorando solo con queste variabili, 18 stati se considero anche lo scorrere del tempo. Se e solo se `b != 0`, allora è possibile usare `deposit` che fa `b--, c++`. Non ho altre restrizioni. Non so non mi viene in mente niente. Potrei fare una cosa che calcola le cifre di $\pi$, semplicemente andando avanti di un passo ogni volta che si chiama un metodo, ho anche trovato un bell'algoritmo che lo fa usando solo gli interi oggi. Potrei far sì che oooooooooooooooooooooooooooh... Potrei far sì che con ogni metodo che chiami, vai avanti di un passo, calcolando le cifre di pi greco in base 9 e codificandole in base 3. Per le restrizioni su `deposit` posso semplicemente continuare ad andare avanti con le cifre finché non trovo una cifra che rispetta quella proprietà. Dai ci sta. Uso le tre variabili solo come display delle cifre, i calcoli li faccio su altre variabili.

---

La cosa del pi greco sarebbe molto più difficile da implementare quindi direi di no.

Ho invece aggiustato commenti e simili.

Sì rimangono da correggere quei test di Certora di Bet che non so come correggere e così forse posso fare la PR. Ah no devo chiedere a Bartoletti. C'è anche quella cosa di rel-grows-linear e rel-strictly-incr.

No basta sono qui da un'ora e non so come aggiustare quegli lte2.

---

Ultimi fix.

Errore di tipo in v13. Credo di aver imparato a risolvere il problema.

Perfetto ora fa schifo. Ok ricordiamoci che nel mio trick, devo fare cose della forma `(!signed || signedCheckOk) && (signed || unsignedCheckOk)`. 

Risolte due.

Allora allora. Certora è messo malissimo. Le proprietà del tipo **\*b-lte2** sono false. E il problema è che Certora parte da stati non validi. Non so come risolvere, addio.

**candep** FPv6 dappertutto. Perché reverta. SolCMC niente da fare. Certora il mio nuovo amico assert+satisfy.

Ok sta ignorando la satisfy.

Ahh è sbagliato il parser. Perché io ho una `rule` col nome della proprietà, e una ovviamente col nome modificato. Tocca cambiare il [[Parser|parser]].

Fatto quello, giro tutti i test Certora e ho finito con Bet.

Ho davvero finito. Magari farò cose con Forge.

---

Cose da fare con Forge:

- v10 **ab-gte0**: `timeout` sets A's balance to -1.
- v10 **ab-lte2**: `win` sets A's balance to 3.
- v10 **bb-gte0**: `timeout` sets B's balance to -1.
- v10 **bb-lte2**: `win` sets B's balance to 3.
- v10 **candep**: B's balance and the contract's balance change incorrectly when `deposit` is called.
- v10 **cannotdep**: `deposit` can be called multiple times without reverting.
- v10 **cb-gte0**: `timeout` sets the contract's balance to -1.
- v10 **cb-lte2**: `win` sets the contract's balance to 3.
- v2 **ab-lte2**: B can deposit more than once, so A can win more than two tokens.
- v2 **bb-gte0**: B can deposit more than once, but only starts with one token.
- v2 **cannotdep**: B can deposit regardless of the amount of owned tokens.
- v2 **cb-lte2**: B can deposit more than once.
- v3 **ab-gte0**: A can deposit.
- v3 **bb-lte2**: A can deposit, so B can win more than two tokens.
- v3 **candep**: B can't deposit if A has deposited.
- v4 **candep**: B cannot deposit.
- v5 **cb-gte0**: The contract sends the whole balance to A and then sends the same amount to B.
- v6 **candep**: All methods always revert.
- v8 **candep**: All methods do nothing.

Magari raggruppo per versione e poi cambio solo l'assert:

- v2: B deposita un paio di volte e poi A vince.
- v3: A deposita, poi B prova a depositare.
- v3: A deposita, poi B vince.
- v4: B prova a depositare.
- v5: si gioca normalmente e vince chiunque.
- v6, v8: B prova a depositare.
- v10:
	- timeout per A
	- timeout per B
	- vince A
	- vince B
	- B deposita più volte
	- boh qualcosa con deposit

Prima o poi li farò.

---

Facciamo questo Forge.

È stato facile, ma credo di aver confuso qualche versione e qualche test. Ho messo un test nel file di un'altra proprietà, ho corretto quello ma potrei aver sbagliato da altre parti.