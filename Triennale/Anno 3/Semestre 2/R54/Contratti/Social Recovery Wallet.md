---
cssclasses:
  - r54
---
## Versione vecchia

### Comprensione del contratto

Concettualmente, è un salvadanaio. Ci sono due tipi di utente: proprietario e guardiani. Il proprietario ha una password, se la perde i guardiani possono eleggere unanimamente un nuovo utente. Questo salvadanaio non è un salvadanaio, avevo capito male. Anziché usare il proprio conto per fare affari con altri, il proprietario può usare il salvadanaio come tramite, cioè invia comandi al salvadanaio e quello li esegue come se fosse l'utente stesso. Il proprietario può rimuovere guardiani: richiede la rimozione, aspetta tre giorni, dopo tre giorni la può annullare oppure può nominare un sostituto, solo se nomina un sostituto il `guardiano` viene rimosso e sostituito.

Le proprietà sono:
* **no-recov**: Il recupero è impossibile (falso).
* **owner-cannot-change**: Il proprietario non può essere cambiato (falso).
* **recov-fails**: Il recupero fallisce se non partecipano abbastanza guardiani.
* **recov-implies-guardian**: Se qualcuno ha partecipato a un recupero, è un guardiano (falso, perché può aver partecipato e poi essere stato rimosso).
* **recov-succeeds**: Se hanno partecipato abbastanza guardiani, il recupero ha funzionato e il nuovo proprietario è quello scelto.

Per ora le versioni sono:
* **v1**: Normale.
* **v2**: Non si possono togliere guardiani.

Farei:
* **v3**: Non si può cambiare proprietario.
* **v4**: Quando si prova a cambiare proprietario, il nuovo proprietario è il guardiano che ha proposto il voto.
* **v5**: Quando si prova a cambiare proprietario, se il proprietario corrente non è l'originale, il nuovo proprietario è l'originale.
* **v6**: Qualunque indirizzo è considerato guardiano.
* **v7**: Qualunque indirizzo è considerato proprietario.
* **v8**: Il proprietario è sempre un guardiano.
* **v9**: Quando si cambia proprietario, il vecchio proprietario sostituisce il guardiano che ha proposto il voto.
* **v10**: Quando si propone di cambiare proprietario, il guardiano che ha proposto il voto diventa il proprietario, e l'indirizzo scelto come nuovo proprietario prende il suo posto.
* **v11**: Il recupero non richiede un numero minimo di guardiani.
* **v12**: Il recupero ha un numero massimo di guardiani.
* **v13**: Il recupero fallisce sempre.

I test SolCMC sono tremendi, usano la vecchia nomenclatura per le proprietà che le numera e basta, e sono presenti tante versioni per ogni test (a che ci serve Git, no?). Non ci sono test Certora. Ah no ok i test SolCMC sono di Franco Sainas, che è il primo dev di questo progetto, quindi va bene dai, è roba vecchia. I test sono lunghissimi, cos'è. Ah mi sa che contengono il contratto in sé, perché risalgono a prima dello script Python.

Ti dirò, **v9** è più difficile di quanto sembrasse. Nel senso che per tutte le altre ci ho messo due minuti e per questa cinque.

Fare la ground truth per tutti è stato molto noioso, alla fine sono arrivato a **v19** e ci ho messo 45 minuti.

Sarà più difficile fare i test, perché la struttura del contratto mi sembra un po' contorta, ma sono solo 5 proprietà, quindi 10 test. Dopo mi scrivo le proprietà in linguaggio semi-formale.

* **no-recov**: $\vdash recovery \to revert$
* **owner-cannot-change**: $\vdash owner = firstOwner$
* **recov-fails**: $|\{x\ |\ x \in Guardians \land x.recovery()\}|<threshold \vdash recovery \to revert$
* **recov-implies-guardian**: $x.recovery() \vdash x \in Guardians$
* **recov-succeeds**: $|\{x\ |\ x \in Guardians \land x.recovery(newOwner)\}| \geq threshold \vdash (recovery \to \lnot revert) \land owner_{after}=newOwner$

$x \to revert$ si fa come `x(); assert(false);`.

Non so bene perché questa non funzioni:
```CVL
invariant owner_cannot_change()
    currentContract.owner == currentContract._first_owner;
```

### Certora e hashing

Ok piccolo problema.

```CVL
invariant recov_implies_guardian(address a)
    currentContract.guardianToRecovery[a].usedInExecuteRecovery
    => currentContract.isGuardian[keccak256(
		currentContract.abi.encodePacked(a)
	)];
```

Questa cosa non funziona. Perché? Perché non esiste `abi` in Certora. `abi.encodePacket()` è una cosa per mettere un indirizzo in 20 byte perché sia possibile passarlo a `keccak256()`. E non si può fare in Certora.

E anche **recov-succeeds** non va bene, perché a Certora non piacciono gli array... È ciò che direi se fosse vero. Invece esistono `forall` e `exists`. Per esempio:

```CVL
require forall uint256 i . i < currentContract.esempio.length =>
	(currentContract.esempio[i] / 2) * 2 = currentContract.esempio[i];
```

Significa $\forall i,\ i<|esempio| \to esempio_i /2\times 2 = esempio_i \vdash$.

Comunque non riesco a fare neanche questa perché serve l'hash.

### Resoconto

Ok quelli di SolCMC sono già fatti da Franco Sainas.

Piccolo problema, il test SolCMC vuole eseguire `executeRecovery` che però è esterna e quindi non può.

Ci ha messo quasi un'ora e mezza a far girare tutti i test.

Cosa vediamo di brutto? Oltre ai miei errori della ground truth.

SolCMC
* **recov-implies-guardian** FNv2v14: non so, i guardiani non possono cambiare quindi non capisco perché negativa.
* **recov-fails** ERR: `external` non gli piace. e se usassi il contratto stesso per chiamarla esternamente? non ha senso.
* **recov-succeeds** ERR: `external` non gli piace.

Certora:
* **no-recov** FNv16v17: potrei provare con `assert !currentContract._recovered;`
* **owner-cannot-change**: dà negativo a tutto
* **recov-succeeds**: dà negativo a tutto ma so che non funziona

Onestamente se funziona questo non so quanto altro vada fatto a questo contratto.

---

### SolCMC e i metodi esterni

**recov-succeeds** fallisce perché la funzione è esterna. Mi sembra il momento giusto per usare preghost e postghost. No non funziona ok. Questa era la mia idea:

```Solidity
/// @custom:ghost
address newOwner;
address[] guardianList;

/// @custom:preghost function executeRecovery
require(guardianList.length >= threshold);
require(inRecovery == true);
for (uint i = 0; i < guardianList.length; i++) {
    require(isGuardian[keccak256(abi.encodePacked(guardianList[i]))] == true);
    require(guardianToRecovery[guardianList[i]].proposedOwner == newOwner);
    require(guardianToRecovery[guardianList[i]].recoveryRound == currRecoveryRound);
}

/// @custom:postghost function executeRecovery
assert(owner == newOwner);

/// @custom:invariant
function invariant(address newOwner_, address[] calldata guardianList_) public {
    newOwner = newOwner_;
    guardianList = guardianList_;
}
```

Ma dà positivo a tutto. Ma la speranza non è persa. Pensaci. Se reverta a me non va bene, e non mi va bene neanche se l'owner non è quello giusto. Ma se reverta passa per forza. È finalmente il momento di usare `/// @custom:negate`. Quindi asserisco che l'owner sia sbagliato, il che raggruppa l'owner sbagliato insieme al revert.

Ha senso? Non per forza. C'è ancora il problema di De Morgan. Cosa intendo? Se chiamiamo la proprietà che voglio controllare `ok` (nel nostro caso `ok = (owner == newOwner)`), e il modello $x$:

* $assert(ok) \Rightarrow \forall x,\ (x \to ok) \lor revert$
* $assert (\lnot ok) \Rightarrow \forall x,\ (x \to \lnot ok) \lor revert$
* $negate,\ assert(ok) \Rightarrow \exists x,\ (x \land \lnot ok) \land \lnot revert$
* $negate,\ assert(\lnot ok) \Rightarrow \exists x,\ (x \land \lnot ok) \land \lnot revert$

Io ho fatto l'ultima, che significa "esiste un modello che viola l'assert senza revertare". È quello che voglio? Non so, io vorrei $\forall x,\ (x \to \lnot ok) \to revert$. Voglio vedere se è equivalente all'altra. Proverei a usare il calcolo logico ma visto che non conosco bene la logica dei predicati farò a occhio:
* $(x \to \lnot ok) \to revert$
* $(\lnot x \lor \lnot ok) \to revert$
* $\lnot (\lnot x \lor \lnot ok) \lor revert$
* $(x \land ok) \lor revert$

Che ci somiglia quasi, sia chiaro. Però rimane il problema della differenza tra $\forall$ e $\exists$: v4 e v5 danno falso positivo, perché *esiste* un caso in cui l'assert passa (quando il proprietario corrente è l'originale), ma io vorrei controllare che l'assert passi sempre.

Comunque l'ho fatta così:

```Solidity
/// @custom:negate

/// @custom:ghost
address newOwner;
address[] guardianList;

/// @custom:preghost function executeRecovery
require(guardianList.length >= threshold);
require(inRecovery == true);
for (uint i = 0; i < guardianList.length; i++) {
    require(guardianToRecovery[guardianList[i]].recoveryRound == currRecoveryRound);
    require(guardianToRecovery[guardianList[i]].proposedOwner == newOwner);
    require(!guardianToRecovery[guardianList[i]].usedInExecuteRecovery);
}

/// @custom:postghost function executeRecovery
assert(owner != newOwner);

/// @custom:invariant
function invariant(address newOwner_, address[] calldata guardianList_) public {
    newOwner = newOwner_;
    guardianList = guardianList_;
}
```

trcyubinompminvgyfdtcfferfpkiobgh fhghuojkoouvgfxdtyuiokplèò boh lascio così. Faccio uguale recovery fails. Ah no! Non c'è bisogno, perché voglio che fallisca, quindi la revert va bene che sia positiva. E infatti tutto ok (tranne la v11 fatta apposta per fregare questo test perché butta il valore di threshold impostato).

### Certora e hashing

Devo capire se posso fare `recov-fails` in Certora anche senza generare hash validi.

#### Cast

Oppure provo a generare hash validi eh. Vediamo. Vediamo. Quello che mi manca è `abi.encodePacked()`, che a quanto pare rimuove il padding da un indirizzo. Secondo Copilot, basta fare così:

```CVL
bytes20 packedSender = to_bytes20(e.msg.sender);
require currentContract.isGuardian[keccak256(packedSender)];
```

Ok `to_bytes20(address)` dà errore di tipo, perché un indirizzo sta in 32 byte. No, un indirizzo sta in 20 byte in Solidity, ma viene paddato a 20 byte in Certora. Lo posso convertire in `uint20` in Certora? No! Perché Certora non mi fa convertire un indirizzo in un intero! Ma perché! Ah ma posso convertirlo in `uint256`. Non non è vero, secondo DeepSeek posso fare `uint256(e.msg.sender)` ma è falsissimo.

La soluzione fa schifo lol:

```CVL
address senderAddress = e.msg.sender;
bytes32 senderBytes32 = to_bytes32(senderAddress);
uint256 senderNum32 = assert_uint256(senderBytes32);
uint160 senderNum20 = assert_uint160(senderNum32%(2^(8*20)));
bytes20 senderBytes20 = to_bytes20(senderNum20);
require currentContract.isGuardian[keccak256(senderBytes20)];
```

Dà ancora negativo ma almeno questa require non dà errore di tipo, che è quello che volevo fare. Adesso lo rendo tutto una cosa sola.

```CVL
require currentContract.isGuardian[keccak256(to_bytes20(assert_uint160((assert_uint256(to_bytes32(e.msg.sender)))%(2^(8*20)))))];
```

Fa schifo.

Ho formattato così il cast:

```CVL
to_bytes20( // 20 byte array
	assert_uint160( // 20 byte uint
		assert_uint256( // 32 byte uint
			to_bytes32( // 32 byte array
				e.msg.sender
			)
		)
	)
)
```

Voglio ricordare ai cari lettori che questo cast avviene implicitamente in Solidity.

### Certora e i loop

Tornando a noi, questo test non funziona. Le require sono quelle giuste, corrispondono a quelle di Solidity. Gli assert mi tornano.

Ok il problema a quanto pare è che Certora sta girando con un limite di $1$ alla lunghezza dei loop. E che me ne faccio scusa? E come faccio a cambiarlo? Ok si può, ma mi dà stack overflow perché ho messo il limite a 256. E con un limite di 3 dà comunque N. Anche con 64. Fallisce `assert !lastReverted`. Quindi controllo tutti i require del contratto per vedere quale non passa. Oh ma che cazzo non ha più require e reverta comunque? COLPA MIA. Colpa mia. Non è pagabile, andava pagabile. Ok non è solo quello.

### Certora e gli indirizzi validi

> The `e.msg.value == 0` constraint fixed the previous counterexample. This is a **different revert**: Certora now finds `guardianList.length = 17`, and the first encoded address is `0x1000000000000000000000000000000000000f1a7` (`Results.txt`, `counterexample trace`).
> 
> That value is larger than the maximum 160-bit address. Solidity’s generated calldata decoder rejects it **before `executeRecovery`’s body runs**. So commenting out the function’s `require`s won’t prevent this revert; it’s not one of those checks.
> 
> The next thing to constrain in the spec is that every list entry is a valid 160-bit address, in addition to the list length. The trace’s decoder check is specifically testing that address-width condition; the li

Mi prendi in giro. Mi prendi in giro. Ma chi te lo fa fare? Ma se tu sei Certora, e sei fatto letteralmente solo per controllare contratti Solidity, perché hai tutte queste differenze da Solidity?

Non so come fare a limitare i valori degli indirizzi, ci penso dopo, addio. xr6cvybumopminvtydtgvujnm,ovydfcgvbinokhigcgh.

Vediamo un po' come si fa. È proprio vero che bisogna riposare, a mente fresca ci ho messo 15 secondi a rendermi conto che mi basta castare a un intero di Certora, prima ho provato a castare a un intero di Solidity. `to_mathint(guardianList[i]) < 2^160`. Continua a dare N.

