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

`skip` è `/time add`, `rewind` invece torna indietro.

`prank` e `startPrank` ti permettono di impersonare un indirizzo qualunque. Prendono in input un indirizzo. Il primo si applica solo alla prossima chiamata, il secondo va fermato con `stopPrank`.

#### Assert

`expectRevert` non l'ho capito.

#### Fuzzer

`assume(bool)` è come `require`.

`assumeNotRevert()` è come `require(!nextReverted)`, nel senso che si applica alla revert della chiamata che avviene dopo.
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