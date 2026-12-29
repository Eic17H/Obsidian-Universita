## Descrizione del contratto

Questo contratto consente al proprietario di effettuare chiamate esterne tramite il contratto stesso anziché direttamente, invocando il metodo `executeExternalTx()` e passando l’indirizzo del destinatario, un importo in ether e dati arbitrari.

Il contratto accetta chiamate da due categorie di indirizzi: il proprietario e i guardiani. Il proprietario è l’indirizzo autorizzato a eseguire chiamate esterne e a gestire la lista dei guardiani senza che la transazione vada in _revert_. I guardiani sono gli indirizzi autorizzati ad eleggere un nuovo proprietario senza che i relativi metodi vadano in *revert*. Il contratto memorizza l'indirizzo del proprietario e le hash degli indirizzi dei guardiani sotto forma di mappa.

Il proprietario del contratto può essere cambiato tramite il processo di *recovery*. Il processo inizia quando un guardiano invoca `initiateRecovery()`, passando l'indirizzo del nuovo proprietario proposto. Questo mette il contratto nello stato di *recovery*. In questo stato, altri guardiani possono invocare `supportRecovery()` passando lo stesso indirizzo per indicare il proprio consenso. Una volta che una quantità sufficiente di guardiani, come definito da una soglia, hanno espresso il loro supporto, qualunque guardiano può invocare `executeRecovery()` per terminare lo stato di *recovery* e cambiare il proprietario del contratto. Qualunque guardiano può terminare il processo senza cambiare proprietario invocando il metodo `cancelRecovery()`.

Il proprietario può gestire la lista dei guardiani rimuovendo guardiani compromessi o malevoli. Il proprietario inizia il processo di rimozione chiamando `initiateGuardianRemoval()` passando l'hash dell'indirizzo del guardiano. Dopo tre giorni, il proprietario può chiamare `executeGuardianRemoval()` passando l'hash dell'indirizzo del guardiano da rimuovere e l'hash dell'indirizzo del nuovo guardiano che ne prenderà il posto. La rimozione di un guardiano può essere annullata con `cancelGuardianRemoval()`.

Alla costruzione, vengono passati la lista di guardiani sotto forma di lista di hash dei loro indirizzi, e la soglia di guardiani del processo di *recovery*. Il mittente diventa il proprietario.

## Descrizione delle proprietà

#todo: descrizione del dualismo variabile-comportamento

#todo: tutte le proprietà (una volta ultimate)

## Versioni

#todo