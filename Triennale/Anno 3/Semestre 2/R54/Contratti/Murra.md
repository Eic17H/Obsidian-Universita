---
cssclasses:
  - r54
---
## Idea

Io non so se farlo questo. Ma mi fa troppo ridere.

Il costruttore non fa niente.

Macchina di stati. Un giocatore si unisce. Un altro giocatore si unisce. Entrambi devono pagare la stessa somma. Da lì in poi allora:
- Turno $x$
- `scommetti(tuoNumero, somma) payable`

No essenzialmente. Se siamo al turno $x$ e tu giochi. Non puoi giocare di nuovo nello stesso turno. Quando entrambi abbiamo giocato al turno $x$, il turno avanza.

Io posso pagare quando mando il numero. Il contratto si salva quanto ho pagato. Alla fine, il vincitore viene pagato il minimo delle due scommesse, il resto viene restituito. Quindi metti che io metto $6$ e tu metti $10$, vinco io, io prendo $12$ e tu ti riprendi $4$.

Il gioco finisce quando qualcuno perde.

Parafrasando da https://www.roccasalli.it/regolamento_morra.htm:
- `if(somma1 == tuoNumero1+tuoNumero2) win(1)`, `//`
- `require(tuoNumero <= 5)`
- `if(tuoNumero == 0) tuoNumero = 1;`
- `if(somma1 == somma2) win(none)`
- terne non le faccio
- da capire bene come scrivere le condizioni di vittoria
- molte non si applicano
- `block.number` per un timeout
- non credo di implementare gli insulti

---

## Implementazione

Vediamo i parametri del costruttore. Il punteggio al quale si vince e il tempo per un time out.

```Solidity
contract Murra is ReentrancyGuard {
	// Game parameters ==========================
	uint targetScore;
	uint timeoutLength;
	address player0;
	address player1;
	
	// Game state ===============================
	mapping(uint => uint) betAmount;
	mapping(uint => uint) score;
	mapping(uint => uint) lastPlayed;
	enum Winner = {NONE, PLAYER0, PLAYER1};
	Winner winner;
	
	// Round state
	mapping(uint => bool) played;
	mapping(uint => uint) currentPrediction;
	uint currentSum;
	
	constructor(uint targetScore_, uint timeoutLength_) public {
		targetScore = targetScore_;
		timeoutLength = timeoutLength_;
		winner = Winner.NONE;
	}
	
	receive() public payable {
		require(false);
	}
	
	// Views ===============================================
	
	// Calculate win amount
	function winAmount() internal view returns(uint) {
		if(betAmount[0] < betAmount[1]) return betAmount[0];
		return betAmount[1];
	}
	
	// Find player ID from address
	function player(address a) internal view returns(uint) {
		require(a == player0 || a == player1);
		if(a == player0) return 0;
		if(a == player1) return 1;
	}
	
	// Player actions =======================================
	
	function bet(uint hand, uint voice) external payable nonReentrant {
		// Game must not have ended
		require(winner == Winner.NONE);
	
		// Join game
		bool justJoined = true;
		if(player0 == address(0)) player0 = msg.sender;
		else if(player1 == address(0)) player1 = msg.sender;
		else justJoined = false;
		
		// Can't play twice in one round
		// player() implicitly checks that the sender is a player
		require(!played[player(msg.sender)]);
		played[player(msg.sender)] = true;
		
		// Time out
		require(justJoined || block.timestamp - lastPlayed[player(msg.sender)] <= timeoutLength);
		lastPlayed[player(msg.sender)] = block.timestamp;
		
		// Handle play
		require(hand <= 5);
		if(hand == 0) hand = 1;
		currentSum += hand;
		
		// Handle bet
		require(msg.value > 0);
		betAmount[player(msg.sender)] += msg.value;
		require(voice > 0);
		currentPrediction[player(msg.sender)] = voice;
		
		// If both players have played, the round ends
		if(played[0] && played[1])
			advanceRound();
	}
	
	// Game management =======================================
	
	// Check round win condition,
	// check game win condition,
	// advance round
	function advanceRound() internal {
		// The player that guesses correctly scores
		// Nobody scores in a tie	
		if(currentPrediction[0] == currentSum
		&& currentPrediction[1] != currentSum)
			score[0] += currentSum;			
		if(currentPrediction[1] == currentSum
		&& currentPrediction[0] != currentSum)
			score[1] += currentSum;
		
		// Reset prediction	
		currentPrediction[0] = 0;
		currentPrediction[1] = 0;
		currentSum = 0;
		played[0] = false;
		played[1] = false;
		
		// Check win condition
		if(score[0] > targetScore) winner = Winner.PLAYER0;
		if(score[1] > targetScore) winner = Winner.PLAYER1;
		
		// Check game state
		if(winner != Winner.NONE) payPlayers();
	}
	
	// At the end of the game
	function payPlayers() internal {
		// Someone must have won
		require(winner != Winner.NONE)
		
		// Find the amount to be paid
		uint amt = winAmount();
		betAmount[0] -= amt;
		betAmount[1] -= amt;
		
		// Find winner
		address winr;
		if(winner == Winner.PLAYER0) winr = player0;
		else winr = player1;
		
		// Pay winner
		(bool succ, ) = winr.call{value: amt}("");
		require(succ);
		
		// Pay players excess bet
		if(betAmount[0] > 0) {
			(bool succ0, ) = player0.call{value: betAmount[0]}("");
			require(succ0);
		}
		if(betAmount[1] > 1) {
			(bool succ1, ) = player1.call{value: betAmount[1]}("");
			require(succ1);
		}
	}
	
	// Other rules =======================================
	
	function timeout() external nonReentrant {
		// Only callable if the game hasn't ended
		require(winner == Winner.NONE);
		
		// Definition of time out
		bool timeout0 = block.timestamp - lastPlayed[0] >= timeoutLength;
		bool timeout1 = block.timestamp - lastPlayed[1] >= timeoutLength;
		require(timeout0 || timeout1)
		
		// If both players have timed out,
		// the first player that timed out loses,
		// otherwise the latest player hasn't timed out.
		winner = lastPlayed[0] < lastPlayed[1] ?
				 Winner.PLAYER1 :
				 Winner.PLAYER0;
		
		// The game has ended
		payPlayers();
	}
}
```

