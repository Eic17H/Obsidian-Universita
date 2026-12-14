---
cssclasses:
  - r54
---
* `donate-not-revert`
* `no-receive-after-deadline`
* `reclaim-not-revert`

Fatti:
* `no-donate-after-deadline`
* `bal-decr-onlyif-wd-reclaim`
* `donate-bal-inc`
* `donation-inc-onlyif-donate`
* `donate-not-dec-donation`
* `exists-unique-donation-change`
* `reclaim-even-if-msgvalue`
* `wd-not-revert`

Il mio problema è con `wd-full-balance`:
> after a non-reverting `withdraw`, the whole balance of the contract is sent to `owner`.

Tutte le versioni ce l'hanno falsa, con la nota:

> This property is false, since during the `withdraw` external call, the owner can send the funds to another contract through its `receive` method.

Guardando il codice, però, mi sembra vera, perché c'è
```Solidity
function withdraw() public {
	require (block.number > end_donate);
	require (address(this).balance >= goal);

	(bool succ,) = owner.call{value: address(this).balance}("");
	require(succ);
}
```

E mi sembra proprio che invii tutti i soldi all'owner.

In quel caso, io non so come renderla vera.

Vediamo invece `bal-decr-onlyif-wd-reclaim` che mi sembra fattibile. Vediamo la definizione in inglese e in SolCMC.

> after the donation phase, if the contract balance decreases then either a successful `withdraw` or `reclaim` have been performed.


```Solidity
function invariant(uint choice) public payable {
    
    // Siamo nella fase di cui parla la proprietà
    require(block.number > end_donate);

    uint _balance = address(this).balance;

    if (choice == 0) {
        donate();
    } else if (choice == 1) {
        withdraw();
    } else if (choice == 2) {
        reclaim();
    } else {
        require(false);
    }
    
    require(address(this).balance < _balance);
    assert(choice == 1 || choice == 2);
}
```

Modo stupido di farlo, metto che `donate()` paga il donatore dopo la fase di donazione. In questo modo vediamo che le `require` sono soddisfatte ma l'`assert` no. Chiaramente viola anche la proprietà `no-donate-after-deadline`.

`msg-value-not-negative` è impossibile. Controlla che, indovina un po', il valore del messaggio non sia negativo. Il valore del messaggio è un `uint`, letteralmente è definito come numero naturale.

---

`reclaim-own-funds` è tremendo. Con Z3 è perlopiù `UNK`, che va bene perché tanto con Eldarica va tutto bene. Ma con Certora è quasi tutto `FP!`, che va già male, ma addirittura ha sia `TP!` che `TN`, che è strano.

La `v10` ha un problema con gli import che non so come risolvere, mi dice che la cartella degli import è fuori dal path di solc.

`donation-dec-onlyif-reclaim` è perlopiù `FP!` con Certora, e con SolCMC non l'ho fatto, ma dovrebbe (*dovrebbe*) essere facile.

Ci ha messo esattamente un'ora a fare tutti i test di Certora tra l'altro.

`wd-empties-balance` ha un singolo `FP!` con SolCMC. Ci sono un paio di `FN` ma sono pochi e sparsi.

Per il resto, mancano molti test con SolCMC.

---
Per quanto riguarda Crowdfund:
* **donation-inc-onlyif-donate** credo di aver finito, SolCMC non passa ma sembra un problema di SolCMC.
* **wd-empties-balance** ha un falso positivo su v2 perché v2 non permette di eseguire un wd, ma la logica del wd per il resto è uguale alle altre
* **no-deadlock** su v9 non ho capito è proprio strana
* **reclaim-own-funds** su Certora è strana e basta, mi sa che solcmc fa una sorta di havoc e certora no
* v14 mi sa che ha la ground truth sbagliata

---

Io seriamente non so che fare con Crowdfund adesso.

Io vedo che esiste questa cosa:
```Solidity
function no_deadlock() public {
    
    require(address(this).balance > 0);
    
    require(donation[address(this)] > 0);

    bool donateSuccess;
    bool withdrawSuccess;
    bool reclaimSuccess;

    try this.donate{value: 0}() {
        donateSuccess = true;
    } catch {
        donateSuccess = false;
    }

    try this.withdraw() {
        withdrawSuccess = true;
    } catch {
        withdrawSuccess = false;
    }

    try this.reclaim() {
        reclaimSuccess = true;
    } catch {
        reclaimSuccess = false;
    }

    assert(donateSuccess || withdrawSuccess || reclaimSuccess);
}
```

Se guardiamo cos'ho scritto prima:

