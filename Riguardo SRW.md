---
tags:
  - hidden
---
Questo contratto ha una lista di indirizzi detti guardiani. Ci sono metodi chiamabili solo da un guardiano. In un'implementazione normale, il comportamento di questi metodi dipende dal valore della lista di indirizzi, ma in un'implementazione maliziosa il concetto di guardiano è diviso in:o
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