Ho provato a evitare anche i duplicati.

```CVL
require forall uint256 i .
	forall uint256 j .
		i < guardianList.length && j < guardianList.length
		&& i != j
		=> guardianList[i] != guardianList[j]
	;
```

Non funziona neanche questo.

### Certora e hashing (parte interessante)

#### Cast

Ma certo. Era molto più semplice. Se non puoi portare il cavallo all'acqua, porta l'acqua al cavallo. Quella conversione lunghissima da indirizzo a byte sbagliava l'allineamento dei bit e anche la lunghezza. Basta generare un `bytes20` e confrontarlo con l'indirizzo.

```CVL
bytes20 senderHash;
require senderHash == to_bytes20(assert_uint160(to_mathint(e.msg.sender)));
require currentContract.isGuardian[keccak256(senderHash)];
```

Diamo un altro sguardo al mio bellissimo codice brutto:

```CVL
// modifier onlyGuardian
require currentContract.isGuardian[
	keccak256( // hash
		to_bytes20( // 20 byte array
			assert_uint160( // 20 byte uint
				assert_uint256( // 32 byte uint
					to_bytes32( // 32 byte array
						e.msg.sender
					)
				)
			)
		)
	)
];
```

Non funziona comunque neanche la nuova soluzione perché comunque questo stronzo di Certora casta il mio tanto agoniato `bytes20` in un `bytes32` prima di hasharlo. Copilot consiglia di scrivere la funzione di hashing in Solidity e poi chiamarla esternamente da Certora, come si faceva col vecchio `methods.spec`, ma non riesco a importarlo. Ho provato così:

```CVL
/// @custom:run certoraRun versions/SocialRecoveryWallet_v1.sol:Wallet certora/guardianHash.sol:Helper --verify Wallet:certora/recov-succeeds.spec --loop_iter 64
```

Ma non lo prende, ovviamente perché non funziona così. Quindi niente, basta, mi arrendo.

No non mi arrendo così arrivo a 4 ore di tirocinio fatte oggi. Come posso fare? Documentazione di Certora prima di tutto.

#### Astrazione

