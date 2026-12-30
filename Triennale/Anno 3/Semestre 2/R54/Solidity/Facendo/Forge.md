---
cssclasses:
  - r54
---
La cosa bella di Forge è che puoi fare chiamate da indirizzi diversi. Forge si usa per scrivere controesempi per singole versioni.

Risorse:
- https://www.getfoundry.sh/introduction/getting-started
- https://book.getfoundry.sh/reference/config/?highlight=format
- https://updraft.cyfrin.io/courses/foundry/foundry-fund-me/introduction

## Imparando
### Struttura di un test

Questi sono veri e propri test. Io chiamo test quelli di Certora e SolCMC, ma lì il codice del contratto non viene eseguito, qui sì.

Il nome del file deve finire con `.t.sol`.

Dobbiamo importare due cose: la libreria standard di Forge e il contratto che vogliamo testare:

```Solidity
import {Test} from "forge-std/Test.sol";
import {Escrow} from "../versions/Escrow_v1.sol"
```

E poi facciamo un contratto che eredita da `Test` e contiene il codice del nostro test.

```Solidity
contract IlMioTest is Test {
	Escrow contratto;

	function setUp() public {
		contratto = new Escrow();
	}
	
	function test_metodo(uint x) public {
		contratto.metodo(x);
		assertEq(contratto.attributo, 56)
	}
}
```

Il metodo `setUp` è abbastanza autoesplicativo, viene chiamato all'inizio del test.

I metodi di test, i cui identificatori iniziano con `test`, vengono eseguiti con [[Fuzzing|fuzzing]] dei parametri. `assertEq` asserisce che i parametri siano uguali.

I metodi il cui identificatore inizia con `testFail` falliscono sempre, perché un tempo indicavano un tipo di test che adesso è deprecato.

Al posto di `require(bool)` usiamo `vm.assume(bool)`. Possiamo anche usare `bound()` per clampare i valori: `bound(a,b,c)` restituisce `b` se `a<b`, `c` se `a>c`, e `a` altrimenti.

### Altri tipi di test

I metodi il cui nome inizia con `table` sono test che funzionano in modo diverso. Però non li ho capiti.

E poi ce ne sono molti altri come quelli simbolici ma farò finta di niente per ora.

### Cheadcodes