Alla fine l'ho fatto tutto. Speriamo che funzioni.

## Proprietà

Che proprietà può avere una cosa del genere? Non voglio fare come tris, voglio farne poche.

- **can-win-0**: The state `Winner.PLAYER0` is reachable.
- **can-win-1**: The state `Winner.PLAYER1` is reachable.
- **pay-winner**: The winner corresponding to the state is paid.
- **pay-winner-fairly**: The winner corresponding to the state is paid the correct amount.
- **pay-loser**: The loser corresponding to the state is paid if their bet is greater than the winner's bet.
- **pay-loser-fairly**: The loser corresponding to the state is paid the excess bet if their bet is greater than the winner's bet.
- **can-play**: `bet` doesn't always revert.
- **can-always-play**: If the game hasn't ended, and the player hasn't already played during this round, and the player hasn't timed out, and the hand played is at most 5, `bet` won't revert.
- **cannot-play**: `bet` can revert.
- **cannot-play-after-timeout**: `bet` will revert if the sender has timed out.
- **identify-winner**: The winner is identified correctly.

Sono già troppe. Diminuiamo.

- **can-win-0**
- **can-win-1**
- **pay-winner-fairly**
- **pay-loser-fairly**
- **can-play**: If conditions then not revert
- **cannot-play**: If not conditions then revert
- **win-timeout**: A timeout identifies the winner
- **win-score**: The score identifies the winner of the game
- **bet-score**: The correct bet awards points
- **no-tie**: The players can't both have a score above the target.

Sono già 10, possono bastare.

## Versioni

Che versioni posso fare?

1. Normale
2. Rientrante
3. Tutto reverta
4. Tutto fa niente
5. Tutto reverta e fa niente
6. Tutto fa niente e reverta se deve
7. L'eccesso va comunque al vincitore
8. Timeout infinito
9. Hai 6 dita in una mano
10. $0$ conta come $0$
11. Due somme uguali vincono entrambe
12. Vincitore invertito
13. Stai giocando a pari o dispari (la voce viene ignorata)
14. Stai giocando a morra cinese (come?)

E sono già tante. Per essere un meme va bene così.

Come le implemento? Le prime 6 sono facili.

7:
```Solidity
function winAmount() internal view returns(uint) {
	return(address(this).balance);
}
```

8:

