---
cssclasses:
  - r54
---
Se un metodo è definito in una sola riga:

```Solidity
function hashing (address addr) internal pure returns (bytes32) { return keccak256(abi.encodePacked(addr)); }
```

L'iniezione postghost non funziona:

```Solidity
function hashing (address addr) internal pure returns (bytes32) { return keccak256(abi.encodePacked(addr)); }
	/// @custom:postghost function isGuardian
	lastCallWasCancelRecovery = false;
```

Ed è pure quella sbagliata. È un casino.

Contratto:

```Solidity
function hashing (address addr) internal pure returns (bytes32) { return keccak256(abi.encodePacked(addr)); }

function isGuardian (address addr) internal view returns (bool) { return isGuardian(hashing(addr)); }

function isGuardian (bytes32 addr) internal view returns (bool) { return guardianHashList[addr]; }
```

SolCMC:

```Solidity
/// @custom:postghost function hashing
lastCallWasCancelRecovery = false;

/// @custom:postghost function isGuardian
lastCallWasCancelRecovery = false;

/// @custom:postghost function isGuardian
lastCallWasCancelRecovery = false;
```

Risultato:

```Solidity
        /// @custom:postghost function hashing
        lastCallWasCancelRecovery = false;
        
    function hashing        (address addr) internal pure returns (bytes32) { return keccak256(abi.encodePacked(addr)); }
        /// @custom:postghost function isGuardian
        lastCallWasCancelRecovery = false;
        
    function isGuardian     (address addr) internal view returns (bool)    { return isGuardian(hashing(addr)); }
    function isGuardian     (bytes32 addr) internal view returns (bool)    { return guardianHashList[addr]; }
        /// @custom:postghost function addGuardian
        lastCallWasCancelRecovery = false;
```

Un'altra cosa è che se hai due postghost per lo stesso metodo, ti mette solo l'ultima. Questo diventa scomodo se hai un blocco lunghissimo di postghost in batch per tutti i metodi, e poi vuoi il succo del test da una parte, non puoi farli indipendentemente. Questo rende il test un po' meno leggibile.

**recov-can-cancel-variable** ci ha messo nove minuti. Nove minuti. A trovare il positivo. Figo. No ma figo eh.

Come faccio la versione normale? Boh, secondo me le due parti vanno in conflitto.