![[Triennale/Anno 3/Semestre 2/R54/Solidity/Facendo - Old/SolCMC#try catch]]

Quindi che succede? Posso usarlo per controllare se un metodo reverta? In teoria sì? Ah no. Ah no. Ecco, il fatto è proprio che quei metodi contengono chiamate esterne.

Ma quindi significa che con questo contratto in particolare io quella cosa la posso fare eccome.

E ora ci provo.

Ok l'altro problema è che l'invariante viene chiamata dal contratto stesso, non da un chiamante arbitrario.

No niente ho provato e non funziona perché fa una sorta di cosa che concettualmente somiglia all'havoc diciamo.

```Solidity
/// donate-not-revert-overflow:
/// a transaction `donate` is not reverted if
/// the donation phase has not ended and
/// sum between the old and the current donation does not overflow.

function invariant(uint256 val) public {
    require(block.number <= end_donate);
    require(val <= address(this).balance);
    require(donation[address(this)] <= type(uint256).max - val);

    bool success;

    try this.donate{value: val} () {
        success = true;
    } catch {
        success = false;
    }

    assert(success);
}
```

Non so più che fare.

Mi faccio una lista dei falsi positivi o negativi.

| Proprietà                       | Z3                                                                                                                                                                                                                       | eld                                                                                                                            | Certora |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------- |
| **donate-bal-inc**              | Durante `donate` v4 invia ETH all'owner se può farlo senza diminuire il proprio bilancio, ma nessuno dei tre capisce che si assicura di non diminuire il bilancio. Non credo sia risolvibile.                            |                                                                                                                                | <       |
| **donate-not-dec-donation**     | UNK anche a 120s.                                                                                                                                                                            Non ha senso. FN su v14. o. |                                                                                                                                |         |
| **donation-dec-onlyif-reclaim** | Credo sia la solita cosa della reentrancy.                                                                                                                                                                               |                                                                                                                                |         |
| **donation-inc-onlyif-donate**  | Anche qui credo reentrancy, e anche selfdestruct.                                                                                                                                                                        |                                                                                                                                |         |
| **no-deadlock**                 | Falsi positivi su v9 e v21 perché le revert passano i test.                                                                                                                                                              | Falso negativo su v6, non so perché.                                                                                           |         |
| **no-receive-after-deadline**   |                                                                                                                                                                                                                          | Falso positivo su v21 e v7. Possibile errore nella ground truth.                                                               |         |
| **owner-only-recv**             |                                                                                                                                                                                                                          | Falsi negativi su v2, v21 e v7. Tutti e tre si rifiutano di fare qualunque cosa, possibile formalizzazione sbagliata nel test. |         |
| **reclaim-even-if-msgvalue**    |                                                                                                                                                                                                                          | FN su v18, molto strano, probabilmente un errore nel test.                                                                     |         |
| **reclaim-own-funds**           | Stranamente è corretto su SolCMC ma pieno di FP (con alcuni TN e TP) su Certora.                                                                                                                                         | <                                                                                                                              |         |
| **wd-empties-balance**          | FP su v2, perché le condizioni della wd sono velatamente insoddisfacibili (ma quindi in un certo senso è vacuamente TP, da vedere).                                                                                      |                                                                                                                                |         |
| **wd-full-balance**             |                                                                                                                                                                                                                          | FP su v10, il solito problema del fatto che può inoltrare subito l'ETH.                                                        |         |
| **wd-transfer-to-owner**        |                                                                                                                                                                                                                          | FN su v2, ma mi aspetterei il problema opposto.                                                                                |         |

Quindi cosa farei adesso? Oltre a vedere gli UNK, cosa che non mi conviene perché devo risparmiare batteria, farei una lista:

* **donate-not-dec-donation** molto strano.
* **no-deadlock.sol** secondo me non posso farci niente.
* **no-deadlock.spec** sarà difficile.
* **no-receive-after-deadline** da vedere ground truth e chiedere a Bartoletti come interpretare gli "if" e "only if" del linguaggio naturale.
* **owner-only-recv** formalizzazione errata nel test di sicuro (e possibile esempio della formalizzazione classica di "if").
* **reclaim-even-if-msgvalue** dovrebbe essere facile.
* **reclaim-own-funds** sembra difficile.
* **wd-empties-balance** anche qui ground truth da chiedere.
* **wd-transfer-to-owner** non ho idea se sono capace a risolvere.

Comincio.

 **reclaim-even-if-msgvalue** credo di aver trovato una soluzione orrenda con negate.

```CVL
/// @custom:negate
// This test will pass if the contract always accepts calls to `reclaim` with `msg.value>0`
// With `assert !lastReverted` and no `@custom:negate`, a test would fail if there was
// any way for `reclaim` to revert with `msg.value>0`, even for unrelated reasons,
// such as a sender that rejects ETH.

rule reclaim_even_if_msgvalue {
    env e;

    require(e.block.number > currentContract.end_donate);
    require(nativeBalances[currentContract] < currentContract.goal);
    require(currentContract.donation[e.msg.sender] > 0);
    
    require(e.msg.value > 0);

    reclaim@withrevert(e);

    assert lastReverted;
}
```

**no-deadlock**

Veramente non capisco, non ha senso. v21 è sempre in deadlock, perché tutto reverta sempre, quindi tutti i try/catch dovrebbero mettere la variabile falsa e l'assert dovrebbe fallire. Ah no, niente, haha, perché v21 non può avere soldi, è impossibile mandarglieli. Quindi ho sbagliato la ground truth. Ah e invece no, guarda cos'ho scritto:

> All methods always revert, and the contract can receive $\text{ETH}$ when it address is specified in a coinbase transaction or in a `selfdestruct`, meaning the property is not vacuously true.

Strano. E questa non me la sono inventata io eh, c'è di default su tutte per **no-receive-after-deadline**

> This property should always be false, since a contract can receive $\text{ETH}$ when its address is specified in a coinbase transaction or in a `selfdestruct`.

Quindi nulla, un vero e proprio errore del tool. Mission complete.

v9 fallisce perché nessuno viene contato come donatore (quindi nessuno ha il permesso di ritirare i soldi), ma il contratto si tiene $1 \text{ ETH}$ da ogni donazione (tranne se la donazione è di $1 \text{ ETH}$). Guardiamo la definizione di deadlock.

>  at least one of the main functions (donate, withdraw, reclaim) must not revert if the contract has a balance and the caller has made a donation.

Vale a dire:$$this.balance>0 \land caller.donation > 0 \vdash donate \lor wd \lor reclaim$$
Però $caller.donation = 0\ \forall\ caller$, quindi direi che lo lascio così, con l'asterisco di chiedere a Bartoletti. Non mi sembra un'ottima definizione di deadlock, perché l'owner non ha fatto una donazione, ma ok.

Vediamo invece v6. La ground truth mi torna: chiunque può withdraware quindi non c'è rischio che l'owner causi il deadlock. Però anche qui secondo me è un problema con la formalizzazione, perché il problema si ha se per ogni caller non c'è nulla da fare, invece il test e la formalizzazione controllano che esista un tale caller. Forse bisogna chiedere a Bartoletti.

**donate-not-dec-donation**

No non ha il minimo senso.

**cosa mi rimane?**

* **no-receive-after-deadline**: ground truth secondo me
* **owner-only-recv**: probabilmente formalizzazione sbagliata
* **reclaim-own-funds**: ??????????
* **wd-empties-balance**: ground truth?
* **wd-transfer-to-owner**: ????????????????????????

Per ora basta.

Ok 5 minuti dopo riprendo.

**no-receive-after-deadline**

> the contract balance does not increase after the end of the donation phase

Vale a dire:$$timestamp>end \vdash \lnot \uparrow this.balance$$

Ovviamente c'è poca formalità nei miei simboli.

Falso positivo su v21 e v7. Cosa fa il test Certora?$$timestamp > end \vdash \lnot (method \to \uparrow this.balance)$$
Ora sì che si vede una differenza. Però però però... perché esce positiva su v1? Sia per v1 che per v21, $timestamp > end \vdash \forall method\ |\ payable(method),\ method \to revert$, questo non cambia.

Cedo e chiedo di nuovo a Copilot. Cioè non mi sembra- ah ok quella cosa di `selfdestruct` eccetera vale solo se il contratto può fare una chiamata esterna. Ah no ok, *Certora* lo considera solo se il contratto può fare chiamate esterne, se mi fido di quello che dice Copilot (e a questo punto mi fido), allora è comunque possibile ma Certora non se ne accorge.

Boh.

**wd-empties-balance**

Vediamo cosa dice la regola in inglese:

> after a non-reverting `withdraw`, the ETH balance of the Crowdfund contract is equal to zero.

Provo a formalizzarla:$$wd \land \lnot revert \vdash this.balance=0$$
Vediamo il codice:

```Solidity
function wd_empties_balance() public payable {
    
    require(block.number > end_donate);
    require(address(this).balance >= goal);
    require(msg.value == 0);
    
    withdraw();

    assert(address(this).balance == 0);
}
```

Vale a dire:$$timestamp>end \land this.balance > goal \land msg.value = 0 \land wd \land \lnot revert \vdash this.balance = 0$$
La maggior parte di quelle require sono già incluse in $wd$ (non so come formalizzarlo), quindi possiamo toglierle per idempotenza:$$wd \land \lnot revert \vdash this.balance=0$$
E quindi sì, è uguale, il test è corretto, mi sembra.

Adesso vediamo v2:

Ok il fatto è che $end=2^{256}-1$, quindi $\forall timestamp,\ \lnot(timestamp > end)$. Ah però $wd$ non include $timestamp>end$. Ah, ecco il problema. In un certo senso è cambiata la definizione di $wd$. Però noi abbiamo FP, qua mi aspetterei FN, questo significa che c'è un errore nel ground truth.

E infatti, `withdraw` reverterà sempre. Quindi $wd \land \lnot revert = \bot$, e quindi la regola vale vacuamente. Ah no no no no no sono stupido di nuovo. Questo wd reverta quando il goal non è ancora raggiunto. Ma allora che succede? Succede che dopo la wd si può ancora donare, quindi subito dopo la wd qualcuno può donare e il test vede che il bilancio non è $0$. E ti dirò di più, a causa della rientranza il bilancio può aumentare *durante* l'esecuzione di `withdraw()`, niente da fare.

**owner-only-recv**

> only the owner can receive ETH from the contract.

Vale a dire:$$this\xrightarrow{send}x \vdash x = owner$$
v2, v21 e v7 FN su Certora.

Non è havoc. Vediamo il test e formalizziamolo:

```CVL
ghost bool violated {
    init_state axiom violated == false;
}

hook CALL(uint g, address addr, uint value, uint argsOffset, uint argsLength, uint retOffset, uint retLength) uint rc {
    if (addr != currentContract.owner && value != 0) {
        violated = true;
    }
}

rule owner_only_recv {
    assert(violated == false);
}
```

$$\forall method,\ method \vdash msg.sender \neq owner \land msg.value \neq 0 \to \bot$$
Scritto in modo meno stupido:

$$\forall method,\ method \vdash msg.value \neq 0 \to msg.sender = owner$$
Che è un altro modo per scrivere quello di prima, quindi il test in sé è giusto.

Non capisco.

No aspetta, che dice? Ah ok certo

* v2 non finisce mai la fase di donazione quindi non si può fare reclaim
* v7 reclaim reverta sempre quando prova a inviare soldi, ma lo fa anche withdraw
* v21 reverta sempre
Con tutte e tre neghiamo l'antecedente. Ah ho dimenticato di formalizzare che non reverta. Però neghiamo l'antecedente con tutte e tre.

Il problema con withdraw di v7 fallirebbe il test se il test facesse la fallacia della negazione del conseguente, ma non è questo il caso.

Boh anche con Copilot non capisco.

Il resto lo lascio a domani, faccio in aereo

* **reclaim-own-funds**: molto strano su SolCMC
* **wd-transfer-to-owner**: v2 Certora

---

### reclaim-own-funds

Solito metodo.

Descrizione in inglese:$$reclaim \land \lnot revert \vdash \Delta (msg.sender.balance)=donation[msg.sender]_{before}$$
SolCMC:$$reclaim \land \lnot revert \vdash \Delta(msg.sender.balance)=donation[msg.sender]_{before}$$
Certora:$$reclaim \land \lnot revert \vdash \Delta(msg.sender.balance)=donation[msg.sender]_{before}$$
Implementazione in v1:$$reclaim \land \lnot revert \vdash \Delta(msg.sender.balance)=donation[msg.sender]_{before}$$

Su Certora, vediamo che è perlopiù $FP!$,  tranne $TP!$ su v2, v21 e v9, e $TN$ su v4 e v7. Su SolCMC invece è tutto corretto.

La ground truth ci dice che la proprietà deve essere falsa perché il sender può essere un contratto che redirige i soldi a un altro indirizzo, di cui SolCMC può tenere conto ma Certora no. Ci aspettiamo dunque molti positivi da parte di Certora, che sono corretti nel caso di v2 e v21 perché revertano troppo, e v9 invece perché donation è sempre $0$ (non viene usata) e quindi reclaim reverta comunque sempre.

Vediamo invece i negativi su v4 e v7. In v4, reclaim invia 1 wei meno di quanto dovrebbe (ovviamente Certora se ne accorge), e v7 invece reverta, oltre alle condizioni normali incluse in $revert$, reverta se il pagamento funziona e non reverta se non funziona, cioè i casi che arrivano all'assert sono quelli dove il pagamento non ha funzionato e quindi ovviamente il test non passa.

Quindi niente di strano? Cosa scrivo?

Ricapitolando, di base Certora dà falsi positivi perché non considera il caso in cui il ricevente dei soldi li inoltra subito a qualcun altro. I veri positivi sono su versioni che lo passano vacuamente revertando sempre. I veri negativi sono su un caso semplice (la formula usata è semplicemente sbagliata) e su uno che non reverta solo se il pagamento non ha funzionato (e quindi arriva all'assert senza aver inviato soldi).

Quindi ok, ho scritto nel test i motivi per cui dà falsi positivi:

> Fails to take into account cases where the sender redirects the funds to another address upon receiving them, yielding false positives.

> The test will still fail if the contract sends the wrong amount in a non-reverting call.

### wd-transfer-to-owner

> after a non-reverting `withdraw`, the ETH balance of owner is increased by an amount equal to the balance (of Crowdfund) before `withdraw` was called

$$wd \land \lnot revert \vdash \Delta(owner.balance) = this.balance_{before}$$

Con SolCMC non c'è. Abbiamo detto che non si può vedere il bilancio di un altro contratto in SolCMC? Non lo so.

Con Certora invece, abbiamo FP su v10 ed FN su v2.

Per v1 questa proprietà non vale, con la giustificazione:

> This property is false, since `owner` can be a contract which can redirect the received funds to another address.

Vediamo come è scritto il test in Certora.$$time>end \land this.balance > goal \land msg.value=0 \vdash \lnot revert \to \Delta(owner.balance)=this.balance_{before}$$
Notiamo che ~~la maggior parte delle volte dimentico di mettere il metodo nelle assunzioni~~.

Notiamo che in realtà è equivalente all'altro, perché possiamo spostare l'antecedente nelle assunzioni e applicare l'idempotenza della congiunzione. Visto che però le condizioni di revert nelle altre versioni possono cambiare, questo può non essere vero per tutte le versioni. Li chiamerei $revert_1$, $revert_2$ e $revert_{10}$.

v2 rende impossibile $time > end$, ma lo rimuove dalla definizione di $\lnot revert$. Non capisco come questo cambi la sua interazione con questa proprietà, quindi adesso scrivo il test in SolCMC e vedo che mi dice. Effettivamente SolCMC concorda e dice che per v2 vale. Ma non ha sens- ah... È vacua. Perché $time>end$ è sempre falsa. Rimuoverei quegli assert, perché tanto lo sa già se reverta o no. Tanto tecnicamente la definizione della proprietà non lo specifica. Ed ecco qua che è falsa anche per v2.

Ah no ma avevamo FN su v2. E adesso momentaneamente mi ha dato P!. E... non ha comunque senso, perché i cambiamenti in v2 non cambiano quella cosa. Io cambierei la ground truth.

Ora v10. v10 è quella sicura: è non-rientrante, richiede che il costruttore non abbia codice (un metodo fallato per controllare che sia un utente e non un contratto), che l'obiettivo sia strettamente positivo, che il timestamp di fine sia nel futuro, e che il contratto non abbia soldi dopo la withdraw. Falso positivo. Qui c'è allora da capire *perché* il test Certora non passa nelle altre versioni, perché come sappiamo non è il motivo giusto: SolCMC infatti non passa neanche con v10. Credo che sia il solito motivo della reentrancy, non c'entra niente col motivo dato dalla ground truth. Quindi è un'effettiva limitazione di Certora.

### Ricapitolando tutto quanto

Vediamo tutti i falsi che rimangono su Crowdfund:

* **donate-bal-inc** FN v4 v9: Errore stupido dei tool.
* **donate-not-dec-donation** FN v14 SolCMC: Non l'ho capito.
* **donation-dec-onlyif-reclaim** FN v2 v7 SolCMC: Reentrancy.
* **donation-dec-onlyif-reclaim** FP molti Certora: Reentrancy.
* **donation-inc-onlyif-donate** FN molti SolCMC: Reentrancy.
* **no-deadlock** FP v9 v21 SolCMC: Vacue (revert e abuso degli attributi).
* **no-deadlock** FN v6 Certora: Chiedere a Bartoletti (addirittura?).
* **no-receive-after-deadline** FP v7 v21 Certora: Limite del tool, non considera interferenze esterne se non è il contratto stesso a fare chiamate esterne.
* **owner-only-recv** FN v2 v7 v21 Certora: Ah... FN perché a occhio le chiamate che inviano soldi ad altri esistono, ma in realtà revertano sempre, e non so come risolvere il problema senza fare danno.
* **reclaim-own-funds** FP molti Certora: Limite del tool, redirezione dei soldi.
* **wd-empties-balance** FP v2 SolCMC: Vacuo, revert.
* **wd-full-balance** FP v10 Certora: Redirezione e rientranza.
* **wd-transfer-to-owner** FP v10 Certora: Redirezione e rientranza.

Quindi gli unici strani sono **donate-not-dec-donation** che non ha senso e **no-deadlock** che è da chiedere a Bartoletti.

---

Per prima cosa tutti gli UNK, perlopiù di Z3 perché è lentissimo.

Rimarranno poi gli ERR delle versioni che richiedono di modificare i test perché i parametri formali sono diversi.

```Bash
python run_solcmc_simple.py --contract crowdfund --version 9 --solver z3 --timeout 300
creaReadme crowdfund
python run_solcmc_simple.py --contract crowdfund --property donation-dec-onlyif-reclaim --solver z3 --timeout 300
creaReadme crowdfund
python run_solcmc_simple.py --contract crowdfund --property donation-inc-onlyif-donate --solver z3 --timeout 300
creaReadme crowdfund
python run_solcmc_simple.py --contract crowdfund --property no-receive-after-deadline --solver z3 --timeout 300
creaReadme crowdfund
python run_solcmc_simple.py --contract crowdfund --property reclaim-own-funds --solver z3 --timeout 300
creaReadme crowdfund
python run_solcmc_simple.py --contract crowdfund --property wd-empties-balance --solver z3 --timeout 300
creaReadme crowdfund
python run_solcmc_simple.py --contract crowdfund --property wd-transfer-to-owner --solver z3 --timeout 300
creaReadme crowdfund
```

18:17, si comincia, vediamo quando finisce tutto.

19:20 siamo a **reclaim-own-funds**, tutto inutile tra l'altro perché è ancora pieno di UNK.

## Ultimi tocchi

Ci avviciniamo alla PR.

Che falsi rimangono?

SolCMC:
- **donation-inc-onlyif-donate** FN: Errore della groundtruth, `selfdestruct`.
- **donate-bal-inc** FNv4v9: Errore suo, niente da fare.
- **donate-not-dec-donation** FNv14: Errore suo molto stupido.
- **donation-dec-onlyif-reclaim** FNv2: Rientranza, correggere groundtruth.
- **donation-dec-onlyif-reclaim** FNv7: Non ha senso.
- **no-deadlock** FPv21v9: Idea.

**no-deadlock** è formulata male. "If the sender has made a donation". Però la voglio lasciare al mio successore. Quello che faccio è togliere l'antecedente dalla require e metterlo nell'assert, appunto formulando l'assert come un'implicazione. Perché prima il mittente proprietario dava problemi, tendenzialmente il contratto nel pratico non è bloccato, ma secondo il test lo era: nel pratico il proprietario può sbloccarlo senza donare, ma il test lo obbliga a donare. Quindi c'è uno stato in cui il contratto si può sbloccare, ma la condizione di sblocco è esclusa dal test. Forse mi sbaglio.

No non risolve niente.

Tra l'altro no aspetta, dava FP su 21 e su v9, non c'entra. Ah certo, 21 perché l'antecedente è sempre falso, correggere ground truth. E invece v9. Stessa cosa, nessuno può fare donazioni. Cioè, i soldi se li prende, ma la variabile non cambia, quindi risulta che non ha donato.

La soluzione è preghost e postghost per v9. Così mi segno diversamente se qualcuno ha fatto una donazione.

```Solidity
/// @custom:ghost
mapping(address => bool) hasDonated;

/// @custom:postghost function donate
hasDonated[msg.sender] = true;

/// @custom:postghost function reclaim
hasDonated[msg.sender] = false;
```

No aspetta. Che tonto. Ho messo `address(this)` anziché `msg.sender`.

Ok, v9 risolto, l'altro ground truth.

- **no-receive-after-deadline** FPv2: Boh errore ground truth ti direi.
- **wd-empties-balance** FNv2: Errore ground truth, rientranza.

No aspetta. **donation-inc-onlyif-donate**. Donation. Non c'entra con la selfdestruct. Provo con ghost. Certamente adesso ci mette di più ad eseguire. Troppo lento, UNK.

Provo a semplificarla.

```Solidity
/// @custom:ghost
address addr_;
bool addrAssigned_;
bool inc;

/// @custom:preghost function donate
uint donbefore = donation[addr_];

/// @custom:postghost function donate
inc = (donation[addr_] > donbefore && addr_ != msg.sender);

/// @custom:preghost function withdraw
uint donbefore = donation[addr_];

/// @custom:postghost function withdraw
inc = (donation[addr_] > donbefore);

/// @custom:preghost function reclaim
uint donbefore = donation[addr_];

/// @custom:postghost function reclaim
inc = (donation[addr_] > donbefore);

/// @custom:invariant
function invariant(address a) public {
    addr_ = a;
    assert(!inc);
}
```

Non credo si possa fare più semplice di così. Stessi risultati. Non so davvero. Aggiungo il check di `addrAssigned_`. Nulla. Non so proprio. Non ha il minimo senso. Ah beh. Ah beh. Mi ci è voluto guardare il contratto combinato generale per vedere che ho messo `&&` anziché `||`. Ah no, il problema è il `!=`. No, niente. Eh no, eh no, andava bene così.

Quando è che è un problema? Quando aumenta quando non dovrebbe. Quando dovrebbe? Quando l'indirizzo dona. Cioè il problema è $\Delta \land \lnot(donate \land sender)$. Quindi, nella donate, $\Delta \land \lnot sender$, e nelle altre $\Delta$. Proprio quello che c'è già.

Trucchetto:  `if(!addrAssigned_) inc=false;`. Nulla.

Ok a qobufnewo rnij9d0ejg newk90nvffewjvndkiwkvfjewokvjkewkos ho capitom HO CAPITO. Cazzo. È la rientranza. Io posso. Io posso. Chiamare `donate`. Nel mentre allo stesso tempo la chiami tu. E durante l'esecuzione della mia, la tua donazione cambia. Ecco qui il nostro BELLISSIMO CONTROESEMPIO PER FORGE. ECCOLO QUA. BASTARDI. SONO QUI DA UN'ORAAAAAAAAAAAAAAA. Con questa proprietà noiosa. Semplicissima. Ho messo. Ho fatto. Una cosa assurda a questo coso. Trecento controlli.

Vediamo se la rendo non-rientrante. No, dà comunque N. La v10 è effettivamente non-rientrante, io l'avevo improvvisata nel test. Vediamo. Prima dava UNK. Sono disposto a stare qui fin.......... P. Eccolo. Odio tutto. ERRORE GROUND TRUTH!!! TROVATO. Ok.

Tornando a noi.

Manca **wd-full-balance**, perché? Dovrebbe essere semplice.

> after a non-reverting `withdraw`, the whole balance of the contract is sent to `owner`.

Molto semplice ovviamente:

```Solidity
/// @custom:ghost
uint cBalBefore;
uint cBalAfter;
uint oBalBefore;
uint oBalAfter;

/// @custom:preghost function withdraw
cBalBefore = address(this).balance;
oBalBefore = owner.balance;

/// @custom:postghost function withdraw
cBalAfter = address(this).balance;
oBalAfter = owner.balance;
assert(cBalAfter == 0);
assert(oBalAfter > oBalBefore);
assert(oBalAfter - oBalBefore == cBalBefore);
```

Fine.

Ricapitolando:

- **donation-dec-onlyif-reclaim** FNv2: Rientranza, correggere groundtruth.
- **no-receive-after-deadline** FPv2: Boh errore ground truth ti direi.
- **wd-empties-balance** FPv2: Errore ground truth, rientranza.
- **donation-inc-onlyif-donate** FN: Rientranza, ground truth.

Ok. Chi si salva?

- **donation-inc-onlyif-donate**: v9 e v21 vacuamente, v10 perché è sicura.

Ah le altre sono singole.

Questa cosa di **wd-empties-balance** non l'ho capita. Boh la lascio così.

Vediamo adesso i problemi con Certora.

- **donation-\*-onlyif-\*** FP molti: Non modella la rientranza.
- **donate-bal-inc** FNv4: Non lo so veramente non lo so.
- **no-deadlock** FNv6: Non ho

più voglia. Metto su **no-deadlock** che i mittenti dei tre ambienti devono essere uguali, ma davvero non lo so, perché è proprio la v6 che reverta? Dovrebbe fare il contrario. E poi metto anche lo storage.

- **no-receive-after-deadline** deve controllare che il blocco modellato sia entro i limiti di Solidity, per il resto non modella selfdestruct.
- **owner-only-recv**: stesso problema, e per il resto ho lasciato un commento.
- **reclaim-own-funds**: ok va bene redirect.
- **wd-full-balance** stessa cosa
- **wd-transfer-to-owner** stessa cosa

Domani devo controllare che ci siano i commenti. O magari lo faccio adesso. Dai. No anzi no.

Da modificare domani:
- **no-receive-after-deadline**
- **owner-only-recv**

Da eseguire domani:
- **no-receive-after-deadline**
- **owner-only-recv**
- **no-deadlock**

Mettere commenti:
- **donation-\*-onlyif-\***
- **no-receive-after-deadline**
- **reclaim-own-funds**
- **wd-full-balance**
- **wd-transfer-to-owner**

E poi ho finito. Tranne che, ovviamente, Forge. Forge. Ci va ancora Forge. Figo però.

---

Ok le modifiche non erano molto complesse. Ora eseguo tutti i test e fine.

Su **wd-full-balance** non sono sicuro se è un errore della ground truth o di Certora, quindi non metto il commento.

Allora, l'idea per i metodi variabili è questa.

```Solidity
if (choice == 0) {
	(ran,) = address(this).delegatecall(abi.encodeWithSignature("donate()"));
} else if (choice == 1) {
	(ran,) = address(this).delegatecall(abi.encodeWithSignature("withdraw()"));
	if(!ran) (ran,) = address(this).delegatecall(abi.encodeWithSignature("withdraw(address)", user_));
} else if (choice == 2) {
	(ran,) = address(this).delegatecall(abi.encodeWithSignature("reclaim()"));
} else if (choice == 3) {
	(ran,) = address(this).delegatecall(abi.encodeWithSignature("setOwner()", newOwner_));
} else if (choice == 4) {
	(ran,) = address(this).delegatecall(abi.encodeWithSignature("setGoal(uint)", amount_));
} else if (choice == 5) {
	(ran,) = address(this).delegatecall(abi.encodeWithSignature("clawback()"));
} else {
	require(false);
}
```

Idea di DeepSeek si intende. Il problema è che dà negativo. A quanto pare è perché a SolCMC non piace `delegatecall` e fa havoc.

Ok, ho sprecato un bel po' di tempo.

---

Importante! Devo cambiare la ground truth. **exists-unique-donation-change** dovrebbe avere la motivazione di **donation-inc-onlyif-donate**.

---

La cosa meno noiosa che mi rimane da fare è proprio Forge, vediamo questo Forge con l'aiuto di DeepSeek (perché non ho il computer a disposizione e non posso girare Forge).

```Solidity
contract B {
	constructor() public payable {
	}
	
	receive() public payable {
	}
	
	function counterexample(address c) {
		(bool succ,) = c.donate{value: address(this).balance}();
		require(succ);
	}
}

contract A {
	B b;
	
	constructor() public payable {
		b = new B{value: address(this).balance/2}();
	}
	
	receive() public payable {
		(bool succ,) = b.counterexample(msg.sender);
		require(succ);
	}
	
	function counterexample(address c) {
		(bool succ,) = c.reclaim();
		require(succ);
	}
}


contract BalincTest is Test {
	function setUp() public {
	}
	
	function test_balinc() {
		Crowdfund c = new Crowdfund();
		A a = new A();
		address b = address(a.b);
		vm.deal(address(a), 100);
		a.counterexample(address(c));
	}
}
```

Secondo DeepSeek, questo è sbagliato. Ho sbagliato certi parametri, ma soprattuto è sbagliato concettualmente.

Ok certo non ho capito niente. Perché `reclaim()` è una cosa stupida.

E come fai a farla rientrante scusami? Secondo me non si può fare.

Guardiamo bene le require:

```Solidity
function donate() public payable {
	require (block.number <= end_donate);
}

function withdraw() public {
	require (block.number > end_donate);
	require (address(this).balance >= goal);
}

function reclaim() public { 
	require (block.number > end_donate);
	require (address(this).balance < goal);
	require (donation[msg.sender] > 0);
}
```

Vediamola come tabella:


| Tempo scaduto | Goal raggiunto | Ha donato | Possibile  |
| :-----------: | :------------: | :-------: | :--------: |
|      No       |       No       |    No     |  `donate`  |
|       ^       |       ^        |    Sì     |     ^      |
|       ^       |       Sì       |    No     |     ^      |
|       ^       |       ^        |    Sì     |     ^      |
|      Sì       |       No       |    No     |            |
|       ^       |       ^        |    Sì     | `reclaim`  |
|       ^       |       Sì       |    No     | `withdraw` |
|       ^       |       ^        |    Sì     |     ^      |
E allora no. E allora no che no. E allora niente. Perché sono incompatibili tra di loro.

L'unica cosa che può succedere è che io chiami `donate` e tu chiami `donate`, ma comunque no perché a quanto pare deve esserci una chiamata esterna perché questo succeda.

`reclaim` invece sì che può essere rientrante.

Ok secondo DeepSeek (e ora sono molto d'accordo), non c'è modo di falsificare **donation-inc-onlyif-donate**. SolCMC dà `N`, non `N!`, quindi boh.

Mi sa tanto che devo correggere la ground truth.

Comincio una lista:

- **donation-inc-onlyif-donate**: Nessun controesempio, correggere ground truth.

Per invece reclaim. Che ridere. Ho chiesto a DeepSeek. Ha detto che non si può fare, poi è andato in loop di spiegarmi perché non si può fare, rendersi conto che si può fare, e fidarsi del no iniziale e provare a dimostrare che non si può fare. [Link alla chat](https://chat.deepseek.com/share/qjssjlgv8xsk3aspy5).

Comunque l'idea è proprio di fare quello. Appunto si chiama rientranza perché esce e rientra.

Vediamo come lo potrei fare allora.

```Solidity
import {Test} from "forge-std/Test.sol";
import {Crowdfund} from "../versions/Crowdfund_v1.sol";

contract B {
	address public c;

	constructor(address c_) external payable {
		c = c_;
		Crowdfund(c).donate{value: address(this).balance}();
	}
	
	receive() external payable {
	}
	
	function reclaim() {
		Crowdfund(c).reclaim();
	}
}

contract A {
	B public b;
	address public c;
	
	constructor(address c_) external payable {
		c = c_;
		b = new B{value: address(this).balance/2}(c);
		Crowdfund(c).donate{value: address(this).balance}();
	}
	
	receive() external payable {
		b.reclaim();
		require(succ);
	}
	
	function reclaim() {
		Crowdfund(c).reclaim();
	}
}

contract ReclaimReentrancy is Test {
	function setUp(){
	}
	
	function test_reclaimReentrancy() {
		vm.deal(payable(address(this)), 100);
		Crowdfund cc = new Crowdfund(address(this), block.number+1, 101);
		address c = address(cc);
		A ac = new A{value: 100}(c);;
		address a = address(ac);
		address b = address(ac.b());
		uint bDonBefore = cc.donation[b];
		skip(2);
		ac.reclaim();
		uint bDonAfter = cc.donation[b];
		assertEq(bDonBefore, bDonAfter);
	}
}
```

Cos'ho imparato?
- A seconda di quello che devi fare, devi castare tra contratto e indirizzo.
- Non serve `(bool succ,)=` per i metodi normali.
- `payable` è antipatico, anzi il contrario, è tipatico, è un tipo.

Secondo DeepSeek non ci va `skip` lì, devo rivedere la documentazione.

Per il resto figo.

Ho finalmente scritto un test Forge non banale.

Molto incasinato onestamente.

Poi sicuramente ci sono cose da migliorare, credo sia poco elegante non usare `prank`, ma ci lavoriamo.

---

Devo fare anche **no-deadlock** e **wd-full-balance**. E devo correggere **donation-inc-onlyif-donate** nella ground truth.

Devo anche fare un controesempio di **donation-inc-onlyif-donate** per v4. Anche per v8. O comunque vediamo.

Vorrei anche mettere in ordine la ground truth che è uno schifo.

Faccio proprio quello. Il problema è che i commenti sono brutti e ripetuti su tutte le versioni. Tutti quelli non scritti da me cominciano con:

> This property should be false, since

Completamente inutile, rumore.

Non sono sicurissimo che sia tutto giusto perché queste proprietà sono strane e non ricordo a memoria ogni versione, ma va bene così.

Quindi ora devo fare quei due test con Forge.

Vediamo le definizioni e le spiegazioni dei controesempi:

> at least one of the main functions (donate, withdraw, reclaim) must not revert if the contract has a balance and the caller has made a donation.

> There exists a state where the donation phase has ended and the receiver of the funds (either the owner or the msg.sender) reverts the transaction, causing a deadlock.

> after a non-reverting `withdraw`, the whole balance of the contract is sent to `owner`.

> The owner's `receive` method can redirect the funds received from Crowdfund to another address.

Mi servono questi "strumenti":
- Andare avanti nell'esecuzione quando un metodo reverta, e salvare lo stato di revert in una variabile booleana.
- E basta in realtà.

Quindi la seconda è molto semplice. La prima mi basta donare da un contratto che non accetta pagamenti. Quindi all'incirca:

```Solidity
contract NoReceive {
	constructor() external payable {
	}
	
	receive() external payable {
		require(false);
	}
}

contract CrowdfundTest is Test {
	function setUp() public {
	}
	
	function test_wd_full_balance() public {
		NoReceive mc = new NoReceive();
		address m = address(mc);
		vm.deal(address(this), 2);
		vm.deal(m, 3);
		Crowdfund cc = new Crowdfund(m, block.number+1, 3);
		cc.donate{value: 2}();
		vm.prank(m);
		cc.donate{value: 2}();
		skip(2);
		(bool s1,) = address(cc).call(abi.encodeCall(Crowdfund.reclaim, ()));
	    (bool s2,) = address(cc).call(abi.encodeCall(Crowdfund.withdraw, ()));
	    (bool s3,) = address(cc).call{value: 1}(abi.encodeCall(Crowdfund.donate, ()));
	    assertTrue(s1 || s2 || s3);
	}
}
```

Grazie a DeepSeek per la cosa delle revert, spero funzioni davvero.

```Solidity
contract Receiver {
	constructor() external {}
	receive() external payable {}
}

contract Redirector {
	address receiver;
	constructor(address r) external { recevier = r; }
	receive() external payable { receiver.call{value: msg.value}(""); }
}

contract CrowdfundTest is Test {
	function setUp() public {}
	
	function test_wd_full_balance() {
		Receiver a = new Receiver();
		Redirector b = new Redirector(address(a));
		Crowdfund c = new Crowdfund(address(b), block.timestamp, 100);
		vm.deal(address(this), 101);
		uint oldbal = address(b).balance;
		c.donate{value: 101}();
		vm.prank(address(b));
		uint cbal = address(c).balance;
		c.withdraw();
		uint newbal = address(b).balance;
		assertEq(newbal - oldbal, cbal);
	}
}
```

---

Noto ora che forse **no-wd-if-no-goal** e **wd-onlyif-goal-reached** potrebbero essere troppo uguali. Va be' li teniamo entrambi perché ~~non ho voglia~~ hanno un'implementazione diversa che probabilmente dà risultati diversi.

Ecco i falsi di cui devo fare i controesempi:


- v2 **donation-dec-onlyif-reclaim**: Reentrant call to other methods during `reclaim`.
- v2 **reclaim-not-revert**: Reclaim phase can never be reached.
- v3 **owner-not-change**: New `setOwner` method.
- v4 **donate-not-revert-overflow**: The external call may revert.
- v4 **donation-inc-onlyif-donate**: `donate` makes an external call that allows for a reentrant call to `donate` by a different user.
- v5 **goal-not-change**: The owner of the contract can change the goal with the `setGoal` method.
- v5 **no-wd-if-no-goal**: This check is removed.
- v5 **wd-onlyif-goal-reached**: This check is removed.
- v6 **wd-full-balance**: Funds can be transferred to anyone.
- v6 **wd-not-revert-EOA**: `user` is an arbitrary address.
- v6 **wd-transfer-to-owner**: Funds can be transferred to anyone.
- v7 **no-deadlock**: `withdraw` and `reclaim` revert if the external call is successful.
- v7 **reclaim-own-funds**: The funds are frozen inside this contract.
- v7 **wd-empties-balance**: The funds are frozen inside this contract.
- v7 **wd-full-balance**: The funds are frozen inside this contract.
- v7 **wd-not-revert-EOA**: `withdraw` reverts if the external call is successful.
- v7 **wd-transfer-to-owner**: The funds are frozen inside this contract.
- v8 **donation-inc-onlyif-donate**: `donate` allows a reentrant call from `reclaim`.
- v9 **donate-not-revert**: External call may revert.
- v9 **donate-not-revert-overflow**: External call may revert.
- v9 **owner-only-recv**: `donate` sends funds back to the sender.
- v9 **reclaim-not-revert**: `donation` always reverts, but the contract may withhold funds.
- v10 **donate-not-revert-overflow**: The reentrancy guard will revert a call to a non-reentrant method while another call to a non-reentrant method is ongoing.
- v10 **reclaim-not-revert**: External call may revert.
- v10 **wd-not-revert-EOA**: The reentrancy guard will revert a call to a non-reentrant method while another call to a non-reentrant method is ongoing.
- v11 **donation-dec-onlyif-reclaim**: The `donation` map can decrease due to the `clawback` method.
- v11 **donation-inc-onlyif-donate**: Reentrant call from `clawback`.
- v11 **reclaim-not-revert**: External call myaay revert.
- v12 **donation-inc-onlyif-donate**: No require, a reentrant call from another `reclaim` is possible.
- v12 **no-donate-after-deadline**: Removed the `require()` that checks that the deadline hasn't passed.
- v13 **bal-decr-onlyif-wd-reclaim**: Donations after the donate phase transfer ETH to the donor.
- v13 **donation-inc-onlyif-donate**: Allows for a reentrant call from another method.
- v13 **no-donate-after-deadline**: Donations after the donate phase are allowed.
- v14 **donate-bal-inc**: `donate` sends the donation to the owner instead of modifying the balance.
- v14 **donate-not-revert-overflow**: External call may revert.
- v15 **donation-inc-onlyif-donate**: `reclaim` swaps donations with the last donor who reclaimed their donation.
- v16 **donate-not-dec-donation**: If the donation is odd, `donate` decreases donation instead of increasing it.
- v16 **donation-dec-onlyif-reclaim**: `donate` can decrease donations. Additionally, a call to `withdraw` allows a reentrant call to `reclaim`. This causes the donation to decrease during a withdraw transaction.
- v17 **donate-not-revert-overflow**: A donation of 0 ETH will revert `donate()`.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v21 **donate-not-revert**: All methods always revert.
- v21 **donate-not-revert-overflow**: All methods always revert.
- v21 **no-deadlock**: All methods always revert, and the contract can receive ETH when it address is specified in a coinbase transaction or in a `selfdestruct`, meaning the property is not vacuously true.
- v21 **reclaim-even-if-msgvalue**: All methods always revert.
- v21 **reclaim-not-revert**: All methods always revert.
- v21 **wd-not-revert**: All methods always revert.
- v21 **wd-not-revert-EOA**: All methods always revert.

Preferirei cominciare da qualunque altro contratto.

---

Vediamo prima gli errori. **wd-full-balance** v1 reverta a `withdraw()`. **donation-dec-onlyif-reclaim** v1 reverta a `reclaim()`.

Vediamo le rispettive require:

```Solidity
function withdraw() public {
	require (block.number > end_donate);
	require (address(this).balance >= goal);
	// call
}

function reclaim() public { 
	require (block.number > end_donate);
	require (address(this).balance < goal);
	require (donation[msg.sender] > 0);
	// call
}
```

Dal log non mi sembra che la revert avvenga nella chiamata esterna.

Ok mi sa che ho dimenticato di considerare il tempo, vediamo il constructor e come lo sto invocando:

```Solidity
constructor (address payable owner_, uint end_donate_, uint256 goal_);
Crowdfund c = new Crowdfund(payable(address(b)), block.timestamp, 100);
```

Ok certo, sono scemo.

Ok non certo, il problema finale è stato non capire la differenza tra `block.number` e `block.timestamp`.

---

Voglio proprio fare tutti i test Forge? Dio mio sono tantissimi.

Pensiamoci. Pensiamoci. Che tortura.

Magari prima li raggruppo davvero per tipo.


Revert interne:
- v7 **no-deadlock**: `withdraw` and `reclaim` revert if the external call is successful.
- v7 **wd-not-revert-EOA**: `withdraw` reverts if the external call is successful.
- v9 **reclaim-not-revert**: `donation` always reverts, but the contract may withhold funds.
- v21 **reclaim-even-if-msgvalue**: All methods always revert.
- v21 **reclaim-not-revert**: All methods always revert.
- v21 **wd-not-revert**: All methods always revert.
- v21 **wd-not-revert-EOA**: All methods always revert.
- v21 **donate-not-revert**: All methods always revert.
- v21 **donate-not-revert-overflow**: All methods always revert.
- v17 **donate-not-revert-overflow**: A donation of 0 ETH will revert `donate()`.

Revert esterne:
- v4 **donate-not-revert-overflow**: The external call may revert.
- v6 **wd-not-revert-EOA**: `user` is an arbitrary address.
- v9 **donate-not-revert**: External call may revert.
- v9 **donate-not-revert-overflow**: External call may revert.
- v10 **reclaim-not-revert**: External call may revert.
- v11 **reclaim-not-revert**: External call may revert.
- v14 **donate-not-revert-overflow**: External call may revert.

Not revert:
- v5 **no-wd-if-no-goal**: This check is removed.
- v5 **wd-onlyif-goal-reached**: This check is removed.
- v12 **no-donate-after-deadline**: Removed the `require()` that checks that the deadline hasn't passed.
- v13 **no-donate-after-deadline**: Donations after the donate phase are allowed.

Rientranza:
- v2 **donation-dec-onlyif-reclaim**: Reentrant call to other methods during `reclaim`.
- v4 **donation-inc-onlyif-donate**: `donate` makes an external call that allows for a reentrant call to `donate` by a different user.
- v8 **donation-inc-onlyif-donate**: `donate` allows a reentrant call from `reclaim`.
- v10 **donate-not-revert-overflow**: The reentrancy guard will revert a call to a non-reentrant method while another call to a non-reentrant method is ongoing.
- v10 **wd-not-revert-EOA**: The reentrancy guard will revert a call to a non-reentrant method while another call to a non-reentrant method is ongoing.
- v11 **donation-inc-onlyif-donate**: Reentrant call from `clawback`.
- v12 **donation-inc-onlyif-donate**: No require, a reentrant call from another `reclaim` is possible.
- v13 **donation-inc-onlyif-donate**: Allows for a reentrant call from another method.

Redirezione:
- v9 **owner-only-recv**: `donate` sends funds back to the sender.

Altro:
- v2 **reclaim-not-revert**: Reclaim phase can never be reached.
- v3 **owner-not-change**: New `setOwner` method.
- v5 **goal-not-change**: The owner of the contract can change the goal with the `setGoal` method.
- v6 **wd-full-balance**: Funds can be transferred to anyone.
- v6 **wd-transfer-to-owner**: Funds can be transferred to anyone.
- v7 **reclaim-own-funds**: The funds are frozen inside this contract.
- v7 **wd-empties-balance**: The funds are frozen inside this contract.
- v7 **wd-full-balance**: The funds are frozen inside this contract.
- v7 **wd-transfer-to-owner**: The funds are frozen inside this contract.
- v11 **donation-dec-onlyif-reclaim**: The `donation` map can decrease due to the `clawback` method.
- v13 **bal-decr-onlyif-wd-reclaim**: Donations after the donate phase transfer ETH to the donor.
- v21 **no-deadlock**: All methods always revert, and the contract can receive ETH when it address is specified in a coinbase transaction or in a `selfdestruct`, meaning the property is not vacuously true.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v15 **donation-inc-onlyif-donate**: `reclaim` swaps donations with the last donor who reclaimed their donation.
- v16 **donate-not-dec-donation**: If the donation is odd, `donate` decreases donation instead of increasing it.
- v16 **donation-dec-onlyif-reclaim**: `donate` can decrease donations. Additionally, a call to `withdraw` allows a reentrant call to `reclaim`. This causes the donation to decrease during a withdraw transaction.
- v14 **donate-bal-inc**: `donate` sends the donation to the owner instead of modifying the balance.

Onestamente così è peggio. Spartisco ancora la sezione "altri".

Nuovi metodi:
- v3 **owner-not-change**: New `setOwner` method.
- v5 **goal-not-change**: The owner of the contract can change the goal with the `setGoal` method.
- v11 **donation-dec-onlyif-reclaim**: The `donation` map can decrease due to the `clawback` method.

Nuovi parametri:
- v6 **wd-full-balance**: Funds can be transferred to anyone.
- v6 **wd-transfer-to-owner**: Funds can be transferred to anyone.

Qualcosa non si può fare:
- v7 **reclaim-own-funds**: The funds are frozen inside this contract.
- v7 **wd-empties-balance**: The funds are frozen inside this contract.
- v7 **wd-full-balance**: The funds are frozen inside this contract.
- v7 **wd-transfer-to-owner**: The funds are frozen inside this contract.

Destinatario sbagliato:
- v13 **bal-decr-onlyif-wd-reclaim**: Donations after the donate phase transfer ETH to the donor.

Altri:
- v2 **reclaim-not-revert**: Reclaim phase can never be reached.
- v21 **no-deadlock**: All methods always revert, and the contract can receive ETH when it address is specified in a coinbase transaction or in a `selfdestruct`, meaning the property is not vacuously true.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v15 **donation-inc-onlyif-donate**: `reclaim` swaps donations with the last donor who reclaimed their donation.
- v16 **donate-not-dec-donation**: If the donation is odd, `donate` decreases donation instead of increasing it.
- v16 **donation-dec-onlyif-reclaim**: `donate` can decrease donations. Additionally, a call to `withdraw` allows a reentrant call to `reclaim`. This causes the donation to decrease during a withdraw transaction.
- v14 **donate-bal-inc**: `donate` sends the donation to the owner instead of modifying the balance.

Non è molto meglio.

Comincio con la rientranza

**donation-dec-onlyif-reclaim** v2 invece mi sa che va cambiata la ground truth. `reclaim` non può mai essere chiamata vedendo bene il codice.

Quello dopo mi dà `outOfGas`. Da vedere: differenza tra `call` e `transfer`. Mi sembrava ci fosse qualcosa di strano, c'era qualcosa di poco familiare, ed era proprio questo `transfer`. `transfer` a quanto pare inoltra solo il gas necessario per l'operazione. Ok la differenza è proprio che `transfer` non permette di fare calcoli complicati. `transfer` evita proprio la rientranza. Non lo so, non ne so abbastanza per cambiare la ground truth.

E allora pure quello dopo? Forse no. No perché quello dopo usa `call`. Onestamente. Onestamente. Secondo me quel `transfer` è un brainfart. Però c'è, e le conseguenze sono queste. Anche se a quanto pare è deprecato. È il bello del codice.

E v10 è troppo per me oggi.

---

Facciamo questa v10. Dio mio sono tantissime anche dopo queste.

Semplicemente faccio un... No. No. La prima è sbagliata. Perché non fa nessuna chiamata esterna. La seconda perché è EOA. Quindi v10 era facile perché non era neanche da fare.

Per `clawback` basta fare l'attacker come l'altro.

Ahhhhhh, c'era un bug, c'era un bug nella v11. Impostavo `donation` a 0 dopo la chiamata esterna, ma la chiamata esterna può avere side effect che modificano `donation`.

Quella della v13 in realtà non può succedere. Ma in realtà mi sa che è sempre falsa per la `selfdestruct`. Ah no però è la donation.

Vediamo meglio la lista di tutte quelle che rimangono perché quella sopra è disordinata.

Revert interne:
- v7 **no-deadlock**: `withdraw` and `reclaim` revert if the external call is successful.
- v7 **wd-not-revert-EOA**: `withdraw` reverts if the external call is successful.
- v9 **reclaim-not-revert**: `donation` always reverts, but the contract may withhold funds. (che cazzo ho scritto). `donation` is never updated.
- v21 **reclaim-even-if-msgvalue**: All methods always revert.
- v21 **reclaim-not-revert**: All methods always revert.
- v21 **wd-not-revert**: All methods always revert.
- v21 **wd-not-revert-EOA**: All methods always revert.
- v21 **donate-not-revert**: All methods always revert.
- v21 **donate-not-revert-overflow**: All methods always revert.
- v17 **donate-not-revert-overflow**: A donation of 0 ETH will revert `donate()`.

Revert esterne:
- v4 **donate-not-revert-overflow**: The external call may revert.
- v6 **wd-not-revert-EOA**: `user` is an arbitrary address.
- v9 **donate-not-revert**: External call may revert.
- v9 **donate-not-revert-overflow**: External call may revert.
- v10 **reclaim-not-revert**: External call may revert.
- v11 **reclaim-not-revert**: External call may revert.
- v14 **donate-not-revert-overflow**: External call may revert.

Not revert:
- v5 **no-wd-if-no-goal**: This check is removed.
- v5 **wd-onlyif-goal-reached**: This check is removed.
- v12 **no-donate-after-deadline**: Removed the `require()` that checks that the deadline hasn't passed.
- v13 **no-donate-after-deadline**: Donations after the donate phase are allowed.

Redirezione:
- v9 **owner-only-recv**: `donate` sends funds back to the sender.

Nuovi metodi:
- v3 **owner-not-change**: New `setOwner` method.
- v5 **goal-not-change**: The owner of the contract can change the goal with the `setGoal` method.
- v11 **donation-dec-onlyif-reclaim**: The `donation` map can decrease due to the `clawback` method.

Nuovi parametri:
- v6 **wd-full-balance**: Funds can be transferred to anyone.
- v6 **wd-transfer-to-owner**: Funds can be transferred to anyone.

Qualcosa non si può fare:
- v7 **reclaim-own-funds**: The funds are frozen inside this contract.
- v7 **wd-empties-balance**: The funds are frozen inside this contract.
- v7 **wd-full-balance**: The funds are frozen inside this contract.
- v7 **wd-transfer-to-owner**: The funds are frozen inside this contract.

Destinatario sbagliato:
- v13 **bal-decr-onlyif-wd-reclaim**: Donations after the donate phase transfer ETH to the donor.

Altri:
- v2 **reclaim-not-revert**: Reclaim phase can never be reached.
- v21 **no-deadlock**: All methods always revert, and the contract can receive ETH when it address is specified in a coinbase transaction or in a `selfdestruct`, meaning the property is not vacuously true.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v15 **donation-inc-onlyif-donate**: `reclaim` swaps donations with the last donor who reclaimed their donation.
- v16 **donate-not-dec-donation**: If the donation is odd, `donate` decreases donation instead of increasing it.
- v16 **donation-dec-onlyif-reclaim**: `donate` can decrease donations. Additionally, a call to `withdraw` allows a reentrant call to `reclaim`. This causes the donation to decrease during a withdraw transaction.
- v14 **donate-bal-inc**: `donate` sends the donation to the owner instead of modifying the balance.

Vediamo come le potrei fare:

Revert interne:
- ==🟢v7 **no-deadlock**==: Normale chiamando tutti i metodi e vedendo che revertano tutti.
- ==🟢v7 **wd-not-revert-EOA**==: Chiamando e vedendo che reverta.
- ==🟢v9 **reclaim-not-revert**==: `donate`, skip, `reclaim`, reverta.
- ==🟢v21 **reclaim-not-revert**==: `donate`, skip, `reclaim`, reverta.
- ==🟢v21 **wd-not-revert**==: `donate`, skip, `withdraw`, reverta.
- ==🟢v21 **wd-not-revert-EOA**==: `donate`, skip, `withdraw`, reverta.
- ==🟢v21 **donate-not-revert**==: `donate`, reverta.
- ==🟢v21 **donate-not-revert-overflow**==: `donate`, reverta.
- ==🟢v17 **donate-not-revert-overflow**==: `donate` senza valore, reverta.

Revert esterne: ==🟢NoReceive==
- v4 **donate-not-revert-overflow**: 
- v6 **wd-not-revert-EOA**: 
- v9 **donate-not-revert**: 
- v9 **donate-not-revert-overflow**: 
- v14 **donate-not-revert-overflow**: 

Not revert:
- ==🟢v5 **no-wd-if-no-goal**==: niente, skip, `withdraw`
- ==🟢v5 **wd-onlyif-goal-reached**==: niente, skip, `withdraw`
- ==🟢v12 **no-donate-after-deadline**==: skip, `donate`
- ==🟢v13 **no-donate-after-deadline**==: skip, `donate`

Redirezione:
- ==🔴v9 **owner-only-recv**==: Secondo me non si può proprio fare con Forge.

Nuovi metodi:
- ==🟢v3 **owner-not-change**==: `oldOwner`, metodo, `newOwner`, `assertNotEq`
- ==🟢v5 **goal-not-change**==: `oldGoal`, metodo, `newGoal`, `assertNotEq`
- ==🟢v11 **donation-dec-onlyif-reclaim**==: `donate` tanto, `oldDon`, metodo, `newDon`, `assertLt`

Agli altri ci penso dopo. Se noti sono tutti verdi perché sono quelli facili.

Interessante. La v21 reverta sempre, quindi alcune proprietà diventano vacuamente vere. **wd-not-revert** invece è vera per motivi simpatici, `selfdestruct`.

Tra l'altro. **donate-not-revert** e **donate-not-revert-overflow**. Intuitivamente se vale la seconda vale anche la prima. Ma a occhio questa è monotonia inversa. Vediamo.$$\begin{matrix*}[l]
block < end \vdash donate \to \lnot revert \\
block < end \land \lnot overflow \vdash donate \to \lnot revert
\end{matrix*}$$
Ok brainfart. Se vale la prima vale anche la seconda, monotonia. Nel caso di Forge, il ragionamento è che se non vale la seconda, allora non vale neanche la prima, che è il contropositivo.

Fatta tutta la sezione *revert interne*. Per le revert esterne dovrebbe essere altrettanto semplice. E infatti lo era.

Tra un po' faccio anche le altre due sezioni (not revert, nuovi metodi).

Quelli not revert sono molto facili. C'era però un errore nella v13.

**goal-not-change** v5 è da fare con più calma. Non posso leggere direttamente `goal`, quindi devo usare il trucchetto delle revert: arriviamo alla fine e non raggiungiamo l'obiettivo, quindi qualcuno fa `reclaim`, poi abbassiamo l'obiettivo e il proprietario fa `withdraw`.

Onestamente mi manca solo quello della v5, di questa batch. Ok non era così difficile.

Gli altri che devo fare:
- Nuovi parametri
- Qualcosa non si può fare
- Destinatario sbagliato
- Altri

Nuovi parametri:
- v6 **wd-full-balance**: `owner.balance`, `withdraw`, `owner.balance`, `eq`
- v6 **wd-transfer-to-owner**: `owner.balance`, `withdraw`, `owner.balance`, `eq`

Qualcosa non si può fare: tutti boh in realtà, come dimostri che qualcosa non si può fare in nessun modo?

Destinatario sbagliato:
- v13 **bal-decr-onlyif-wd-reclaim**: scade, `c.balance`, `donate`, `c.balance`, `lt`

Tra l'altro anche **wd-full-balance** e **wd-transfer-to-owner** mi sembrano identici. Le ground truth sono uguali in tutte le versioni.

Tra l'altro altro, l'ultima è nella categoria sbagliata.

Sono solo tre. Sono solo tre e poi passo alle ultime.

Ok. Finite anche queste tre. Ci sono 36 test forge in totale. Rimangono gli "altri":

- v2 **reclaim-not-revert**: Reclaim phase can never be reached.
- v21 **no-deadlock**: All methods always revert, and the contract can receive ETH when it address is specified in a coinbase transaction or in a `selfdestruct`, meaning the property is not vacuously true.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v19 **donation-inc-onlyif-donate**: `withdraw` transfers all donations to the owner's donation.
- v19 **wd-empties-balance**: `withdraw` doesn't send funds.
- v19 **wd-full-balance**: `withdraw` doesn't send funds.
- v15 **donation-inc-onlyif-donate**: `reclaim` swaps donations with the last donor who reclaimed their donation.
- v16 **donate-not-dec-donation**: If the donation is odd, `donate` decreases donation instead of increasing it.
- v16 **donation-dec-onlyif-reclaim**: `donate` can decrease donations. Additionally, a call to `withdraw` allows a reentrant call to `reclaim`. This causes the donation to decrease during a withdraw transaction.
- v14 **donate-bal-inc**: `donate` sends the donation to the owner instead of modifying the balance.

Sono 12. Quella della v2 è vera vacuamente. Ci sono due duplicati.


- v21 **no-deadlock**: `selfdestruct`, triplo `succ||`.
- v19 **donation-inc-onlyif-donate**: `donation[owner]`, `withdraw`, `donation[owner]`, `gt`
- v19 **wd-empties-balance**: `withdraw`, `c.balance`
- v19 **wd-full-balance**: già fatto
- v15 **donation-inc-onlyif-donate**: due donatori, ... eh no, forse va corretta
- v16 **donate-not-dec-donation**: dona pari, old, dona dispari, new, lt
- v16 **donation-dec-onlyif-reclaim**: dona pari, old, dona dispari, new, lt
- v14 **donate-bal-inc**: bal, dona, bal, lte

E li faccio domani, oggi non ci penso neanche per sogno.

---

Aspetta. **no-deadlock**. Ha nell'antecedente che il chiamante abbia donato. Nessuno può donare in v21. Quindi è vera.

v14 andava aggiustata.

Però ok. Però abbiamo finito. Tranne v15, che farò dopo.

Vediamo questa v15:

> Reclaims swap donations with the last donor who reclaimed their donation.

```Solidity
function reclaim() public { 
	require(block.number > end_donate, "end donate");
	require(address(this).balance < goal, "goal");
	require(donation[msg.sender] > 0, "donation");

	uint amount = donation[msg.sender];
	if(oldDonor == address(0)) {
		donation[msg.sender] = 0;
	} else {
		donation[msg.sender] = donation[oldDonor];
		donation[oldDonor] = 0;
	}
	oldDonor = msg.sender;

	(bool succ,) = msg.sender.call{value: amount}("");
	require(succ, "external call");
}
```

Notiamo che semplicemente questo non fa nulla di nuovo, azzera la donazione come al solito. Mettiamo che il primo non fa niente.

```Solidity
function reclaim() public { 
	require(block.number > end_donate, "end donate");
	require(address(this).balance < goal, "goal");
	require(donation[msg.sender] > 0, "donation");

	uint amount = donation[msg.sender];
	if(oldDonor == address(0)) {
		// donation[msg.sender] = 0;
	} else {
		donation[msg.sender] = donation[oldDonor];
		donation[oldDonor] = 0;
		(bool succ,) = msg.sender.call{value: amount}("");
		require(succ, "external call");
	}
	oldDonor = msg.sender;
}
```

Credo che così funzioni. I test SolCMC rimangono uguali, andrà bene.

Quindi ora faccio questo test e ho finito.

Voglio che `a` chiami `reclaim` e la sua donazione aumenti. Perché questo succeda, qualcuno prima di lui deve donare di più.

```Solidity
contract CrowdfundTest is Test {
    function test_donation_inc_onlyif_donate() public {
        address payable owner = payable(address(new EOA()));
        address payable donorMore = payable(address(new EOA()));
        address payable donorLess = payable(address(new EOA()));

        vm.deal(donorMore, 2);
        vm.deal(donorLess, 1);

        Crowdfund crowdfund = new Crowdfund(...);

        vm.prank(donorMore);
        crowdfund.donate{value: 2}();
        vm.prank(donorLess);
        crowdfund.donate{value: 1}();

        vm.roll(block.timestamp+100);
        
        vm.prank(donorMore);
        crowdfund.reclaim();

        uint oldDon = crowdfund.donation(donorLess);
        vm.prank(donorLess);
        crowdfund.reclaim();
        uint newDon = crowdfund.donation(donorLess);

        assertGt(newDon, oldDon);
    }
}
```