Bartoletti li ha chiamati "superpoteri". [Risorse](https://www.getfoundry.sh/introduction/getting-started). Sono metodi del contratto `vm`, quindi il comando `warp` si chiama con `vm.warp()`.

Ci sono diversi tipi di cheat che modificano cose diverse. Per mia utilità personale ne ricondurrò alcuni ai comandi di Minecraft.

#### Ambiente

`warp` e `roll` sono come `/time set`, impostano rispettivamente il timestamp e il blocco al valore del parametro.

`skip` è `/time add`, `rewind` invece torna indietro. Mi sa che questo è `skip` e non `vm.skip`.

`prank` e `startPrank` ti permettono di impersonare un indirizzo qualunque. Prendono in input un indirizzo. Il primo si applica solo alla prossima chiamata, il secondo va fermato con `stopPrank`.

#### Assert

`expectRevert` non l'ho capito.

#### Fuzzer

`assume(bool)` è come `require`.

`assumeNotRevert()` è come `require(!nextReverted)`, nel senso che si applica alla revert della chiamata che avviene dopo.

#### Bilanci

`deal(uint)` è come `/give`.
## Provando

Come lo posso fare per [[Vesting Wallet]]?

```Solidity
contract LinearTest is Test {
	VestingWallet wallet;
	address owner;
	uint end;
	
	function setUp(address o, uint64 d, uint64 a) public {
		owner = o;
		end = d+a;
		wallet = new VestingWallet{value: a}(o, block.timestamp, d);
	}
	
	function test_linear(uint64 s, uint64 r, uint c) {
		uint a = releasable();
		vm.skip(s);
		vm.assume(block.timestamp < end);
		uint b = releasable();
		vm.skip(r);
		vm.assume(block.timestamp < end);
		uint c = releasable();
		uint d1 = b-a;
		uint d2 = c-b;
		vm.assume(d1 == c*s);
		assertEq(d2 == c*r);
	}
}
```

Ci sarà qualcosa di sbagliato di sicuro. I parametri di `setUp` vengono fuzzati? Secondo me no. E quindi li sposto nel test. Vedo che nella repo `setUp` è vuota.

```Solidity
contract LinearTest is Test {
	VestingWallet wallet;
	address owner;
	uint end;
	
	function setUp() public {
	}
	
	function test_linear(address o, uint64 d, uint64 a, uint64 s, uint64 r, uint c) {
		owner = o;
		end = d+a;
		wallet = new VestingWallet{value: a}(o, block.timestamp, d);
		
		vm.prank(o);
		uint a = wallet.releasable();
		vm.skip(s);
		vm.assume(block.timestamp < end);
		uint b = wallet.releasable();
		vm.skip(r);
		vm.assume(block.timestamp < end);
		uint c = wallet.releasable();
		uint d1 = b-a;
		uint d2 = c-b;
		vm.assume(d1 == c*s);
		assertEq(d2 == c*r);
	}
}
```

C'erano anche altri errori evidenti. Adesso ripulisco il codice e faccio altre correzioni.

```Solidity
contract LinearTest is Test {
	
	function setUp() public {
	}
	
	function test_linear(
		address owner,
		uint64 duration,
		uint64 allocation,
		uint64 skip1,
		uint64 skip2,
		uint con
	) {
		vm.assume(uint256(skip1)+uint256(skip2) < uint256(duration));
		vm.assume(duration > 0);
		vm.assume(allocation > 0);
		vm.assume(skip1 > 0);
		vm.assume(skip2 > 0);
	
		uint end = duration+block.timestamp;
		wallet = new VestingWallet
			{value: allocation}
			(owner, block.timestamp, duration);
		
		vm.startPrank(owner);
		
		uint a = wallet.releasable();
		
		vm.skip(skip1);
		uint b = wallet.releasable();
		
		vm.skip(skip2);
		uint c = wallet.releasable();
		
		uint d1 = b-a;
		uint d2 = c-b;
		vm.assume(d1 == con*skip1);
		assertEq(d2, con*skip2);
		
		vm.stopPrank();
	}
}
```

Non so se mi conviene invece farla con `release()` invece di `releasable()`.

Così Forge *trova* controesempi, ma mi pare che Bartoletti avesse detto che con Forge *scrivo* controesempi. Sicuramente quello che ho scritto ha senso, ma magari potrei direttamente dare io il valore ai parametri anziché farli fuzzare.

Devo ricordarmi che un test è per una versione, quindi non devo preoccuparmi di tutti i possibili tipi eccetera.

## Farlo per i contratti

Comincio dalle proprietà che sono false nella v1 di ciascun contratto.

Crowdfund:
- **donate-not-revert**: overflow di `donation`
- **donation-dec-onlyif-reclaim**: rientranza di `reclaim` e `withdraw`
- **donation-inc-onlyif-donate**: rientranza di `donate` da due mittenti
- **exists-unique-donation-change**: rientranza di `donate` da due mittenti, o `donate` con valore `0`
- **no-deadlock**: il mittente non ha `receive`
- **no-receive-after-deadline**: inviare tramite `receive`
- **owner-only-recv**: normale chiamata a `reclaim`
- **reclaim-even-if-msgvalue**: autoesplicativo
- **reclaim-not-revert**: mittente senza `receive`
- **reclaim-own-funds**: redirezione
- **wd-empties-balance**: invio di soldi durante `withdraw`
- **wd-full-balance**: proprietario redirige
- **wd-not-revert**: proprietario senza `receive`
- **wd-transfer-to-owner**: proprietario redirige

Per i controesempi di tipo "redirige" o "non riceve", posso chiamare il costruttore o certi metodi prankando da questi contratti:

```Solidity
contract NoReceive {
	receive() {
		require(false);
	}
}
```

```Solidity
contract Redirect {
	address owner;
	receive() {
		owner.call{value: msg.value}("");
	}
}
```


Devo invece vedere come fare la rientranza.

Ok a quanto pare non l'avevo capita bene. Quello che significa davvero è che io posso avere un contratto che. Allora metti che io ho il mio contratto questo qua:

```Solidity
contract Vittima {
	mapping(address => bool) ricevuto;
	
	function ricevi() public payable {
		require(!ricevuto[msg.sender]);
		(bool success,) = msg.sender.call{value = 1};
		require(success);
	}
}
```

Quel `call` chiama un metodo del mittente. Diciamo che il mio mittente è quello:

```Solidity
contract Colpevole {
	uint facendo;
	receive() public payable {
		require(facendo < 3);
		facendo += 1;
		(bool success,) = msg.sender.ricevi();
		require(success);
		facendo -= 1;
	}
}
```

Adesso `Vittima.ricevi()`, se chiamata da `Colpevole`, è ricorsiva. questa è la rientranza.

Quindi quando dico "rientranza di `reclaim` e `withdraw`" intendo che il proprietario quando riceve soldi da `withdraw`... No, non ha senso. L'idea è che il proprietario fa una chiamata a un altro contratto che chiama `reclaim`, quindi sarebbe:
```Solidity
Proprietario.frega() {
	Crowdfund.withdraw() {
		Proprietario.receive() {
			Terzo.frega() {
				Crowdfund.reclaim() {
					Terzo.receive() {
						require(true);
					}
				}
			}
		}
	}
}
```

E invece no, perché hanno require diverse. Quello che invece dovrei fare è `donate` al posto di `withdraw`.

---

Quindi faccio:

```Solidity
contract Counterexample {
	
	constructor() public {
	}
	
	receive() public payable {
		bool (success,) = msg.sender.donate{value: address(this).balance}("");
		require(success);
	}
	
	function dothing(address a) {
		bool (success,) = a.withdraw();
		require(success);
	}
}
```

---

Ok la cosa particolare di Forge è che devi davvero seguire le istruzioni scritte nel readme.

Inoltre mi sa che li devo fare al contrario, cioè `assert(!ok)`. E invece no. Non lo so.

Con HTLC passano tutti, quindi sì.

Ma allora non capisco. Perché va al contrario. Un'assert fallisce se c'è un esempio che la fa fallire. Ma quindi significa che si applica demorgan. Quindi un singolo esempio che segue la regola fa fallire l'assert. Ma non è ciò che vogliamo.

> Incorrect PoCs (not showing a property violation) will result in assertion violations, and displayed in red.

E non capisco affatto.

![[Pasted image 20261208211438.png]]

Molto figo il debug. Non ci capisco niente.

**IMPORTANTE IMPORTANTISSIMO** `startPrank`.

![[Pasted image 20261208213840.png]]

Che roba.
La selfdestruct è deprecata. Non so che dire.

---

Ok si può usare Forge con github.dev.

Se faccio le cose di Python, non sarebbe male fare uno script `run_forge_simple.py`. Per comodità. Che inizializza pure la cartella se non lo è già. E magari un comando per installare Forge con un comando solo:

```Bash
mkdir tempForge && cd tempForge && curl -L https://foundry.paradigm.xyz | bash && export PATH="$PATH:/home/codespace/.foundry/bin" && foundryup && cd .. && rm -rf ./tempForge
```

Da rivedere la differenza tra `block.number` e `block.timestamp`.

---

Quando si fa `vm.load`, i campi `immutable` non occupano slot.

```Solidity
bytes32 var = vm.load(address(contratto), bytes32(uint256(SLOT)));
```

I campi immutabili privati non si possono leggere direttamente. Sono nel bytecode, ma il bytecode varia a seconda del compilatore.

---

C'è un modo migliore per usaren `vm.load`. In particolare, un modo migliore per sapere il valore di `SLOT`. Se la variabile che vuoi leggere è `var`, devi fare:

```Solidity
keccak256(abi.encode(vm.getStorageSlot(address(contratto), "var")))
```

Se invece vuoi leggere una mappa, allora:

```Solidity
keccak256(abi.encode(CHIAVE, vm.getStorageSlot(address(contratto), "mappa")))
```

Questo funziona solo se lo giri con la flag `--extra-output storageLayout`, cosa che in questo progetto non si fa.

Però in realtà mi sa che non ho capito niente e questo è tutto falso.

---

`setUp()` non può avere parametri.

Per leggere una mappa:
```Solidity
bytes32 slot = keccak256(abi.encode(CHIAVE, uint256(INDICE)));
vm.load(address(CONTRATTO), slot);
```