```Solidity
constructor(uint targetScore_, uint timeoutLength_) public {
	targetScore = type(uint).max;
	timeoutLength = timeoutLength_;
	winner = Winner.NONE;
}
```

9:

```Solidity
function bet() {
	//...
	require(hand <= 6);
}
```

10: (rimuovi un pezzo)

11:

```Solidity
function advanceRound() internal {
	if(currentPrediction[0] == currentSum)
		score[0] += currentSum;			
	if(currentPrediction[1] == currentSum)
		score[1] += currentSum;
	//...
}
```

12:

```Solidity
function payPlayers() {
	//...
	address winr;
	if(winner == Winner.PLAYER1) winr = player0;
	else winr = player1;
}
```

13: il primo giocatore a unirsi è pari, l'altro è dispari, la voce viene sempre considerata come rispettivamente `0` e `1`, `hand %= 2`.

14: molto più complicato, non lo faccio ora.

## Implementazione delle proprietà

- **can-win-0**: satisfy state
- **can-win-1**: satisfy state
- **can-play**: If conditions then not revert
- **cannot-play**: If not conditions then revert
- **no-tie**: assert or le score0 max le score1 max

Abbastanza semplici.

Per **pay-fairly**, ci sono diversi approcci. Possiamo dire che tutti i pagamenti ottenuti dai giocatori vengono contati in due somme separate, e poi i pagamenti verso i giocatori vengono contati, e vedi se corrisponde alle regole. Ma viene meglio con Certora che con SolCMC.

Per **win-timeout**, se in qualunque momento è passato troppo tempo dall'ultima azione, allora asserisci che quel giocatore non sia mai il vincitore. **win-score** pure.

**bet-score** forse è semplice.

Quindi:

**can-win-0**

```Solidity
/// @custom:negate
/// @custom:invariant
function invariant() public view {
	assert(winner != Winner.PLAYER0);
}
```

```CVL
rule can_win_0 () {
	satisfy CurrentContract.winner == Murra.Winner.PLAYER0;
}
```

**can-win-1**

```Solidity
/// @custom:negate
/// @custom:invariant
function invariant() public view {
	assert(winner != Winner.PLAYER1);
}
```

```CVL
rule can_win_1 () {
	satisfy CurrentContract.winner == Murra.Winner.PLAYER1;
}
```

**can-play**

È del tipo not-revert, quindi niente SolCMC.

Eh ci sono tante require. Per ora lo semplifico.

```CVL
rule can_play () {
	env e;
	require(CurrentContract.winner == Murra.Winner.NONE);
	require(e.msg.sender == CurrentContract.player0 || e.msg.sender == CurrentContract.player1);
	require(e.block.timestamp - CurrentContract.lastPlayed[player(msg.sender)] <= CurrentContract.timeoutLength);
	mathint hand;
	require(hand => 0);
	require(hand <= 5);
	require(e.msg.value > 0);
	mathint voice;
	require(voice > 0);
	bet@withrevert(e, hand, voice);
	assert !lastReverted;
}
```

Tra l'altro non so quando usare `timestamp` e quando usare `number`.

**cannot-play**

```Solidity
/// @custom:preghost function bet
bool pre = (
	winner != Winner.NONE ||
	msg.sender != player0 && msg.sender != player1 ||
	block.timestamp - lastPlayed[player(msg.sender)] > timeoutLength ||
	msg.value == 0 ||
	hand > 5 ||
	voice == 0
)

/// @custom:postghost function bet
assert(!pre);
```

```CVL
rule cannot_play () {
	env e;
	mathint hand;
	mathint voice;
	require (
	!(CurrentContract.winner == Murra.Winner.NONE) ||
	!(e.msg.sender == CurrentContract.player0 || e.msg.sender == CurrentContract.player1) ||
	!(e.block.timestamp - CurrentContract.lastPlayed[player(msg.sender)] <= CurrentContract.timeoutLength) ||
	!(hand => 0) ||
	!(hand <= 5) ||
	!(e.msg.value > 0) ||
	!(voice > 0)
	)
	bet@withrevert(e, hand, voice);
	assert lastReverted;
}
```

**no-tie**

```Solidity
function invariant() public view {
	assert (betAmount[0] < targetScore || betAmount[1] < targetScore);
}
```

---