Dalla [documentazione](https://docs.certora.com/en/latest/docs/prover/approx/hashing.html) vedo che l'hash in Certora fa schifo schifissimo. Ci sono proprio delle perle.

* Certora sceglie la funzione `keccak256()` arbitrariamente, quindi non deve necessariamente corrispondere a quella usata da Solidity.
* La funzione di hashing usata da Certora non è necessariamente la stessa per ogni occorrenza del simbolo `keccak256`.
	* Se ho capito bene, questo significa che, dati `x` e `y` arbitrari, `keccak256(x) < keccak256(y) && keccak256(x) >= keccak(256)y` è vera, nonostante normalmente sia un semplicissimo esempio di contraddizione, cioè di espressione sempre falsa.

Quindi sto pensando che forse l'unica via è implementarla in Certora, cosa che molto probabilmente non funzionerebbe comunque. Boh non trovo nessuna formula online.

Sto anche pensando che non capisco questa cosa del limite del loop. Com'è che io posso, tecnicamente, fare copia incolla $2^{256}$ volte dello stesso codice in cui cambio solo una costante numerica, e quello me lo fai fare, ma se uso `forall` allora mi metti un limite perché fai stack overflow? Mannagia.

---

#### Se non puoi portare il cavallo all'acqua, porta l'acqua al cavallo

[[Keccac256|Ore di peripezie provando a implementare la funzione di hashing in CVL.]]

No basta. Mi sa che la funzione hash è un muro che Certora non riesce ad aggirare. È un muro, con l'`e.msg.sender` di Certora da un lato, e il `msg.sender` di Solidity dall'altro. E non lo possiamo attraversare. [Chat di DeepSeek](https://chat.deepseek.com/share/yj7achw8gt4xgpte2p) così quando metto in ordine gli appunti mi segno quello che ho scritto.

Ragioniamoci. Detto che secondo me non c'è una soluzione. Ma ragioniamoci. Il modificatore `onlyGuardian` richiede che l'hash dell'indirizzo del mittente sia approvato. Certora sa l'indirizzo del mittente e sa... Aspetta. C'è qualcosa. A Certora non importa che il mittente sia un guardiano, a Certora importa che il mittente sia tale da non essere la causa della revert. Leggiamo bene:

> if a number of guardians greater than or equal to the threshold have participated in the same recovery round, and selected the same new owner, then `executeRecovery()` will succeed and `owner == newOwner`.

Non c'è scritto da nessuna parte che il mittente deve essere un guardiano. Quindi io prendo un mittente a caso, chiamo il metodo, e richiedo che non reverti, in questo modo so che il mittente non causa una revert, *e poi* faccio il test. Devo tirare fuori `lastStorage`.

Praticamente mi segno lo storage iniziale con `storage initial = lastStorage;`, e poi lo ripristino nella chiamata con `executeRecovery(...) at initial;`.

Metto questo all'inizio:

```CVL
// Find a sender that doesn't make the method revert
method f;
calldataarg args;
require f.selector == sig:executeRecovery().selector;
f@withrevert(e,args);
require(!lastReverted);
```

E poi cambio la chiamata:

```CVL
executeRecovery@withrevert(e, newOwner, guardianList) at initial;
```

Ok bene la mia idea ha funzionato. Nuovo problema: troppi loop nel metodo. Provo ad aggiungere la flag `--optimistic_loop` alla chiamata. P. P. P! Adesso lo faccio girare su tutti e fine.

##### Troubleshooting

Vediamo i risultati. Abbiamo dei falsi positivi:

* v4, v5, v10: Boh, non so perché, dovrebbe essere semplice vedere che mette il proprietario sbagliato.
* v12, v13: Ma come scusa, reverta in una condizione in cui non dovrebbe e te ne freghi.
* v14: Poco da fare, diventa vacua perché non esiste un mittente valido.

E che succede? Boh.

Per v4, provo a mettere che il nuovo proprietario non deve essere un guardiano. No, vale comunque. Per capire, vediamo chi esce negativo. Solo v16 e v17, dove la recovery non cambia il proprietario.

Il problema è che io sto aggiungendo require, ma le require possono solo rendere il risultato più positivo, io lo voglio rendere più negativo.

Ok ho cambiato l'ordine delle istruzioni e v4 è giusta.

v3 è falsa negativa. Ma è colpa mia, ho fatto male la ground truth. Poi abbiamo 10 12 13 14. 10 non l'ho capita, imposta il proprietario sbagliato, non dovrebbe passare. LE altre possono revertare anche quando sono rispettate le precondizioni.

14 soprat- ahhhh... Reverta sempre, quindi il primo passo di trovare un sender che funziona fallisce e il test passa vacuamente.

v10 è identica a v4 però, l'unica differenza è che cambia la lista dei guardiani. Ah niente, perché leggo la lista dei guardiani prima di chiamare il metodo.

Cosa sta facendo il mio codice?

1. Crea variabili di input, ambiente e storage
2. Requirement semplici
3. Requirement sulla lista dei guardiani
4. Chiama il metodo per cercare un mittente che vada bene
5. Chiama il metodo per davvero
6. Assert

Sposto lo storage a dopo il passo 3 e vedo che succede.

Ha funzionato per v10. Ora giro il test per gli altri e spero bene. No aspetta non ha senso. Ho messo il salvataggio dello storage tra un requirement e l'altro della lista dei guardiani, perché è cambiato? v4 rimane TN. E v12 diventa TN. Giro tutti i test e vedo.

Devo vedere come funziona il salvataggio dello storage, e in generale mettere in ordine questi appunti, ho quasi 20k parole in un solo documento e sta diventando fastidioso scorrere fino in basso per aggiungere cose.

In realtà non so come metterli in ordine, la maggior parte degli appunti sono abbastanza inutili.

Che succede, non ho cambiato il test ma adesso v4 e v10 danno FP. E ora rieseguo e dà TN su v4. Che succede?

#### Altre applicazioni dello stesso concetto

**recov-fails** è simile, ma molto più semplice, perché ha meno precondizioni, visto che non devo evitare che fallisca per motivi diversi da quelli specificati.

Ora posso anche fare **recov-implies-guardian**. So come controllare che il mittente è un guardiano, so come controllare che la recovery funzioni. Semplicemente, se **recov-succeed** era $isGuardian(sender) \land Α \to recov \land \lnot revert$, questa è $recov \vdash \lnot revert \to isGuardian(sender)$.

Per avere un mittente tale che sia anche guardiano, uso lo stesso trick di tentare una chiamata generica. No aspetta, non so. Perché stavo usando il fatto che $\lnot revert \to isGuardian(sender)$. Ma questo non significa che $revert \to \lnot isGuardian(sender)$, significa $revert \to \lnot isGuardian(sender) \lor A$. Per essere sicuro che il mittente non sia un guardiano, devo usare il sillogismo disgiuntivo e negare le altre precondizioni di successo della recovery. Quindi mi servono anche tutti quegli altri loop, che possono comunque restare quasi invariati credo.

Sto anche notando che con "recov" non intende "questa chiamata avviene con successo" ma "ha partecipato a una recovery in passato", che è salvato in un array. Quindi non serve fare cose strane con lo storage per fare due chiamate indipendenti. Ed è un array le cui chiavi sono indirizzi (è lo stesso che leggiamo nel loop), quindi non c'è il problema dell'hash.

---

Non funziona. Non funziona molto bene. Dà negativo su v1 com'è giusto che sia, ma dà negativo anche su v2. Questo mi fa pensare che il mio $\lnot A$ del sillogismo disgiuntivo sia sbagliato.

La logica del test mi sembra sensata. Ci mette molto di più a girare su v2, quindi sicuramente sta cercando qualche loophole. Cosa farei senza Copilot. Ok il solito, non ho impostato lo stato di partenza.

Il fatto che le require rendano il test più positivo, e le assert più negativo, mi ricorda comunque il calcolo delle sequenze.

Ok non ho capito questa cosa. Ora ho reso più sensato lo stato di partenza e v1 mi esce positiv... Ah... Devo fare due ambienti forse? Il problema qui è che diventa vacua. No ho già dimenticato il mio ragionamento. Ah sì, essenzialmente un negativo richiede che passi del tempo tra quando un indirizzo partecipa in una recovery e quando faccio l'assert, ma non so come farlo. Perché a questo punto è ovvio che, dopo la recovery, se non reverta allora vuole dire che il mittente ha partecipato alla recovery, e se reverta non ha partecipato.

Provo a usare lo storage iniziale nella chiamata. Niente.

Quello che succede è che io mi faccio un setuppone per chiamare il contratto in modo tale che l'unico modo per cui reverti sia... Eccetera eccetera. Insomma questa cosa mi sporca lo stato del contratto, ma io voglio sperimentare su uno stato arbitrario.

La mia soluzione, se si può fare, è di prendere tutto questo setuppone e metterlo in una funzione che ha il solo scopo di determinare se il mittente è un guardiano. Poi uso questa conoscenza in un'invariante, e l'invariante controlla stati arbitrari credo.

Copilot mi consiglia "ghost state". Dei tre paragrafi, queste due parole sono l'unica cosa utile. Sarebbe bello se facessero un LLM che risponde alle tue domande dicendoti cosa cercare su Google, perché è quello che ha appena fatto Copilot indirettamente.

Ok, un passo avanti mentalmente. Facciamo un passo avanti. Io sto leggendo `currentContract.guardianToRecovery[e.msg.sender].usedInExecuteRecovery` durante l'assert, cioè dopo la recovery. Questo è sbagliato, perché leggere la verità di `senderIsGuardian` modifica `usedInExecuteRecovery` (effetto osservatore). Male. L'idea era quindi di leggere `usedInExecuteRecovery` all'inizio, ma devo richiedere che sia falso per poter leggere `senderIsGuardian`.

Non so come funzioni lo storage. Quindi... L'idea. È di. Leggere `usedInExecuteRecovery`, salvare lo storage, e poi fissare `usedInExecuteRecovery` a falso. Ma questo non funziona.

Un altro modo per controllare che il mittente sia un guardiano c'è. Perché `executeRecovery` non è l'unica `onlyGuardian`. A me basta che sia `onlyGuardian`. Ed `executeRecovery` è l'unica che modifica `usedInExecuteRecovery` (abbastanza ovvio dal nome). Enorme passo avanti. Risolto tutto forse credo spero.

Ok ok ok. Non ho voglia adesso, spero che funzioni.

Questo tirocinio sembrava inutile, ma effettivamente mi sta insegnando a probare il codice senza metterci mano. Io col codice Certora sto leggendo solo le informazioni che il contratto mi permette di leggere. Sarebbe così facile sapere che il mittente è un guardiano se potessi leggere la lista, ma la lista è hashata e quindi devo fare tutti questi giri per ottenere l'informazione, ma devo stare attento a non modificare troppo lo stato, altrimenti la mia verifica diventa vacua.

Siamo sicuri che questo ragionamento funzioni? Per controllare `senderIsGuardian`, devo chiamare `supportRecovery`. Ma poi devo controllare che possa. Ah no. Allora. Devo vedere se il mittente ha partecipato a una recovery. E poi devo vedere se il mittente ha proposto o supportato una recovery. Sono compatibili le due cose? Sembra di sì, perché entrambe le azioni impostano `usedInExecuteRecovery` a falso, quindi prima di chiamarla può essere anche vero.

Ah... Tra l'altro... Non è che potevo semplicemente fare così anche con l'altro test?

Ok allora, neanche questo funziona ovviamente, perché non parte da uno stato sensato. Quindi anche con v2 Certora può inventarsi uno stato che falsifica il test, anche se non è raggiungibile in v2.

Controllo se un'invariante può controllare se un metodo reverta. Non sembra. Non capisco come fare.

Devo stare attento a controllare che non ci siano overflow, perché un metodo può revertare non solo quando c'è scritto ma anche quando c'è un overflow, per esempio con un'addizione. Non c'entrava in questo caso.

### Situazione

I test ci sono tutti. Vediamo la situazione dei falsi.

SolCMC
* ==🟢**recov-fails** FPv11: variabile `threshold` impostata male, niente da fare==
* ==🟢**recov-implies-guardian** FNv14: errore mio, ops==
* **recov-implies-guardian** FNv2: molto strano che SolCMC sbagli questa
* **recov-succeeds** FPv3v4v5v10: non capisco, imposta un proprietario sbagliato
* **recov-succeeds** FPv12v13: non capisco, reverta quando non dovrebbe
* ==🟢**recov-succeeds** FNv15: normale, revert+negate==

Certora:

* ==🔴**no-recov** FNv16v17: esiste il metodo da chiamare, ma non fa niente, non so come risolvere senza sovraspecificare==
* **owner-cannot-change** FNv3v14v15v16v17: ok dà negativo a tutto, da cambiare
* **recov-fails** FNv16: non ha senso per nientissimo
* ==🟡**recov-implies-guardian**: niente da fare==
* ==🟢**recov-succeeds** FPv14: vacuo, richiede che esista un mittente che non fa revertare==

### Satisfy e assert

Posso usare satisfy. Eccoci. Forse posso fare due regole dentro una spec. Forse. Spero. Dai. Se posso usare satisfy e posso mettere due regole, metto una seconda regola che richiede che esista almeno un mittente che non fa revertare. Boh vedo `satisfy` in Template e nei test di regressione, credo vada bene.

Mi dice che non posso combinare satisfy e assert. Brutto. È strano però, perché non li ho messi nella stessa regola. E sul sito di Certora c'è scritto che non vanno messi nella stessa *sotto*regola, e sul [GitHub di Certora](https://github.com/Certora/Examples/blob/14668d39a6ddc67af349bc5b82f73db73349ef18/CVLByExample/ConstantProductPool/certora/spec/ConstantProductPool.spec#L243) vedo una spec con satisfy in una regola e assert in un'altra.

Non è un limite di CVL, è nelle regole dello script di Franco Sainas. Sarà una regola fissa del progetto, che non capisco visto che non è una limitazione di Certora, è una regola imposta a caso.

Comunque la mia soluzione era questa, molto semplice:

```CVL
supportRecovery@withrevert(e,addr);
satisfy !lastReverted;
```

### Altro

Proverei **owner-cannot-change**.spec. Chiaramente non va bene un'invariant. Faccio una regola normale, che chiama un metodo e vede se i l proprietario è cambiato. Ah no, il primo proprietario deve essere sempre il proprietario per la regola. Niente comunque. Ah ma aspetta, prima richiedo che il vecchio proprietario sia il primo proprietario. Ebbene funziona.

Con questo fix, rimangono solo due falsi: v3, che non fa altro che non permettere al proprietario di cambiare, e v17, che non fa niente ma reverta quando serve. Non ha senso ma lo lascio così. Ci sono solo tre veri positivi, 14, 15 e 16, dove la recovery o reverta o non fa niente. Strano che v17, che è la fusione di v15 e v16, prenda un falso negativo.

Mi viene il dubbio che non debba evitare che il metodo chiamato sia il costruttore. Dubito, ma provo. Mi sa che non si può neanche fare. Ah ok v3 fallisce perché c'è un loop nel contratto. Metto `--optimistic-loop`. E ora v3 dà TP, e v1 dà TN. Bello. E allora credo che **no-recov** abbia lo stesso problema. E **recov-fails**? Strano.

Tutto risolto con **owner-cannot-change**. **no-recov** è rimasto uguale. In effetti è solo ambigua la descrizione, "la recovery non dovrebbe mai succedere", ma intendi il metodo o l'azione? Perché in v16 e v17 avviene il metodo ma non l'azione, e il mio test controlla che non avvenga il metodo, invece il test di Franco Sainas asserisce che `!_recovered`. Però boh, da vedere se mi posso fidare di quella variabile, in effetti il contratto si può benissimo implementare senza. Boh, questo contratto è strano.

Vediamo se questo risolve **recov-fails**. Risolve eccome. v11 rimane sbagliato ma non c'è niente da fare.

Quindi ora siamo in questa situazione:

SolCMC
* ==🟢**recov-fails** FPv11: variabile `threshold` impostata male, niente da fare==
* **recov-implies-guardian** FNv2: molto strano che SolCMC sbagli questa
* **recov-succeeds** FPv3v4v5v10: non capisco, imposta un proprietario sbagliato
* **recov-succeeds** FPv12v13: non capisco, reverta quando non dovrebbe
* ==🟢**recov-succeeds** FNv15: normale, revert+negate==

Certora:

* ==🟡**no-recov** FNv16v17: possibile errore nell'interpretazione della proprietà==
* ==🟢**owner-cannot-change**: tutto giusto==
* ==🟢**recov-fails** FNv11: com'è normale che sia==
* ==🟡**recov-implies-guardian**: niente da fare, parte da stati invalidi==
* ==🟢**recov-succeeds** FPv14: vacuo, richiede che esista un mittente che non fa revertare==

Direi che ora mi concentro su SolCMC.

Ok, ho detto abbastanza [[Formalizzazione|baggianate]]. È il momento di vedere SolCMC.

In **recov-implies-guardian**, in inglese dice "has participated in a recovery", che non è ben definito. Una recovery ha tre "fasi": l'inizio, il supporto, e l'esecuzione. Nel mio test Certora, che funziona, io controllo che l'indirizzo abbia partecipato all'esecuzione, ma il test SolCMC controlla che abbia partecipato all'inizio o al supporto. Non credo c'entri nulla. Esatto non c'entra nulla.

Ok, noto che gli unici positivi sono i soliti indiziati, quelli che non fanno niente. Questo è perché gli array non vengono aggiornati e il test passa vacuamente.

Vediamo il log:

```log
Warning: CHC: Error trying to invoke SMT solver.
   --> /home/eic/Documents/Uni/git/contracts-verification-benchmark/contracts/social_recovery_wallet/solcmc/build/contracts/SocialRecoveryWallet_recov-implies-guardian_v2.sol:139:9:
    |
139 |         assert(isGuardian[keccak256(abi.encodePacked(a))]);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Warning: CHC: Assertion violation might happen here.
   --> /home/eic/Documents/Uni/git/contracts-verification-benchmark/contracts/social_recovery_wallet/solcmc/build/contracts/SocialRecoveryWallet_recov-implies-guardian_v2.sol:139:9:
    |
139 |         assert(isGuardian[keccak256(abi.encodePacked(a))]);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Copilot non aiuta. Sembra che il problema sia che al solver non piace `keccak256`, di nuovo. Non so come risolvere. Non posso fare il trick della revert perché su SolCMC le revert passano i test. Provo a farla al contrario, $(p \to q) \leftrightarrow (\lnot q \to \lnot p)$.

Adesso dice così:

```log
Warning: CHC: Error trying to invoke SMT solver.
   --> /home/eic/Documents/Uni/git/contracts-verification-benchmark/contracts/social_recovery_wallet/solcmc/build/contracts/SocialRecoveryWallet_recov-implies-guardian_v2.sol:139:9:
    |
139 |         assert(!guardianToRecovery[a].usedInExecuteRecovery);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Warning: CHC: Assertion violation might happen here.
   --> /home/eic/Documents/Uni/git/contracts-verification-benchmark/contracts/social_recovery_wallet/solcmc/build/contracts/SocialRecoveryWallet_recov-implies-guardian_v2.sol:139:9:
    |
139 |         assert(!guardianToRecovery[a].usedInExecuteRecovery);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Quindi forse non c'entra `keccac256`. E allora niente, non so come fare. Non ha senso.

Con **recov-succeeds**, potrei semplicemente aver fatto un disastro con nomi di variabili e scope. Ok, non era quello il problema, ma di sicuro fa piacere correggerlo. Siamo in negate, quindi aggiungere più require va in negativo. Io rimetto la regola che controlla che tutti i guardiani siano guardiani. Ah ma aspetta. Siamo in negate. Quindi basta una volta che lo fa giusto per renderla positiva. Allora non so.

---

Vediamo bene **recov-succeeds**.

> In inglese:$$constr(G, t) \vdash |\{g\ |\ g \in G' \land Rec(g, r, o) \land isG(g)\}| \geq t \Rightarrow exRec \to \lnot rev \land own'=o$$

> In v1:$$constr(G,t) \vdash isG(m.c), inRec, |g|\geq t, $$

No mi arrendo, è davvero infattibile farla bene, non ha senso. Niente fatto sta che sono equivalenti.

Il test SolCMC fa $|G| \geq t, inRec, \forall g \in G (g.r=r \land g.o = o \land \lnot g.u) \Rightarrow o' = o \land \lnot revert$. Mi sembra giusto. Ah no ho fatto un casino. De Morgan, esiste un esempio, non per ogni modello ma esiste un tale modello. Infatti siamo pieni di falsi positivi. Perché siamo in negate.

Che versioni hanno falsi positivi?

v3: Il processo di recovery può succedere, ma alla fine non cambia il proprietario.

Il falso positivo avviene quando esiste almeno un modello che soddisfa la proprietà, visto che siamo in negate. Visto che siamo in negate, aggiungere requisiti rende la proprietà più falsa. Quindi aggiungo che il proprietario proposto non deve essere quello corrente, perché se lo fosse, non modificare il proprietario soddisferebbe la proprietà. Soddisfa ancora. Metto che il nuovo proprietario non può essere un guardiano. Niente.

Non ha senso. No aspetta non capisco. In che modo le mie variabili interagiscono col metodo? Ecco, ho fatto un casino. Le preghost e postghost sono nello scope del metodo a cui si riferiscono. Quindi quando ho cambiato il nome per evitare lo shadowing, non dovevo. Perché cambiando il nome, diventano completamente scollegate dal metodo. Però passa comunque. Ok ho spostato la require del proprietario diverso dal proprietario e ora è giusto. Giro su tutti e vedo.

Devo dire che quel test è da rifare, perché l'ho fatto con molta confusione. Ok v10 e v4 rimangono sbagliati.

Invece forse dovevo tenere gli identificatori diversi, e poi usare una require per averli uguali a quelli dell'invariante. Boh.

L'ho reso più sensato. v3 non passa. v1 invece passa. Ok quello che ho fatto è stato che l'invariante ha come parametro solo il nuovo proprietario, che viene richiesto sia uguale a quello del parametro del metodo. Come secondo la descrizione in inglese, si richiede che i guardiani che partecipano siano d'accordo e siano almeno il threshold. Richiedo anche che il test non passi banalmente con un proprietario proposto uguale a quello corrente. E poi asserisco che il proprietario sia quello del parametro dell'invariante.

Però v4 passa. Come siamo messi rispetto a prima? FPv4v5v10v13, FNv15. Risolti due e peggiorato uno. v4 non ha senso che passi, perché controllo che il proprietario proposto non sia un guardiano. Va be', non capisco.

Ho aggiunto che il proprietario proposto non deve essere il mittente dei metodi relativi alla recovery. E v4 passa. Ah siamo in negate, devo farla al contrario. Non capisco cosa sto facendo. Ho negato certe require e boh v4 passa ancora. Forse le require devono restare dritte e le assert devono restare storte. Sì perché le require dentro i metodi restano uguali.

Il problema è la negate. La negate è abbastanza inutile. Perché basta un singolo esempio di modello adatto per renderla positiva. v13 ha lo stesso problema.

Situazione:
* ==🟢**recov-fails** FPv11: variabile `threshold` impostata male, niente da fare==
* ==🟡**recov-implies-guardian** FNv2: strano ma niente da fare==
* ==🔴**recov-succeeds**: con la negate basta un solo modello valido==

v8 dà molto `UNK`.

Non so che altro fare con questo contratto. Metto i commenti alla ground truth e provo con un altro.

---

## Versione nuova

### Pianificazione

Dopo quanto emerso dal colloquio con Bartoletti, ora so che posso aggiungere proprietà a casi d'uso che mi sembrano sottospecificati. Questo è esattamente il caso per Social Recovery Wallet, che ha sei versioni con la stessa ground truth di v1. Queste sono:
* v6: Tutti gli indirizzi sono trattati come guardiani.
* v7: Tutti gli indirizzi sono trattati come proprietari.
* v8: Il proprietario è sempre considerato un guardiano.
* v9: Dopo la recovery, il vecchio proprietario sostituisce il guardiano che ha iniziato la recovery.
* v18: `executeExternalTx` è rientrante.
* v21: quando il contratto controlla se un indirizzo è un guardiano, quell'indirizzo diventa un guardiano.

Che proprietà posso aggiungere che evidenziano le differenze nel comportamento di queste versioni rispetto a v1?
* Solo un indirizzo è il proprietario.
* Almeno un indirizzo è il proprietario.
* Il proprietario non è un guardiano?
* Prima e dopo la recovery, la lista dei guardiani è uguale.
* Solo la rimozione di un guardiano cambia la lista dei guardiani.

La cosa simpatica di quella per v9 è che non devo controllare l'intera lista. Mi basta usare un indirizzo come parametro, e dire che $\forall a : Addr,\ a \in G_{before} \leftrightarrow a \in G_{after}$. Quel $\forall a : Addr$ significa `invariant (address a)` o `address a;`. Stessa cosa quella per v21.

Pensiamoci bene:
* **only-one-owner**: if no recovery happens between two transactions, if an address behaves as the owner in the first transaction, then no other address must behave as an owner in the second transaction.
* **owner-exists**: at any given time, at least one address behaves as the guardian.
* **owner-not-guardian**: if an address behaves as the owner, it doesn't behave as a guardian.
* **recov-not-change-guardians**: if and only if an address `a` is a guardian before `executeRecovery` is called, then `a` is a guardian after `executeRecovery` is called.
* **guardian-change-implies-removal**: if an address `a` is a guardian before a transaction and isn't a guardian after it, or `a` isn't a guardian before a transaction and is a guardian after it, then the transaction is a call to `executeGuardianRemoval`.
L'ultima è una versione più generale della penultima.

Non so se **owner-not-guardian** deve esistere.

Tra l'altro **recov-succeeds**.sol non so bene come farla. Deve per forza essere in negate, non so come faccia a trovare un esempio che funziona.

---

Ho avuto un'idea all'improvviso. La mia soluzione per sapere se il mittente è un guardiano è stata di chiamare un metodo e vedere se reverta. Questo è perché quel metodo reverta se il mittente non è un guardiano.

Posso implementare il contratto in modo equivalente rimuovendo questa cosa.

Semplicemente la lista di guardiani a supporto della recovery può essere aggiornata o non aggiornata a seconda di chi è il mittente. Se il mittente non è un guardiano, la lista non viene aggiornata.

Posso risolvere considerando come fallito il metodo non solo se reverta ma anche se non cambia niente. Ma anche lì, sicuramente posso fare anche altro.

Molto semplice tra l'altro:

```Solidity
modifier onlyGuardian {
	if(isGuardian[keccak256(abi.encodePacked(msg.sender))]){
		_;
	}
}
```

ll problema è che SolCMC è lentissimo con questo contratto.

### Reimplementazione

Provo a implementare l'intero contratto da capo.

> This wallet can be used by the owner to make transactions by calling the
`executeExternalTx()` function, by providing the desired recipient
contract/externally owned account (EOA), an ether value, and arbitrary data.

Tecnicamente tutto quello che viene menzionato è questo:

```Solidity
contract SocialRecoveryWallet {

    address owner;

    function executeExternalTx(address recipient, bytes memory data) public payable {
        (bool success,) = recipient.call{value: msg.value}(data);
        require(success);
    }
}
```

Poi c'è questo:

> In case of lost private key, a recovery process can be initiated by a guardian.

Tecnicamente non so cosa sia una *private key*, ma immagino sia una cosa di Ethereum e non una cosa del contratto. Sembra di sì. Quindi significa "se hai perso l'account".

La mia implementazione è molto diversa da quella originale. Soprattutto perché essendo vecchissima (è di Franco Sainas) contiene rimasugli delle vecchie versioni del progetto. In particolare il contratto contiene molte variabili che chiaramente esistono solo per rendere possibili i test.

Poi sorge un altro problema: se reimplementi il contratto così come dicono le specifiche, i test si aspettano nomi specifici per le variabili, ma le specifiche non li specificano. Quindi i test esistenti non sono compatibili con la mia implementazione.

Alla fine, la mia implementazione tecnicamente funziona. In teoria.

### Proprietà

La domanda adesso è: come implementerei i test perché siano compatibili con la mia versione?
* **no-recov**: Semplice ok.
* **owner-cannot-change**: Salvati il proprietario una volta, asserisci che non cambi (ignorando la descrizione corrente brutta).
* **recov-fails**: Semplice con una postghost con SolCMC, invece non so con Certora.
* **recov-implies-guardian**: Stesso metodo.
* **recov-succeeds**: Aggiungi una conta di guardiani con una postghost (con Certora non so).

E che proprietà aggiungerei?
* **owner-not-guardian**: The owner is not a guardian.
* **removal-succeeds**
* **can-cancel-removal**: If a call to `cancelGuardianRemoval(a)` is followed by `executeGuardianRemoval(a, b)` with no in-between calls, `a` should still be a guardian immediately afterwards.
* **recov-implies-current-guardian**
* **removal-implies-owner**
* **removal-can-happen**: Quello che facevo con **owner-cannot-change**

Come modificherei quelle presenti?
* **no-recov** diventa **can-recov** con una negate.
* **owner-cannot-change** diventa **owner-can-change**
* **recov-not-implies-guardian** magari

Praticamente non mi piace che ce ne siano false di default, rende meno leggibili i risultati e la ground truth quando devi tenere a mente quali proprietà sono buone e quali cattive. La negate esiste, usiamola.

Quindi la lista finale sarebbe:
* **recov-can-happen**
* **recov-threshold**
* **recov-requires-guardian**
* **recov-succeeds**
* **recov-can-cancel**
* **removal-can-happen**
* **removal-requires-owner**
* **removal-can-cancel**
* **can-change-owner**
* **can-change-guardian**

Mi sa che lo sto praticamente rifacendo da capo. Che va benissimo visto che fa schifo, era abbandonato per un buon motivo e Bartoletti voleva eliminarlo.

Non mi dispiace.

A questo punto rifarei la lista di versioni, visto che stiamo praticamente ripartendo da 1.

Migliorerei comunque la v1 per comodità di modifica. In particolare:
* Mettere in ordine.
* Trasformare require in modificatori.
* Stati?

E poi vorrei rifare anche la descrizione perché è brutta, ma la mia implementazione a sua volta si basa sulla descrizione, quindi non ha molto senso cambiarla.

---

Io a questo punto faccio una cosa particolare. Faccio una nuova branch in cui SRW è rifatto da capo, e metto lì le nuove proprietà e tutte le nuove versioni.

#### Pratico e variabile

Un problema che sto notando è lo stesso che c'era prima: cosa significa "essere il proprietario" o "essere il guardiano"? Sono il proprietario se lo dice la variabile `owner` o se lo dicono i fatti?

Sembra lecito creare due versioni per ogni proprietà:
- Essere proprietario/guardiano per la variabile;
- Essere proprietario/guardiano nei fatti.

Quindi avremmo:

- **can-change-guardian**: If an address `a` has behaved as a guardian, it might not behave as a guardian now.
- **can-change-guardian-variable**: If an address `a` was in the guardian list, it might not be in the guardian list now.
- **can-change-owner**: If an address `a` has behaved as an owner, it might not behave as an owner now.
- **can-change-owner-variable**: The value of the variable `owner` can change.
- **recov-can-cancel**: If a call to `cancelRecovery()` is followed by `executeRecovery()` with no in-between calls, if an address `a` behaved as the owner before `executeRecovery()` then it must behave as the owner immediately afterwards.
- **recov-can-cancel-variable**: If a call to `cancelRecovery()` is followed by `executeRecovery()` with no in-between calls, the content of the variable `owner` before `executeRecovery()`must be the same as its content immediately afterwards.
- **recov-can-happen**: If `supportRecovery()` was called successfully at least the number of times specified by the `threshold` parameter of the constructor and `cancelRecovery()` wasn't called, then the address that behaves as the owner must be different before and after the call to `executeRecovery()`.
- **recov-can-happen-variable**: If `supportingGuardianCount` for the current round is at least `guardianThreshold` and the contract is in the `inRecovery` state, then the content of the `owner` variable must be different before and after the call to `executeRecovery()`.
- **recov-requires-guardian**: ???
- **recov-requires-guardian-variable**: ???
- **recov-succeeds**: Same as **recov-can-happen**?
- **recov-succeeds-variable**: Same as **recov-can-happen-variable**?
- **recov-threshold**: Reverse **recov-can-happen**?
- **recov-threshold-variable**: Reverse **recov-can-happen-variable**?
- **removal-can-cancel**: Variation of **recov-can-cancel**.
- **removal-can-cancel-variable**: Variation of **recov-can-cancel-variable**.
- **removal-can-happen**: Variation of **recov-can-happen**.
- **removal-can-happen-variable**: Variation of **recov-can-happen-variable**.
- **removal-requires-owner**: Guardian behavior changes if owner behavior.
- **removal-requires-owner-variable**: Guardian list changes if owner variable.

Ti dirò. È complicato. È complicato soprattutto scrivere le descrizioni delle proprietà in modo preciso ma che non sia fastidioso da leggere. E soprattutto i test SolCMC per qualche motivo girano lentissimi (probabilmente perché il contratto è molto lungo).

Ma sono molto contento di aver scritto un contratto di più di 100 righe quasi da zero. È una cosa semplice ma almeno mi sento di fare qualcosa di utile per il progetto.

Scrivo meglio le proprietà in modo che siano comprensibili per me, ricordando implicitamente che ci sono anche le variazioni:

- **can-change-guardian**: Guardian status of an address can change.
- **can-change-owner**: Owner status of an address can change.
- **recov-can-cancel**: Owner stays the same if recovery is canceled.
- **recov-can-happen**: Owner changes if recovery conditions are met.
- **recov-requires-guardian**: If the recovery state changes, the caller is a guardian.
- **recov-succeeds**: ???
- **recov-threshold**: Owner stays the same if recovery threshold isn't met.
- **removal-can-cancel**: Guardian list stays the same if removal is canceled.
- **removal-can-happen**: Guardian list changes if conditions are met.
- **removal-requires-owner**: If the guardian list changes, the caller is the owner.

Così è molto semplice. Diventa una cosa del genere:

```Solidity
assert(wasGuardian != isGuardian);
assert(wasOwner != isOwner);
cancelRecovery(); assert(wasOwner == isOwner);
executeRecovery(); assert(wasOwner != isOwner);
assert((oldState == newState) || isGuardian(msg.sender));
/* */
assert(count >= threshold || wasOwner == isOwner);
cancelRemoval(); assert(wasGuardian == isGuardian);
executeRemoval(); assert(wasGuardian != isGuardian);
assert(wasGuardian == isGuardian || isOwner(msg.sender));
```

A seconda della variazione (variabile o effettivo), la definizione di "was" e "is" cambia.

La cosa simpatica che posso fare con questa cosa è far vedere che se ci basiamo troppo sulle variabili, una versione che maliziosamente ignora le variabili e usa delle altre variabili nascoste o cose del genere può eludere il controllo. E così vengono a galla i limiti di SolCMC e Certora: viene male sondare indipendentemente il contratto in più condizioni diverse.

Per questo è anche importante fare proprietà che richiedono che gli identificatori siano utilizzati correttamente. E soprattutto scrivere gli identificatori nelle specifiche, cosa completamente assente da questo contratto. Però è anche interessante vedere fino a dove ti puoi spingere con queste limitazioni.

Per esempio nelle specifiche non c'è scritto da nessuna parte che `cancelRecovery()` deve esistere. E magari posso anche fare una versione che non lo usa, ma annulla implicitamente una recovery se ne viene iniziata un'altra.

### Facendo

Per ora faccio i test. Comincio con **can-change-owner**. Nella versione variabile, basta confrontare il valore della variabile `owner`. Nell'altra versione, non so, perché si basa sulle revert.

"Can change owner" significa che basta un esempio di proprietario cambiato. Quindi. Ehh. Metto delle postghost ai metodi che dovrebbero richiedere il proprietario. Mi segno l'indirizzo che gli è andato bene. Se cambia, abbiamo un esempio. No dai abbastanza semplice.

Sai che invece **can-change-guardian**.sol ha proprio quel problema?

Pensiamoci bene. Prendiamo un mittente che non fa revertare un metodo per guardiani. Come farei **cant-change-guardian**? Asserendo che, arrivati alla fine di quel metodo, il mittente non. Eh no. Eh no, perché. No non so.

Funziona col proprietario perché è solo uno. Come si fa?

Prendiamo un indirizzo `a`. Assumiamo che prima non revertasse. Ok. Ok. Poi. Se adesso reverta, ok bene. Vogliamo almeno un esempio di questa cosa. Almeno un esempio significa negate. Ma negate significa che le revert sono negative. E allora niente. Non si può.

---

**only-one-owner** non si può in SolCMC. Richede di fare due chiamate dallo stesso punto di partenza. Serve Certora per quello.

**removal-can-happen-variable** è semplice. Chiaramente tutti quelli non-variable che riguardano lo status di guardiano non si possono fare in SolCMC.

In 10 minuti dà UNK. Non lo so. Non capisco neanche il criterio. Sarà che è un contratto molto complesso.

---

Aspetta. **recov-can-cancel** deve dare positivo se facciamo cancel, execute, revert. E negativo se facciamo cancel, execute, non revert. Quindi. Basta fare una variabile che cambia lo stato. Ah non non proprio. Ah no. Niente. No no. Perché devo. Hmm.

Allora. Diciamo che io sono il proprietario. Quindi faccio un'azione da proprietario e non reverta. Poi si fanno cancel ed execute. Se faccio un'azione e non reverta tutto ok. Altrimenti negativo. Non può essere così semplice. E infatti non lo è: il metodo può revertare per un altro motivo.

Ma farei un altro insieme di proprietà, **recov-cancel-execute-revert** e **removal-cancel-execute-revert**. Abbastanza autoesplicative.

* **recov-cancel-execute-revert**: A call to `executeRecovery` immediately following a successful call to `cancelRecovery` with no in-between calls always reverts.
* **removal-cancel-execute-revert**: A call to `executeGuardianRemoval(a,b)` immediately following a successful call to `cancelGuardianRemoval(a)` with no in-between calls always reverts.

Semplice macchina di stati. Gli stati sono lo stato iniziale, lo stato di annullamento, e lo stato di esecuzione successiva all'annullamento. Se l'ultimo stato è raggiungibile, la proprietà è falsificata.

Quella dei guardiani però è molto più lenta, e bisogna stare attenti all'invariante, perché stiamo dando un indirizzo da controllare in input, quindi non bisogna assegnarlo più di una volta. Infatti esce negativa. Per il problema della riassegnazione, la mia soluzione è questa:

```Solidity
/// @custom:invariant
function assignAddr(address a) public {
    require(!addrAssigned);
    addr = hashing(a);
    addrAssigned = true;
}
function invariant() public {
    require(addrAssigned);
    assert(state_ != State_.EXECUTED);
}
```

Ma in realtà mi basta controllare che l'hash corrisponda nei due metodi, e se non corrisponde torno a start.

A parte che stavo usando un identificatore già usato nel contratto.

Secondo Copilot e i log, non è davvero un negativo, è il solver che si arrende:

```log
Warning: CHC: Error trying to invoke SMT solver.
   --> /home/eic/Documents/Uni/git/contracts-verification-benchmark/contracts/social_recovery_wallet/solcmc/build/contracts/SocialRecoveryWallet_removal-cancel-execute-revert_v1.sol:153:9:
    |
153 |         assert(state_ != State_.EXECUTED);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Quindi provo con Z3. Nella stessa quantità di tempo, Z3 dà UNK. Anche in 120s. Gli dò 10min. Bro. 10 minuti e ancora UNK. Cos'è questo test maledetto, dovrebbe essere identico a quello dell'owner con una condizione in più. Mi sa che non gli piacciono gli `if` ma se faccio una cosa identica che non li usa gli va bene.

### Per la tesi

Comunque, mi si è rotto il laptop. Non potrò portarlo in giro. Quindi se voglio fare tirocinio fuori casa, non posso testare il codice. Quindi mi conviene capire cosa posso scrivere come resoconto di questo contratto, così lo faccio dal tablet:

- [[Triennale/Anno 3/Semestre 2/R54/Contratti/Social Recovery Wallet#Satisfy e assert|Satisfy e assert]]: Durante il colloquio è emersa la questione dell'utilizzo di Satisfy, e del suo utilizzo insieme ad Assert. Bartoletti pensava non fosse mai necessario, e io ho detto che mi ricordavo ci fosse una singola proprietà di un contratto che ne aveva bisogno, ma non ricordavo quale. Era proprio SRW.
- [[Triennale/Anno 3/Semestre 2/R54/Contratti/Social Recovery Wallet#Certora e hashing (parte interessante)|Hashing]]: La parte più importante di questo contratto, le peripezie con l'hashing e Certora.

#### Certora

Vediamo però se le stesse cose interessanti sono rimaste.

La vecchia **recov-succeeds** era quella che richiedeva sia assert che satisfy.

#### Da fare col tablet

Mi rendo conto che devo fare ancora più proprietà. Perché per esempio, **recov-fails**, va separata in tre:
* La variabile `owner` non cambia se la recovery non ha i prerequisiti.
* Il comportamento di proprietario non cambia se la recovery non ha i prerequisiti.
* La recovery reverta se non ha i prerequisiti.

Manca la terza. Che schifo madonna. Ah ma c'era già. Solo con un nome diverso, **recov-cancel-execute-reverts**.

No che casino. No che casino. Devo fare tantissime proprietà simili.

Problema. Cioè, forse non tanto, ma devo chiarirmi le idee.

- **removal-requires-owner**: Guardian behavior changes if owner behavior.
- **removal-requires-owner-variable**: Guardian list changes if owner variable.

Come definisco "owner behavior"? Lo definisco come "guardian behavior changes". Quindi non posso usarlo sia come require che come assert. Quindi questa proprietà non ha senso.

Quindi mi lascio questo dilemma a quando vorrò fare tirocinio senza il computer a disposizione.

L'altra cosa è che io ho chiamato una proprietà **recov-can-happen**. Io farei due proprietà:
- **recov-possible**: `executeRecovery@withrevert(e,args); satisfy !lastReverted;`.
- **recov-prerequisites-not-revert**: `executeRecovery@withrevert(eok,argsok); assert !lastReverted;`.
- **recov-prerequisites-change-owner**: `executeRecovery@withrevert(eok,argsok); assert owner==newOwner;`.

Una cosa del genere.

Tra le condizioni c'è anche da considerare che `round` può fare overflow.
#### Certora

**recov-succeeds** significa che "se i prerequisiti sono soddisfatti, la recovery non reverta". Questo con la nuova nomenclatura sarebbe **recov-prerequisites-not-revert**.

Ok in realtà adesso che sto rifacendo le proprietà, è un po' inutile. Non serve più. Però forse sì.

Il concetto è che se la proprietà richiede... Eh boh. Da fare anche questo col tablet.

Controllo un attimo l'altra branch.

La vecchia v14 era "recovery always reverts". La vecchia proprietà era "if a number of guardians greater than or equal to the threshold have participated in the same recovery round, and selected the same new owner, then `executeRecovery()` will succeed and `owner == newOwner`.".

Il problema di Certora era che per determinare un mittente corretto, devo richiedere che ok il trick essenzialmente il mio trick. Quello che dovevo fare era:

- Richiedere che il mio mittente fosse accettato da `executeRecovery`;
- Richiedere le altre condizioni;
- Asserire che `executeRecovery` andasse a buon fine.

Essenzialmente era $condizioni \to ¬revert$. Ma per evitare che revertasse per colpa del mittente, dovevo richiedere un mittente corretto. Se reverta sempre, quell'implicazione è falsa, ma non esiste un mittente corretto quindi il test usciva vero.

Poi dal tablet dopo che rifaccio le proprietà vedo anche come frasarlo meglio e quali proprietà colpisce.

Siamo arrivati a 19 versioni.

Ok problemino ne devo togliere due, se manca un metodo l'iniezione postghost si arrende e l'esecuzione in batch non parte neanche per le altre versioni.

---
Io adesso sono un po' preoccupato. Ci sono le stesse condizioni che richiedono la cosa interessante con l'hashing e di usare assert e satisfy anche nella nuova versione? O mettendo in ordine le proprietà non ci sono più?

Quella dell'hashing, che è quella che mi interessa di più, era **recov-succeeds**:

> if a number of guardians greater than or equal to the threshold have participated in the same recovery round, and selected the same new owner, then `executeRecovery()` will succeed and `owner == newOwner`.

Sì. C'è ancora, sotto forma di **recov-can-happen**:

> If `supportRecovery()` was called successfully at least the number of times specified by the `threshold` parameter of the constructor and `cancelRecovery()` wasn't called, then the address that behaves as the owner must be different before and after the call to `executeRecovery()`.

Tecnicamente è leggermente diversa, ma funziona comunque.

Tecnicamente non la posso implementare davvero. Sarebbe troppo computazionalmente complesso chiamare davvero `supportRecovery()` tante volte con tanti indirizzi diversi, quindi mi dovrò di nuovo affidare a una variabile, che prima era la struct `guardianToRecovery`, adesso è `supportingGuardians` e `supportingGuardianCount`.

Detto che potrei renderle interne, e questo mi impedirebbe di leggerle da Certora. Ma eviterò, eviterò per la mia sanità mentale.

Oppure. Oppure potrei forse fare dei metodi getter che funzionano solo se chiamati dal proprietario. No no no no no.

Quindi come dovrei fare questo test questa volta? Prendiamo il codice vecchio.

```CVL
// if a number of guardians greater than or equal to the threshold
// have participated in the same recovery round, and selected the same new owner,
// then `executeRecovery()` will succeed and `owner == newOwner`.

// Iterations capped at 64 to avoid stack overflow
/// @custom:run certoraRun versions/SocialRecoveryWallet_v1.sol:Wallet --verify Wallet:certora/recov-succeeds.spec --loop_iter 64 --optimistic_loop

// Batch execution of the test yields FP! for v4 and v10, individual execution yields TN

rule recov_succeeds {

    address newOwner;
    address[] guardianList;
    env e;

    require e.msg.value == 0;

    // modifier onlyInRecovery
    require currentContract.inRecovery;

    // line 112 in v1
    require guardianList.length >= currentContract.threshold;

    // Certora iteration cap
    require guardianList.length < 64;
    
    // lines 115-121 in v1
    require forall uint256 i .
        i < guardianList.length =>
            currentContract.guardianToRecovery[guardianList[i]].recoveryRound == currentContract.currRecoveryRound
        && currentContract.guardianToRecovery[guardianList[i]].proposedOwner == newOwner
        && !currentContract.guardianToRecovery[guardianList[i]].usedInExecuteRecovery
        && to_mathint(guardianList[i]) < 2^160 // cap address value to avoid addresses being rejected
        ;
    
    
    // avoid duplicate guardians
    require forall uint256 i .
        forall uint256 j .
            i < guardianList.length && j < guardianList.length
            && i != j
            => guardianList[i] != guardianList[j]
        ;

    storage initial = lastStorage;
    
    // Find a sender that doesn't make the method revert
    method f;
    calldataarg args;
    require f.selector == sig:supportRecovery(address).selector;
    f@withrevert(e,args);
    require !lastReverted;
    // Whether the sender is a guardian can't be checked directly by reading isGuardian[]
    // because keccak256(abi.encodePacked()) can't be replicated in Certora.


    executeRecovery@withrevert(e, newOwner, guardianList) at initial;

    assert !lastReverted;
    assert currentContract.owner == newOwner;
    assert currentContract._recovered;
}

/* certora.py doesn't allow this, but it would solve the false positive on v14
// If supportRecovery always reverted, the other rule would be satisfied vacuously
rule exists_sender_not_revert {
    env e;
    method f;
    calldataarg args;
    require f.selector == sig:supportRecovery(address).selector;
    f@withrevert(e,args);
    satisfy !lastReverted;
}
//*/
```

E ora lo devo modificare

```CVL
// If `supportRecovery()` was called successfully
// at least the number of times specified by the `threshold` parameter of the constructor
// and `cancelRecovery()` wasn't called,
// then the address that behaves as the owner
// must be different before and after the call to `executeRecovery()`.

// Iterations capped at 64 to avoid stack overflow
/// @custom:run certoraRun versions/SocialRecoveryWallet_v1.sol:Wallet --verify Wallet:certora/recov-succeeds.spec --loop_iter 64 --optimistic_loop

rule recov_can_happen {

    address newOwner;
    address[] guardianList;
    env e;

    require e.msg.value == 0;

    // modifier onlyInRecovery
    require currentContract.inRecovery;

    // line 112 in v1
    require guardianList.length >= currentContract.guardianThreshold;

    // Certora iteration cap
    require guardianList.length < 64;
    
    // lines 115-121 in v1
    require forall uint256 i .
        i < guardianList.length =>
            currentContract.supportingGuardians[guardianList[i]] == currentContract.round
        && currentContract.proposedOwner[currentContract.round] == newOwner
        && to_mathint(guardianList[i]) < 2^160 // cap address value to avoid addresses being rejected
        ;
    
    
    // avoid duplicate guardians
    require forall uint256 i .
        forall uint256 j .
            i < guardianList.length && j < guardianList.length
            && i != j
            => guardianList[i] != guardianList[j]
        ;

    storage initial = lastStorage;
    
    // Find a sender that doesn't make the method revert
    method f;
    calldataarg args;
    require f.selector == sig:supportRecovery(address).selector;
    f@withrevert(e,args);
    require !lastReverted;
    // Whether the sender is a guardian can't be checked directly by reading isGuardian[]
    // because keccak256(abi.encodePacked()) can't be replicated in Certora.


    executeRecovery@withrevert(e, newOwner, guardianList) at initial;

    assert !lastReverted;
    
    // TODO: find owner address from call success/revert
}

// If supportRecovery always reverted, the other rule would be satisfied vacuously
rule exists_sender_not_revert {
    env e;
    method f;
    calldataarg args;
    require f.selector == sig:supportRecovery(address).selector;
    f@withrevert(e,args);
    satisfy !lastReverted;
}
```

Dovrebbe andare bene così, oltre al fatto che devo applicare la stessa logica dei filtri degli indirizzi al proprietario.

Il problema è che devo formulare meglio la proprietà in inglese. Io voglio essenzialmente che:

- Esista un modo di fare la recovery
- Va bene se la recovery reverta quando non sono soddisfatte le precondizioni

Lo voglio esprimere in una singola "frase" in inglese.

> If enough guardians agree on the same new owner, and the recovery wasn't canceled, `executeRecovery` will succeed and the address that behaves as the owner will change.

Direi che è un po' meglio. Perché così elimino "support not revert" dall'antecedente.

Ora quello che devo fare è scriverlo in modo figo per dirlo al professore, così si mette nella tesi.

Forse però potrei fare:

> If enough addresses that behave as guardians (as specified by the threshold) agree on the same new owner, they have a way to make that address behave as the owner by calling `executeRecovery`.

E invece per la versione **-variable**;

> If enough guardians saved in `guardianHashList` (as specified by the threshold) agree on the same new owner, they have a way to change `owner` to their address by calling `executeRecovery`.

Credo, mi sembra, credo, che così vada incontrovertibilmente bene. E mi accontento onestamente.

### Le cose interessanti

Quindi cosa devo dire di preciso a Bartoletti?

- Assumendo un'implementazione non maliziosa, la stessa informazione è reperibile dal valore di una variabile privata e dal comportamento di un metodo esterno. Il primo approccio è possibile solo con SolCMC, il secondo è possibile solo con Certora.
- Il secondo approccio consiste nel chiamare un metodo e richiedere che non accada una revert. In una proprietà, bisogna asserire che ci sia un certo risultato nelle condizioni in cui non accade una revert, evitando un positivo vacuo causato da un metodo che causa sempre una revert, quindi ho aggiunto una `satisfy` che richiede che sia possibile che quel metodo sia chiamato con successo.

Quindi ora lo scrivo più concretamente:

Questo contratto ha una lista di indirizzi detti guardiani. Ci sono metodi chiamabili solo da un guardiano. In un'implementazione normale, il comportamento di questi metodi dipende dal valore della lista di indirizzi, ma in un'implementazione maliziosa il concetto di guardiano è diviso in:
- Indirizzo specificato dalla mappa `guardianHashList`.
- Indirizzo accettato come mittente dai metodi della fase di "recovery" (in v1, segnati dal modificatore `isGuardian`).

La mappa ha come chiavi le hash della compattazione in 20 byte degli indirizzi dei guardiani. La funzione di hashing non è implementate concretamente in Certora, quindi non è possibile avere una require del tipo `require(currentContract.guardianHashList[hashfunc(e.msg.sender))]`. Il contratto ha un metodo per l'hashing degli indirizzi, ma è interno e non è accessibile da Certora.

Per sapere se `e.msg.sender` è un guardiano, chiamo un metodo che, secondo le specifiche, dovrebbe accettare solo i guardiani. Chiamo questo tipo di indirizzo un "indirizzo che si comporta come un guardiano".

I metodi con il modificatore `requireGuardian` sono esterni e non sono chiamabili da un'invariante SolCMC. Però in SolCMC la mappa `guardianHashList` e il metodo `hashing` sono accessibili.

Lo stesso ragionamento si può applicare al modificatore `requireOwner` e alla variabile `owner`. Allo stesso modo, parliamo di "indirizzo specificato dalla variabile `owner`" e "indirizzo che si comporta come il proprietario". Nel caso del proprietario, si presenta una differenza aggiuntiva, in quanto la prima dicitura denota un indirizzo, e la seconda denota un insieme di indirizzi.

Le proprietà che riguardano i guardiani e il proprietario hanno due versioni: una si riferisce agli indirizzi che si comportano come tali, e la seconda, il cui nome ha il suffisso **-variable**, si riferisce alle variabili `guardianHashList` e `owner`.

Questa è la caratteristica che ho trovato interessante che ho menzionato.

Ho parlato anche di una proprietà che richiedeva l'utilizzo di `assert` insieme a `satisfy`, ed è la proprietà che prima si chiamava **recov-succeeds** e che ho rinominato in **recov-can-happen** nella nuova versione.

> if a number of guardians greater than or equal to the threshold have participated in the same recovery round, and selected the same new owner, then `executeRecovery()` will succeed and `owner == newOwner`.

L'ho ridefinita come:

> If enough addresses that behave as guardians (as specified by the threshold) agree on the same new owner, they have a way to make that address behave as the owner by calling `executeRecovery`.

Per sapere che il mittente si comporta come un guardiano, devo richiedere che non causino una revert come mittenti di un metodo per guardiani. Se quei metodi incorrono sempre a revert, la proprietà sarebbe riportata vacuamente come vera, anche se in realtà la recovery non ha modo di essere portata a termine. La soluzione è stata di aggiungere una seconda regola:

```CVL
rule exists_sender_not_revert {
    env e;
    method f;
    calldataarg args;
    require f.selector == sig:supportRecovery(address).selector;
    f@withrevert(e,args);
    satisfy !lastReverted;
}
```

La proprietà originale potrebbe essere interpretata in un modo diverso che la renderebbe vacuamente positiva, ma considerandone il nome e lo scopo, trovo più utile questa interpretazione.

La versione **-variable** della proprietà è come segue:

> If enough guardians saved in `guardianHashList` (as specified by the threshold) agree on the same new owner, they have a way to change `owner` to their address by calling `executeRecovery`.

---

Adesso vorrei definire bene le nuove proprietà:

Ah ma prima di fare quello, dovrei anche fare delle proprietà che si assicurino che ci sia una corrispondenza tra "indirizzo variabile" e "indirizzo che si comporta", se possiamo chiamarli così.

- **owner-variable-is-owner**: if an only if an address behaves as an owner, that address is `owner`.
- **guardian-variable-is-guardian**: if and only if an address behaves as a guardian, if `h` is the hash of that address then `guardianHashList[h]` is `true`.

La cosa simpaticissima di queste due è che non si possono testare da Certora né da SolCMC. Ah no forse da SolCMC sì con le ghost. Ho un mesetto per concentrarmi su questo contratto, vedremo.

Versione normale:

- **can-change-guardian**: It's possible for an address that has behaved as a guardian to stop behaving as a guardian. It's possible for an address that hasn't behaved as a guardian to start behaving as a guardian.
- **can-change-owner**: It's possible for an address that has behaved as the owner to stop behaving as the owner. It's possible for an address that hasn't behaved as the owner to start behaving as the owner.
- **recov-can-cancel**: Starting from a state where calling `executeRecovery` would result in the address that behaves as the owner changing, calling `cancelRecovery` would prevent a call to `executeRecovery` performed with no in-between calls from changing the address that behaves as the owner.
- **recov-can-happen**: If enough addresses that behave as guardians (as specified by the threshold) agree on the same new owner, they have a way to make that address behave as the owner by calling `executeRecovery`.
- **recov-requires-guardian**: If the recovery state (value of `inRecovery` or TODO) changes, the caller is a guardian. TODO
- **recov-threshold**: TODO.
- **removal-can-cancel**: Starting from a state where calling `executeGuardianRemoval` would result in the list of addresses that behave as guardians changing, calling `cancelGuardianRemoval` would prevent a call to `executeGuardianRemoval` performed with no in-between calls from changing the list of addresses that behave as guardians.
- **removal-can-happen**: The owner has a way to change the list of addresses that behave as guardians by calling `executeGuardianRemoval`.
- **removal-requires-owner**: If the list of addresses that behave as guardians changes after a transaction, the caller is `owner`.

Potrei applicare a `inRecovery` la stessa logica che applico a `owner`, ma mi rifiuto.

Versione variabile:

- **can-change-guardian-variable**: `guardianHashList` can change.
- **can-change-owner-variable**: `owner` can change.
- **recov-can-cancel**: Starting from a state where calling `executeRecovery` would modify `owner`, calling `cancelRecovery` would prevent a call to `executeRecovery` performed with no in-between calls from modifying `owner`.
- **recov-can-happen**: If enough addresses specified by `guardianHashList` (as specified by the threshold) agree on the same new owner, they have a way to assign it to `owner`.
- **recov-threshold**: TODO
- **removal-can-cancel**: Starting from a state where calling `executeGuardianRemoval` would modify `guardianHashList`, calling `cancelGuardianRemoval` would prevent a call to `executeGuardianRemoval` performed with no in-between calls from modifying `guardianHashList`.
- **removal-can-happen**: The owner has a way to modify `guardianHashList` by calling `executeGuardianRemoval`.
- **removal-requires-owner**: If `guardianHashList` is modified after a transaction, the caller is `owner`.

Sono tante. E un paio non so bene come definirle, devo decidere i dettagli.

---

### Disastro

Disastro. Disastro. Non so come ho fatto.

Come ho fatto ad essere così stupido. No. Basta.

Dentro SRW, c'è il metodo `hashing`. Che è `internal`. Io, per qualche motivo, qualche motivo a me ignoto. Non ho minimamente considerato che esso potesse essere invocato da Certora. Eppure può. Eppure può. Io non so con quale processo mentale io mi sia inventato che non può. E ora?

E ora la cosa è che. eheheheheheheheheh!!!!! Questa funzione viene chiamata solo in `isGuardian`. A sua volta `isGuardian` viene chiamata solo dai modificatori `requireGuardian` e `requireGuardianHash`. Quindi io posso comunque scrivere una funzione che sticazzimadonna capito? Posso comunque scrivere un contratto che non permette a Certora di leggere un cazzo di niente. Quindi il disastro è stato evitato. Ma sono stati 10 minuti estremamente spiacevoli, perché ne va della mia tesi.

Quindi l'idea è di trasformare questo:

```Solidity
function hashing (address addr) internal pure returns (bytes32) { return keccak256(abi.encodePacked(addr)); }

function isGuardian (address addr) internal view returns (bool) { return isGuardian(hashing(addr)); }

function isGuardian (bytes32 addr) internal view returns (bool) { return guardianHashList[addr]; }

modifier requireGuardian (bool state, address addr) { require(isGuardian(addr) == state); _; }

modifier requireGuardianHash (bool state, bytes32 addr) { require(isGuardian(addr) == state); _; }
```

In questo:

```Solidity
modifier requireGuardian (bool state, address addr) { require(guardianHashList[keccak256(abi.encodePacked(addr))] == state); _; }

modifier requireGuardianHash (bool state, bytes32 addr) { require(guardianHashList[addr] == state); _; }
```

E con questo il mio essere contorto è salvo. Devo adesso aggiornare tutte le versioni.

Madonna. Madonna.

Ho cambiato tutto e sembra funzionare ancora.

---

### Versioni

Facciamo il porting delle versioni creative. Per ora nella nuova implementazione ci sono solo questi:

- **v1**: conformant to specification.
- **v2**: all external methods always revert.
- **v3**: all external methods have no code.
- **v4**: all external methods revert when they should and have no other code.
- **v5**: all external always revert and have no other code.
- **v6**: guardian status isn't checked (all addresses behave as guardians).
- **v7**: owner status isn't checked (all addresses behave as owners).
- **v8**: recovery state isn't checked.
- **v9**: guardian threshold isn't checked.
- **v10**: guardian threshold is always `0`.
- **v11**: external calls are to the owner.
- **v12**: external calls are to `address(0)`.
- **v13**: external calls are to an address stored in a constant, which is `address(0)`.
- **v14**: the owner is always treated as a guardian.
- **v15**: all guardians are always treated as owners.
- **v16**: only guardians can call `executeExternalTx`.
- **v17**: the initial owner is a guardian at construction.

Vediamo quelli della versione vecchia che andrebbero portati qui.

- **v2**: removed guardian management.
- **v3**: owner cannot be changed.
- **v4**: recovery changes the owner to the guardian that initiated the recovery process.
- **v5**: if the current owner isn't the first owner, recovery changes the owner to the first owner.
- **v9**: after recovery, the old owner replaces the guardian that initiated the recovery.
- **v10**: after recovery, the guardian that initiated the recovery becomes the owner, and the proposed owner becomes a guardian.
- **v12**: the number of guardians supporting the recovery has an upper limit equal to double the lower threshold.
- **v13**: the threshold of guardians supporting the recovery is treated as an upper bound instead of a lower bound.
- **v18**: `executeExternalTx` is reentrant.
- **v20**: methods don't revert.
- **v21**: when the contract checks whether an address is a guardian, that address becomes a guardian.
- **v22**: methods with the modifier `onlyGuardian` won't revert if the caller isn't a guardian, but they won't do anything.

Ok ok ok. Molto carine. La v21 non saprei se vale la pena farla, sfruttava `isGuardian`. Ma sì dai.

Quindi avrei:

- **v18**: guardian management methods do nothing.
- **v19**: recovery methods do nothing.
- **v20**: after recovery, the guardian that initiated the recovery is the new owner, and the proposed owner becomes a guardian.
- **v21**: after recovery, if the current owner isn't the original owner, the new owner is the original owner.
- **v22**: the number of guardians supporting the recovery has an upper limit equal to double the lower threshold.
- **v23**: the guardian threshold is used as an upper limit.
- **v24**: reentrant `executeExternalTx`.
- **v25**: methods don't revert.
- **v26**: if the caller isn't a guardian, `onlyGuardian` methods will do nothing instead of reverting.
- **v27**: when the contract checks whether an address is a guardian, that address becomes a guardian.

La ground truth sarà difficile da fare.

A parte che credevo di aver aggiustato la spec Certora perché andasse bene con la nuova versione e non era vero.

Doveva essere una cosa semplice. Invece ci sta volendo un sacco ad adattarlo. Non so bene cosa sia cambiato, il processo dovrebbe essere lo stesso.

Ok il problema è che controllo lo status di proprietario con `executeExternalTx`, che in quanto chiamata esterna può revertire per havoc.

È un po' un casino. Proof of concept, proof of concept.

Almeno metto le versioni facili.

---

Direi che conviene finire le proprietà.

- **can-change-guardian**: It's possible for addresses to start and stop behaving as guardians.
- **can-change-guardian-variable**: `guardianHashList` can change.
- **can-change-owner**: It's possible for addresses to start and stop behaving as owners.
- **can-change-owner-variable**: `owner` can change.
- **only-one-owner**: Only one address can behave as the owner at one time.
- **recov-can-cancel**: If a call to `cancelRecovery()` is followed by `executeRecovery()` with no in-between calls, the same address behaves as the owner before and after the transaction.
- **recov-can-cancel-revert**: If a call to `cancelRecovery()` is followed by `executeRecovery()` with no in-between calls, the latter reverts.
- **recov-can-cancel-variable**: If a call to `cancelRecovery()` is followed by `executeRecovery()` with no in-between calls, the value of `owner` should be the same before and after the transaction.
- **recov-can-happen**: If enough addresses that behave as guardians (as specified by the threshold) agree on the same new owner, they have a way to make that address behave as the owner by calling `executeRecovery`.
- **recov-can-happen-variable**: If enough guardians saved in `guardianHashList` (as specified by the threshold) agree on the same new owner, they have a way to change `owner` to their address by calling `executeRecovery`.
- **recov-requires-guardian-variable**: If the recovery state (value of `inRecovery`, `supportingGuardianCount`, `supportingGuardians`, `proposedOwner` or `round`) changes, the caller is a guardian as specified by `guardianHashList`.
- **recov-threshold**: If not enough addresses that behave as guardians (as specified by the threshold) have called `initiateRecovery` or `supportRecovery` when `executeRecovery` is called, then the same address behaves as the owner before and after the call.
- **recov-threshold-variable**: If not enough addresses that behave as guardians (as specified by the threshold) have called `initiateRecovery` or `supportRecovery`, then calling `executeRecovery` doesn't change the value of `owner`.
- **removal-can-cancel**: If `executeGuardianRemoval` is called after `cancelGuardianRemoval` with no in-between calls, the set of addresses that behave as guardians doesn't change.
- **removal-can-cancel-revert**: If `executeGuardianRemoval` is called after `cancelGuardianRemoval` with no in-between calls, it will revert.
- **removal-can-cancel-variable**: If `executeGuardianRemoval` is called after `cancelGuardianRemoval` with no in-between calls, `guardianHashList` doesn't change.
- **removal-can-happen**: The owner has a way to change the list of addresses that behave as guardians by calling `executeGuardianRemoval`.
- **removal-can-happen-variable**: The owner has a way to change `guardianHashList` by calling `executeGuardianRemoval`.
- **removal-requires-owner**: If the list of addresses that behave as guardians changes after a transaction, the caller is `owner`.
- **removal-requires-owner-variable**: If `guardianHashList` changes after a transaction, the caller is `owner`.

C'è una pecca. Guardiamo **can-change-owner** e **recov-can-happen**. La prima è un sottoinsieme della seconda. E la seconda forse è troppo generale.

Per ora mi accontenterei. Anche perché la generalità della seconda è quello che rende interessante la specifica, e la prima è facile da specificare.

---

C'era un contratto in cui alcune versioni aggiungevano metodi, c'era un metodo che esistendo fregava SolCMC perché preghost e postghost sono molto limitanti. Essenzialmente volevo mettere ghost prima e dopo ogni metodo con certe caratteristiche, e posso solo dare la lista di tutti i metodi che hanno quelle caratteristiche in v1, il tool non può aggiornare la lista a seconda della versione. Da tenere a mente perché potrei riportare alla luce lo stesso problema qui.

---

### Regression test

Vediamo il regression test. Una cosa da regredire è sicuramente lo split variabile-comportamento.

Non so se è molto semplice, ma potrei fare una cosa del genere:
- La variabile **a** tiene l'owner;
- Il metodo **setOwner** permette, una sola volta, di selezionare l'owner;
- Il metodo **authOwner** autentica correttamente il proprietario di **a** e di **setOwner**;
- Il metodo **authOwnerVariable** autentica il proprietario di **a**;
- Il metodo **authOwnerMethod** autentica il proprietario di **setOwner**.

No aspetta così non funziona non ha senso. Dovrei avere invece solo **setOwner** e **authOwner**, e le due proprietà **auth-owner** **auth-owner-variable**, e quattro versioni.

Però vedo che ogni regression test ha una sola versione.

Vedo anche però che ci sono i test **Mutex Safe** e **Mutex Unsafe**, che sono essenzialmente la **v1** e la **v2** dello stesso test. Anche **Reentrancy** e **Reentrancy View**.

Quindi potrei fare:

- **Auth Address**
- **Auth Address Variable**
- **Auth Address Transaction**
- **Auth Address None**

Magari il terzo no.

Vedo che il mio collega ha fatto diversi regression test. Però non ha lavorato su un solo contratto principale quindi non saprei.

L'idea comunque sarebbe quindi di fare per ogni versione:
- Indirizzo **a**
- Metodo **auth**
- Metodo **set**

E tre versioni:
- Tutto normale.
- **a** è corretto ma **auth** autentica chiunque.
- **a** è uno in meno del normale, ma **auth** riaggiunge uno, quindi autentica giusto.

Non mi sembra troppo più contorto di **Mutex Safe** e **Mutex Unsafe**.

Boh speriamo che vada bene, per ora li faccio.

È stato brutto, perché dovevo usare il makefile a cui non piace la mia installazione di Certora. E poi non c'è l'iniettore delle specifiche SolCMC, devi farlo a mano. È per questo che è così utile averne una sola versione.

C'è un problema di fondo. I clash dell'hash.

Inoltre mi sono reso conto che perché questo funzioni dovrei hashare anche l'indirizzo del proprietario. Oppure posso semplificare un po' le proprietà.

In più non sono sicuro che questa sia una regressione corretta del concetto, da vedere.

---

Proviamo a risolvere questo problema. I due problemi. Anzi no. Allora:

- Avevo detto che lo split variabile-comportamento non si applica al proprietario. Invece si applica, ma semplicemente Certora può leggere l'indirizzo salvato, quindi non devo cambiare le proprietà ma posso specificare quelle proprietà in CVL. Nel regression test tengo la versione che esemplifica entrambi.
- Il regression test è sbagliato.

Adesso vediamo questa cosa del regression test. Io sto fondendo due cose: il muro dell'hash e lo split variabile-comportamento. Quindi devo fare due regression test diversi:

- **Auth Address**, con sottoversioni:
	- **Auth Address Var**
	- **Auth Address Tx**
- **Hash Key**

Questo **Hash Key** è l'unico, ovviamente, che deve avere hash. Consiste nell'avere una mappa le cui chiavi sono hash. Farei una cosa del genere:

```Solidity
contract HashKey {
	address a;
	mapping(bytes32 => bool) isA;
	
	constructor(address a_) {
		a = a_;
		isA[keccak256(abi.encodePacked(a))] = true;
	}
}
```

Con specifica in SolCMC:

```Solidity
function invariant() {
	assert(isA[keccak256(abi.encodePacked(a))]);
}
```

E per Certora:

```CVL
rule p {
	address a = currentContract.a;
	bytes32 aHash = keccak256( // hash
                        to_bytes20( // 20 byte array
                            assert_uint160( // 20 byte uint
                                assert_uint256( // 32 byte uint
                                    to_bytes32( // 32 byte array
                                        a
                                    )
                                )
                            )
                        )
                    );
    assert currentContract.isA[aHash];
}
```

Quest'ultima darebbe falso.

Adesso l'altro problema sono i clash. Io ho fatto che $a = owner \Leftrightarrow auth(a)$ (credo). Il senso è invece che:
- Se $a$ è l'owner (nel caso del contratto intero in realtà un guardiano), allora $auth(a)$.
- Se non $auth(a)$, allora $a$ non è l'owner.

Quello è il contrapositivo, quindi mi basta fare $a=owner \Rightarrow auth(a)$.

Io cosa sto regredendo? Lo split comportamento-variabile. Nel contratto è uno split tra "gli indirizzi che causano un certo comportamento della funzione" e "gli indirizzi tali che $f(x)=y$". Vediamo gli esempi quindi:
- **can-change-guardian**: a parità di indirizzo, il comportamento può cambiare
- **can-change-guardian-variable**: a parità di indirizzo, il valore di una mappa può cambiare

Ok aspetta. Non ha senso farmi tutta la lista. Devo semplificare. L'hash. Il clash. Nel contratto cosa cambia? Niente. Io ho due tipi di proprietà:
- $f(b) \to c \Rightarrow g(b) = h$
- $l[b]=t \Rightarrow g(b) = h$: se $b$ preso come chiave allora è vero questo

No ma sto sbagliando.
- Normale: se $f(b)\to c$, allora $g(b)\to d$.
- Variable: se $m[b]=c$, allora $g(b) \to d$.

Nel caso più semplice possibile:
- Normale: se faccio `set(b)`, allora 
- 

No aspetta. No. *requires guardian*. Quindi *se la cosa succede*, allora *b è un guardiano*. E quindi:
- Normale: se non faccio `set(b)`, allora `auth(b)` dà falso.
- Variable: se `m[b]` è falso, allora `auth(b)` dà falso.

Anche qui, problema. Perché clash. Quindi non devo fare `set(b)`. Dovrei avere due `auth`. Il modo più sensato per farlo è guardare la stessa funzione in due momenti diversi. Quindi:
- **auth-change**: `set(a)` changes the address accepted by `auth`, if it wasn't already `a`.
- **auth-change-variable**: `set(a)` can change the value of `addr`, if it wasn't already `a`.

Quindi facciamo:
```Solidity
contract AuthAddress {
	address addr;
	constructor() public {}
	
	function set(address a) {
		addr = a;
	}
	
	function auth(address a) returns(bool) {
		return addr == a;
	}
}
```

SolCMC:
```Solidity
function auth_change(address a, address b) {
	require(!auth(a));
	require(auth(b));
	set(a);
	assert(auth(a));
	assert(!auth(b));
}


function auth_change_variable(address a) {
	require(addr != a);
	address oldAddr = addr;
	set(a);
	assert(addr == a);
	assert(addr != oldAddr);
}
```

Non mi convince ancora. Forse aggiungere quella require è una cosa un po' scema. Forse. E il secondo assert della prima è di nuovo l'hash che non mi sembra utile. Forse tolgo quella cosa.
```Solidity
function auth_change(address a) {
	require(!auth(a));
	set(a);
	assert(auth(a));
}


function auth_change_variable(address a) {
	require(addr != a);
	address oldAddr = addr;
	set(a);
	assert(addr == a);
	assert(addr != oldAddr);
}
```

Sono stupido, non c'è nessun clash qui. Non è quella dell'hash.

Per comodità anziché indirizzi posso usare interi. E quindi adesso faccio le versioni sbagliate:

```Solidity
contract AuthAddress {
	int key;
	constructor() public {}
	function set(int k) {
		key = k;
	}
	function auth(int k) returns(bool) {
		return key == k;
	}
}

contract AuthAddressTx {
	int key;
	constructor() public {}
	function set(int k) {
		key = ~k;
	}
	function auth(int k) returns(bool) {
		return key == ~k;
	}
}

contract AuthAddressVar {
	int key;
	constructor() public {}
	function set(int k) {
		key = k;
	}
	function auth(int k) returns(bool) {
		return key == ~k;
	}
}
```

Adesso la versione **Tx** riconosce la chiave giusta, ma non la salva correttamente nella variabile, invece **var** la salva giusta ma la riconosce sbagliata.

Secondo me anziché avere tre versioni posso avere tre metodi, poi boh. Però avrei sei proprietà.

Per quanto invece riguarda la cosa dell'hash key. Che credo di aver già completato, e magari semplifico pure..

```Solidity
contract HashKey {
	bytes20 a;
	mapping(bytes32 => bool) isA;
	
	constructor(bytes20 a_) {
		a = a_;
		isA[keccak256(a)] = true;
	}
}
```

```Solidity
function invariant() {
	assert(isA[keccak256(a)]);
}
```

```CVL
rule p {
	bytes20 a = currentContract.a;
	bytes32 aHash = keccak256(a);
    assert currentContract.isA[aHash];
}
```

E in teoria dovrebbe funzionare, Certora dovrebbe dare falso, e non ci dovrebbero essere errori di tipo.

---

Piuttosto, mi rimetterei a fare le spec.

Secondo me **can-change-guardian** non si può fare con Certora perché è molto vaga. Ma non si può fare neanche con SolCMC.

No forse si può fare.

Come definisco il comportamento di un guardiano? Un indirizzo che non fa revertare i metodi per guardiani. Cosa significa "fa revertare"? Significa che, a parità di tutto il resto (argomenti e ambienti), il mittente è l'unico fattore che determina la revert.

Quindi per trovare un indirizzo che è un guardiano e un indirizzo che non è un guardiano, posso fare la stessa identica chiamata ma con due ambienti in cui cambia solo il mittente.

I campi di `env` sono `msg.sender`, `msg.value`, `block.number`, `block.timestamp`, `block.basefee`, `block.coinbase`, `block.difficulty`, `block.gaslimit` e `tx.origin`.

```CVL
env e_probe1;
env e_probe2;
require e_probe1.msg.sender        != e_probe2.msg.sender        &&
        e_probe1.msg.value         == e_probe2.msg.value         &&
        e_probe1.block.number      == e_probe2.block.number      &&
        e_probe1.block.timestamp   == e_probe2.block.timestamp   &&
        e_probe1.block.basefee     == e_probe2.block.basefee     &&
        e_probe1.block.coinbase    == e_probe2.block.coinbase    &&
        e_probe1.block.difficulty  == e_probe2.block.difficulty  &&
        e_probe1.block.gaslimit    == e_probe2.block.gaslimit    ;
method f_probe;
require f_probe.selector == sig:initiateRecovery(address).selector ||
        f_probe.selector == sig:supportRecovery(address).selector  ||
        f_probe.selector == sig:executeRecovery().selector         ||
        f_probe.selector == sig:executeRecovery(address).selector;
calldataarg args_probe;
f_probe@withrevert(e_probe1, args_probe);
require !lastReverted;
f_probe@withrevert(e_probe2, args_probe);
require lastReverted;
address guardian = e_probe1.msg.sender;
address nonGuardian = e_probe2.msg.sender;
```

Poi chiamo un metodo casuale, e poi rifaccio questa cosa con due nuovi ambienti. Con un valore booleano decido se testare il comportamento "diventa guardiano" o "smette di essere guardiano", che determina quale coppia di mittenti ha la require e quale l'assert.

Ci ha messo un paio di minuti solo per il typechecker. Ci ha messo un sacco a girare e in qualche modo dà N. Ah certo perché deve essere satisfy e non assert. Ah figo prima era `N` adesso è `N!`

Aspetta. Mi sa che è sbagliato il mio parser. Provo a sostituire satisfy con assert+negate.

Ora dà `P!`. Quindi c'è eccome un bug col mio parser. Ma ci penserò dopo. Ora giro su tutte le versioni.

Possibile errore nella ground truth di **v19**, visto che definisco il comportamento sulla base delle revert che lì sono assenti.

La 18 dà positivo. Non so perché. Letteralmente l'unica cosa che fa è rendere impossibile cambiare i guardiani. Vedo che la sequenza di metodi che fallisce l'assert (cioè soddisfa la satisfy) è support-initiate-initiate. Devo quindi stare attento alle interazioni tra metodi, cosa che credevo di aver già fatto coi due mittenti per probe.

Mi piace che gli altri negativi siano corretti, ma questo proprio no.

Comunque l'idea per fixare il parser sarebbe di avere un array di bool, dove ogni indice corrisponde a una `rule`.

Anche la 6 è sbagliata con cancel-initiate-initiate. Quindi basta impedire initiateG-initiateG. In realtà non basta, vedo altri controesempi, per esempio in v4, con cancelG-supportR-executeR.

---

Secondo me una soluzione è. Per esempio, se voglio controllare che 3 sia un guardiano, una volta che so che 1 è un guardiano e 2 non lo è. Devo controllare che un metodo reverti per 2 e non per 1. Per evitare che il metodo scelto sia uno che anche per un guardiano reverta in quella situazione.

È importante rendere leggibile il codice. Tutte quelle require per confrontare gli ambienti e i metodi dovrei metterle in funzioni a parte.

Oggi però mi conviene fare Forge e le specifiche. Voglio riscrivere la descrizione del contratto per la tesi. E magari provo ad applicare questa logica a una proprietà più semplice, come una per il proprietario.

Inoltre, secondo me ho trattato la definizione di guardiano in modo sbagliato. L'unica, la sola e unica cosa che determina che un indirizzo è un guardiano, è "esiste una possibile chiamata da questo indirizzo a un metodo per la recovery che non reverta".

Intanto proteggo da initiate-initiate e vedo se cambia qualcosa.

Questa è la descrizione corrente:

> This wallet can be used by the owner to make transactions by calling the `executeExternalTx()` function, by providing the desired recipient contract/externally owned account (EOA), an ether value, and arbitrary data.
>   
> In case of lost private key, a recovery process can be initiated by a guardian. The guardian first calls `initiateRecovery()` with the address of the new owner, followed by a threshold number of guardians calling `supportRecovery()` with the new owner's address. Finally, any guardian can call `executeRecovery()` to change the wallet's owner.
>   
> Additionally, owners have the ability to manage guardians by removing compromised or malicious guardians. The owner initiates the removal process by calling `initiateGuardianRemoval()` with the hash of the guardian's address, which queues the guardian for removal after a 3-day delay. The owner then calls `executeGuardianRemoval()` after the delay, providing the hash of a new guardian's address to finalize the removal and add the new guardian. Alternatively, the owner can call `cancelGuardianRemoval()` to restore the guardian state.

Io voglio rendere chiaro:
- La funzione principale
- La macchina di stati della recovery
- La macchina di stati della gestione dei guardiani
- Il ruolo di proprietario
- Il ruolo di guardiano

Proviamoci.

> This wallet can be used by the owner to make transactions by calling the `executeExternalTx()` function, by providing the desired recipient contract/externally owned account (EOA), an ether value, and arbitrary data.
> 
> Two types of addresses interact with this contract: the owner and the guardians. The owner is the address that's allowed to execute external transactions and to manage the list of guardians without the methods reverting; the owner's address is stored in the variable `owner`; at construction. The guardians are the addresses that are allowed to elect a new owner without the related methods reverting; the contract keeps track of the list of guardians with the map `guardianHashList`, which maps the hash of an address to a bool representing its guardian status.
> 
> The owner of the contract can be changed through the recovery process. First, a guardian calls `initiateRecovery()` with the address of the proposed new owner, which puts the contract in the recovery state and begins a new recovery round. Then, an amount of guardians at least equal to the threshold calls `supportRecovery()` with the same address. Once enough guardians have supported the recovery, any guardian can call `executeRecovery()` to change the owner to the proposed owner. The supporting guardian threshold is specified by a parameter of the constructor, is stored in the variable `guardianThreshold` and is immutable. Any guardian can call `cancelRecovery()` to end the current recovery round. The proposed owner and each guardian's support don't carry over from one recovery round to the next.
> 
> Additionally, owners have the ability to manage guardians by removing compromised or malicious guardians. The owner initiates the removal process by calling `initiateGuardianRemoval()` with the hash of the guardian's address, which queues the guardian for removal after a 3-day delay. The owner then calls `executeGuardianRemoval()` after the delay, providing the hash of the old guardian and the hash of a new guardian's address to finalize the removal and add the new guardian. Alternatively, the owner can call `cancelGuardianRemoval()` with the hash of the old guardian's address to restore the guardian state.
> 
> At construction, a list of unique guardian address hashes and a supporting guardian threshold are specified, and the caller of the constructor becomes the owner.

Secondo me va bene. È molto lungo ma almeno è preciso.

Per aggiustare quella spec per la versione 4, forse mi serve la satisfy di esiste una chiamata che non reverta. Per la versione 6 invece il contrario, mi serve una chiamata che reverta. Il motivo è semplice:
- Se non esistono quelle chiamate, la regola viene soddisfatta vacuamente.
- Se non sono entrambe possibili, allora non è possibile che un indirizzo cambi stato di guardiano.

Però visto che siamo momentaneamente in negate, avranno assert. Però De Morgan, forse così non funziona. Forse questo trick non funziona con la negate.

Questa è una cosa molto stupida, è un'hack orrenda, ma forse basta decidere il metodo da chiamare non con una variabile `method` ma con un intero e un condizionale. L'altra cosa è di fare metà e metà nel parser, cioè mettere il mio nuovo comportamento corretto solo nelle spec con una certa struttura, e altrimenti quello vecchio, così tecnicamente non sto rompendo nulla, solo aggiustando parzialmente.

Per riabituarmi a Certora (e anche a SolCMC) mi metterei a fare specifiche facili:
- **recov-can-cancel-revert**
- **removal-can-cancel-revert**

Sono solo due. In SolCMC sono facili da fare. E infatti le ho già fatte.

Mi conviene fare un po' di Forge altrimenti oggi non faccio nulla.

Noto un problema. Mi sa che è sbagliato fare proprietà di tipo $\exists$, perché devo fare controesempi Forge per le proprietà false, e il falso di $\exists$ diventa $\forall$, ma Forge serve per fare $\exists$. Quindi devo ancora una volta rifare le proprietà, questa volta tutte di tipo $\forall$, sperando che le cose interessanti rimangano. Vediamo quindi quali sono le proprietà che non vanno bene.

- **can-change-\***: tecnicamente questa non va bene ma è facile da specificare
- **\*-can-happen**: dovrei passare alla vecchia "succeeds" e obbligare una singola sequenza di azioni, ma magari mantenere un "and it must be possible to do so"

Conviene anche chiedere a Bartoletti: è giusto avere una proprietà che è possibile modellare con Certora e SolCMC, ma per cui non è possibile trovare un controesempio con Forge (perché la proprietà è di tipo $\exists$)? Assumo di no. Assumo sia per questo che esistono le proprietà che sono false in v1.

In ogni caso, buona notizia le proprietà problematiche sono poche. Cattiva, sono quelle interessanti.

---

Avevo sbagliato io la ground truth della v4. Sembra. **recov-can-cancel-revert**, nell'antecedente ha una chiamata non revertante a `cancelRecovery`, ma questa chiamata non esiste perché lo stato di recupero non inizia mai.

Mi sono complicato la vita facendo **recov-requires-guardian-variable**.

Devo aggiustare la ground truth della v19.

> recovery methods do nothing

L'avevo fatta invece per quelli removal.

Ok devo seriamente ridefinire le proprietà, non posso farci nulla in queste condizioni. Purtroppo qualcosa come **can-change-guardian** dovrà essere negata. Ma probabilmente anche le altre, perché io voglio proprio usare la cosa di assert+satisfy. Ora c'è da considerare una cosa. Il mio bug con satisfy. Il mio test è $\lnot(\forall \lnot \land \forall \lnot \land \forall)$, quando io volevo $\exists \land \exists \land \exists \lnot$. Mi sto solo confondendo le idee così.

Allora. La nuova regola sarebbe "non puoi cambiare il guardiano". Questo significa che "non esistono mai guardiani" $\lor$ "non esistono mai non-guardiani" $\lor$ "non puoi cambiare il guardiano". Non saprei come usare questa cosa a prescindere.

Qual era il mio problema davvero? Essenzialmente il problema è che io faccio così:
- Due indirizzi
- Filtra perché uno sia un guardiano e uno no
- Un altro indirizzo + uno di quelli di prima
- Filtra perché uno sia un guardiano e uno no

Il problema è sorto perché il filtro diventa vacuo quando non esiste "uno è un guardiano e uno no", vale a dire, De Morgan, passa vacuamente quando non esistono guardiani o non esistono non guardiani.

Se io negassi la definizione della proprietà, otterrei qualcosa?

Prima di pensarci, mi appunto che sto commettendo un errore che ho già visto. "Is accepted by the guardian hash list". Prima o dopo la chiamata? Da specificare.

Vediamo che succede se nego la definizione della proprietà. No fermi. Fermi. Fermi.

Quando io. Quando io nego. Vuole dire che se una require non accetta nessun modello, la proprietà non passa. Allora perché passa? Non capisco. Le versioni che non vanno bene sono 4, 6, 7, 18 e 19. Tra l'altro 19 con FN.
- v4 ha le revert giuste (quindi non c'è vacuità), ma i removal non fanno niente
- v6 non ha non-guardiani, da capire perché passi le require
- v7 errore ground truth
- v18 non puoi modificare guardiani
- v19 possibile errore ground truth (se non revertano, non esistono non-guardiani)

Quindi. Quindi che succede. Secondo me devo assolutamente mettere in ordine il codice. Perché non si capisce niente. E poi forse posso aggiungere delle implicazioni negli assert per sicurezza. Vediamo quindi come funzionano le funzioni di Certora.

OK. Forse mancavano delle require agli env delle chiamate dopo la removal. Stavo anche facendo casini con gli storage.

---

Ha funzionato perfettamente.

Adesso, per farlo con l'owner.

Appuntino: forse nell'originale c'era il fatto che durante la recovery l'owner non può fare niente. Non so se aggiungerlo adesso.

Tornando a noi, ho preso la logica di prima e cambiato un paio di chiamate per farla applicare al proprietario. Timed out. Ah certo, non ho cambiato il nome della regola. Però è soddisfacibile, quindi ok.

In effetti dovrei fare delle proprietà del tipo "se cambia il proprietario allora la transazione era ad `executeRecovery()`". Però mi sa che è equivalente a una combinazione di altre proprietà già esistenti.

Tornandornando a noi. v18 falso negativo, perché la v18 ha le transazioni esterne che funzionano normalmente, ma la gestione dei guardiani che non reverta. Devo definire meglio il proprietario.

Comunque con questa negate forse vediamo che avere una seconda regola che ha satisfy non è davvero necessario. Questo però vale **solo con la negate**.

Da chiedere a Bartoletti: posso fare quella cosa hacky di SolCMC con `/// @custom:preghost external`?

**recov-requires-guardian-variable** dovrebbe essere semplice da fare in SolCMC.

Da rifare la descrizione per chiarire la definizione dei ruoli basata sulle revert.

**removal-can-cancel** *dovrebbe* essere una semplice variazione di **can-change-guardian** e invece no. Mi arrendo. Appuntino: aggiungere o modificare chiamate nell'ultima fase.

Comunque mi sa che mi conviene invertire quelle proprietà problematiche.

Semplici da invertire:
* **can==t==-change-guardian**: It's ==im==possible for addresses to start and stop behaving as guardians.
- **can==t==-change-guardian-variable**: `guardianHashList` can==not== change.
- **can==t==-change-owner**: It's ==im==possible for addresses to start and stop behaving as owners.
- **can==t==-change-owner-variable**: `owner` can==not== change.
- **removal-can==t==-happen**: The owner ==cannot== change the list of addresses that behave as guardians by calling `executeGuardianRemoval`.
- **removal-can==t==-happen-variable**: The owner ==cannot== change `guardianHashList` by calling `executeGuardianRemoval`.

Da rivedere fondamentalmente:
- **recov-can-happen**: If enough addresses that behave as guardians (as specified by the threshold) agree on the same new owner, they have a way to make that address behave as the owner by calling `executeRecovery`.
- **recov-can-happen-variable**: If enough guardians saved in `guardianHashList` (as specified by the threshold) agree on the same new owner, they have a way to change `owner` to their address by calling `executeRecovery`.

Queste ultime sono troppo troppo vaghe.

**Questo permette a cant-change-guardian di essere definita in SolCMC!!!!! Forse.** Forse allo stesso modo rovina altre proprietà.

Domani:
- Girare Certora
- Forge
- Quelle proprietà da migliroare

---

Forge.

Ok devo definire un comportamento da guardiano in Forge. Concettualmente è come con Certora, ma i dettagli sono diversi. Un guardiano è qualcuno che può chiamare un metodo per guardiani senza che reverti. Un non-guardiano è qualcuno per cui non esiste nessuna chiamata a un tale metodo senza che reverti.

Io provo a fare due funzioni: `isGuardian()` e `isntGuardian()`. `isGuardian()` è semplice, basta trovare un singolo esempio. L'altro boh. Come si fa?

In Certora chiamavo con gli stessi argomenti da entrambi i mittenti. Come assumo una revert? Con try/catch.

```Solidity
function isGuardian(address a) public returns (bool) {
    bool succ;
    vm.startPrank(a);
        try w.initiateRecovery(other) {
            succ = true;
            w.cancelRecovery();
        } catch {
            succ = false;
        }
    vm.stopPrank();
    return succ;
}
```

Da rivedere la definizione di **recov-can-happen**.

Vediamo quali proprietà rimangono da fare e come:

Certora:
- **cant-change-guardian**: OK
- **cant-change-guardian-variable**: X
- **cant-change-owner**: OK
- **cant-change-owner-variable**: X
- **only-one-owner**: OK
- **recov-can-cancel**: ==Variazione di **recov-cant-happen**==
- **recov-can-cancel-revert**: OK
- **recov-can-cancel-variable**: X
- **recov-can-happen**: OK
- **recov-can-happen-variable**: X
- **recov-requires-guardian-variable**: X
- **recov-threshold**: ==🔴Impossibile (richiede di leggere il costruttore)==
- **recov-threshold-variable**: X
- **removal-can-cancel**: ==Variazione di **removal-cant-happen**==
- **removal-can-cancel-revert**: OK
- **removal-can-cancel-variable**: X
- **removal-cant-happen**: ==Variazione di **recov-cant-happen** e **cant-change-guardian**==
- **removal-cant-happen-variable**: X
- **removal-requires-owner**: ==Variazione di **remova-can-cancel**==
- **removal-requires-owner-variable**: X

Ah, ne mancano poche.

SolCMC:
- **cant-change-guardian**: 
- **cant-change-guardian-variable**: OK
- **cant-change-owner**: OK
- **cant-change-owner-variable**: OK
- **only-one-owner**: OK?
- **recov-can-cancel**: 
- **recov-can-cancel-revert**: OK
- **recov-can-cancel-variable**: OK?
- **recov-can-happen**: 
- **recov-can-happen-variable**: 
- **recov-requires-guardian-variable**: 
- **recov-threshold**: 
- **recov-threshold-variable**: 
- **removal-can-cancel**: 
- **removal-can-cancel-revert**: ???
- **removal-can-cancel-variable**: 
- **removal-cant-happen**: 
- **removal-cant-happen-variable**: 
- **removal-requires-owner**: 
- **removal-requires-owner-variable**: 

Così come ho fatto con Certora, ho semplificato **only-one-owner** perché si applichi solo ad `executeExternalTx` e ora funziona senza starci tanto.

Non credo di poter convertire **cant-change-owner** in **cant-change-guardian**, perché deve persistere oltre le revert. Ed effettivamente **cant-change-owner** è sbagliato, perché anche se non puoi cambiare, conta come cambiato anche se ce ne sono due in contemporanea. Ho una vaga idea su come fare però.

Cosa significa **cant-change-owner**? Significa che:
- Dato un indirizzo `a` che può effettuare una chiamata che non reverta ad `executeExternalTx`
	- È falso che:
		- Non esiste una chiamata da ora in poi da `a` ad `executeExternalTx` che non reverta
- Dato un indirizzo `a`
	- Tale che
		- Non esiste una chiamata da `a` ad `executeExternalTx` che non reverta
	- È falso che
		- Esiste

Non è possibile da controllare. Richiede di tornare indietro nel tempo, cosa che puoi fare con Certora ma non con SolCMC.

Allo stesso modo non credo di poter controllare quelle simili: per farlo, bisogna controllare chiamate nello stesso ambiente, storage e momento ma da diversi mittenti, e chiamate con lo stesso mittente e con lo stesso ambiente e storage ma con diversi parametri.

- **cant-change-guardian**: X
- **cant-change-guardian-variable**: OK
- **cant-change-owner**: X
- **cant-change-owner-variable**: OK
- **only-one-owner**: OK
- **recov-can-cancel**: ==forse l'owner chiama initiate e cancel prima e dopo?==
- **recov-can-cancel-revert**: OK
- **recov-can-cancel-variable**: OK?
- **recov-can-happen**: X
- **recov-can-happen-variable**: ==variazione di **cant-change-owner-variable**==
- **recov-requires-guardian-variable**: 
- **recov-threshold**: 
- **recov-threshold-variable**: 
- **removal-can-cancel**: 
- **removal-can-cancel-revert**: ???
- **removal-can-cancel-variable**: 
- **removal-cant-happen**: 
- **removal-cant-happen-variable**: 
- **removal-requires-owner**: 
- **removal-requires-owner-variable**: 

No basta continuo domani.