Ho caricato tutto su GitHub, alcune versioni le ho tolte in favore di altre. Pari o dispari e morra cinese ci sono. Le proprietà in realtà non bastano per descrivere bene il contrasto mi sa, ma non ci voglio mettere troppo impegno, è il contratto meme.

Non farò Forge per questo contratto. Secondo me basta così. È simpatico, al mio successore piacerà, e tecnicamente ha senso come contratto visto che sono comunque scommesse.

Ah già, devo fare la descrizione del contratto e rifare la descrizione delle proprietà.

---

Pensiamo alla descrizione del contratto. Prenderò come esempio Wikipedia e gli altri contratti.

> The contract involves two players. In each round, each player calls the `bet` method to play a number from one to five (with zero counting as one) and try to guess the sum of both players' hands. After the construction of the contract, two players can join by playing, after which no other address can play.
> The players can bet funds by paying the `bet` methods. If a player bets more funds than the other player, the excess is sent back at the end of the game and isn't part of their final bet. The bet of both players is sent to the winner.
> At construction, a target score is specified. After each round, if both players' prediction isn't the same, the player with the correct prediction is awarded an amount of points equal to their prediction. The winner is the first player that reaches or surpasses the target score.
> At construction, a timeout length is specified. If that amount of time has passed since a player's last action, that player can't play anymore, and the game ends with the other player winning.

Diciamo che va bene.

- **bet-not-score-same-prediction**: If both players played the same prediction, neither scores points.
- **bet-not-score-wrong-prediction**: If a player's prediction is wrong, they don't score points.
- **bet-score**: The correct prediction awards points, if both players didn't play the same prediction.
- **can-play**: If the game hasn't ended, and the player hasn't already played during this round, and the player hasn't timed out, and the hand played is at most 5, `bet` won't revert.
- **can-win-0**: The state `Winner.PLAYER0` is reachable.
- **can-win-1**: The state `Winner.PLAYER1` is reachable.
- **cannot-play-end**: If the game has ended, `bet` will revert.
- **cannot-play-five**: If the hand played is more than 5, `bet` will revert.
- **cannot-play-round**: If the sender has already played during this round, `bet` will revert.
- **cannot-play-timeout**: If the player has timed out, `bet` will revert.
- **no-tie**: The players can't both have a score above the target.
- **pay-loser-fairly**: The loser corresponding to the state is paid the excess bet if their bet is greater than the winner's bet.
- **pay-winner-fairly**: The winner corresponding to the state is paid the correct amount.
- **win-timeout**: A timeout correctly identifies the winner of the game.
- **win-score**: The score correctly identifies the winner of the game

Ah va già bene. Se il mio successore vorrà scriverle meglio faccia pure.

---

Vediamo come farle tutte.

Con SolCMC:
- **bet-not-score-same-prediction**: macchina di stati con le postghost
- **bet-not-score-wrong-prediction**: stessa cosa?
- **bet-score**: stessa cosa?
- **can-play**: boh
- **can-win-0**: fatto
- **can-win-1**: fatto
- **cannot-play-end**: postghost con un'assert
- **cannot-play-five**: postghost con un'assert
- **cannot-play-round**: postghost con un'assert?
- **cannot-play-timeout**: postghost con un'assert
- **no-tie**: fatto
- **pay-loser-fairly**: postghost?
- **pay-winner-fairly**: postghost?
- **win-timeout**: boh
- **win-score**: facile? assert nello stato finale?

Con Certora:
- **bet-not-score-same-prediction**: non so se posso fare qualche trick con lo storage e multipli ambienti, secondo me sorge il problema dello stato iniziale invalido
- **bet-not-score-wrong-prediction**: stessa cosa
- **bet-score**: stessa cosa?
- **can-play**: dovrebbe essere semplice
- **can-win-0**: fatto
- **can-win-1**: fatto
- **cannot-play-end**: facile
- **cannot-play-five**: facile
- **cannot-play-round**: boh chiama due volte e vedi se reverta?
- **cannot-play-timeout**: ehh boh c'è da vedere il codice
- **no-tie**: o l'ho fatto o è semplice
- **pay-loser-fairly**: non lo so se posso vedere lo stato del contratto e usare un hook
- **pay-winner-fairly**: uguale
- **win-timeout**: boh
- **win-score**: boh?

C'è anche da vedere quali *voglio* fare. Ora che non ho presente il codice viene male.