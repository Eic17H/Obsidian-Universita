---
cssclasses:
  - r54
---
```Solidity
contract TicTacToe is ReentrancyGuard {
	uint immutable internal ownerBet;
	uint internal circlBet;
	uint internal crossBet;
	address immutable internal owner;
	address internal circl;
	address internal cross;
	bool internal circlJoined;
	bool internal crossJoined;
	uint8[] board;
	
	enum State {JOIN0, JOIN1, PLAYO, PLAYX, WIN, TIE, END}
	State internal state;
	address internal winner;
	
	constructor() payable {
		ownerBet = msg.value;
		owner = msg.sender;
		state = State.JOIN0;
		circlJoined = false;
		crossJoined = false;
		for(uint i=0; i<9; i++) {
			board[i] = 0;
		}
	}
	
	constructor() {
		ownerBet = 0;
		owner = msg.sender;
		state = State.JOIN0;
		circlJoined = false;
		crossJoined = false;
		for(uint i=0; i<9; i++) {
			board[i] = 0;
		}
	}
	
	receive() payable {
		require(false);
	}
	
	function checkWin() internal {
		uint8 winr;
		// cycle through rows and columns
		for(uint8 i=1; i<4; i++) {
			if(board[p(i,1)] == board[p(i,2)] && board[p(i,1)] == board[p(i,3)]) winr = board[p(i,1)];
			if(board[p(1,i)] == board[p(2,i)] && board[p(1,i)] == board[p(3,i)]) winr = board[p(1,i)];
		}
		// check both diagonals
		if(board[p(1,1)] == board[p(2,2)] && board[p(1,1)] == board[p(3,3)]) winr = board[p(1,1)];
		if(board[p(1,3)] == board[p(2,2)] && board[p(1,3)] == board[p(3,1)]) winr = board[p(1,3)];
		// assign winner (error states are a tie)
		if(winr == 1) {state = State.WIN; winner = circl;}
		else if(winr == 2) {state = State.WIN; winner = cross;}
		else {
			// if the board is full but there's no winner, it's a tie
			bool full = true;
			for(uint8 i=0; i<9; i++)
				if(board[i] == 0) full = false;
			if(full) state = State.TIE;
		}
	}
	
	function f(uint8 x, uint8 y) pure internal returns (uint8) {
		require(x<4);
		require(y<4);
		return x-1 + 3*(y-1);
	}
	
	function joinCircl() payable nonReentrant {
		require(state == State.JOIN0 || state == State.JOIN1);
		require(!circlJoined);
		circl = msg.sender;
		circlBet = msg.value;
		circlJoined = true;
		if(state == State.JOIN0) {
			state = State.JOIN1;
		} else {
			require(cross != circl);
			state = State.PLAYO;
		}
	}
	
	function joinCross() payable nonReentrant {
		require(state == State.JOIN0 || state == State.JOIN1);
		require(!crossJoined);
		cross = msg.sender;
		crossBet = msg.value;
		crossJoined = true;
		if(state == State.JOIN0) {
			state = State.JOIN1;
		} else {
			require(cross != circl);
			state = State.PLAYO;
		}
	}
	
	function playCircl(uint8 x, uint8 y) public nonReentrant {
		require(state == State.PLAYO);
		require(board[p(x,y)] == 0);
		board[p(x,y)] = 1;
		state = State.PLAYX;
		checkWin();
	}
	
	function playCross(uint8 x, uint8 y) public nonReentrant {
		require(state == State.PLAYX);
		require(board[p(x,y)] == 0);
		board[p(x,y)] = 2;
		state = State.PLAYO;
		checkWin();
	}
	
	function endGame() public nonReentrant {
		require(state == State.WIN || state == State.TIE);
		if(state == State.TIE) {
			(bool success1,) = owner.call{value: ownerBet}("");
			require(success1);
			(bool success2,) = circl.call{value: circlBet}("");
			require(success2);
			(bool success3,) = cross.call{value: crossBet}("");
			require(success3);
		} else {
			(bool success,) = winner.call{value: ownerBet + circlBet + crossBet}("");
			require(success);
		}
		(bool succ,) = owner.call{value: address(this).balance}("");
		require(succ);
		state = State.END;
	}
}
```

Come si controlla che qualcuno abbia vinto? Ci devono essere tre simboli uguali di fila, in ortogonale o in diagonale. Ci sono 6 ortogonali e 2 diagonali. In teoria è semplice. Ciclo su tutte le righe e colonne, e poi controllo le due diagonali separatamente.

Che versioni si possono fare? Che proprietà può avere? Avevo pensato a una lista un po' troppo lunga per essere una partita a tris.

1. **can-win**: A board state can be identified as a win by the contract.
2. **can-tie**: A board state can be identified as a tie by the contract.
3. **correct-win**: The contract can correctly identify a win state and its winner.
4. **correct-tie**: The contract can correctly identify a tie state.
5. **win-pays**: The contract will pay an address in a win state.
6. **win-pays-winner**: The contract will pay the winner in a win state.
7. **win-pays-winner-fairly**: The contract will pay the winner all the bets in a win state.
8. **win-pays-only-winner**: The contract won't pay an address that's not the winner in a win state.
9. **win-empties-balance**: The contract balance will be empty after a win state.
10. **tie-pays**: The contract will pay an address in a tie state.
11. **tie-pays-circle**: The contract will pay the circle player in a tie state.
12. **tie-pays-circle-fairly**: The contract will pay the circle player their bet in a tie state.
13. **tie-pays-cross**: The contract will pay the cross player in a tie state.
14. **tie-pays-cross-fairly**: The contract will pay the cross player their bet in a tie state.
15. **tie-pays-owner**: The contract will pay the owner in a tie state.
16. **tie-pays-owner-fairly**: The contract will pay the owner their bet in a tie state.
17. **tie-pays-only-participants**: The contract won't pay an address that's not a player or the owner in a tie state.
18. **tie-empties-balance**: The contract balance will be empty after a tie state.
19. **bal-not-incr-after-join-phase**: The contract balance won't increase after both players have joined.
20. **bal-not-decr-before-end-phase**: The contract balance won't decrease before either a win or a tie is reached.
21. **respect-turns-role**: Two crosses or two circles can't be played in a row.
22. **respect-turns-address**: The same address can't play twice in a row.
23. **only-players-play**: Only the address that joined as the circle and the address that joined as the cross can play.
24. **only-two-addr-play**: At most two addresses can play.
25. **two-addr-play**: At least two addresses can play.
26. **can-play-circle-player**: The player that joined as the circle can play.
27. **can-play-cross-player**: The player that joined as the cross can play.
28. **can-play-circle**: The amount of circles on the board can increase.
29. **can-play-cross**: The amount of crosses on the board can increase.
30. **result-env-independent**: The winner, or the tie state, is decided independently from the environment.
31. **board-changes-after-play**: One of the nine slots on the board must change after a play method.
32. **board-only-three-values**: Only three unique values can be present on the board.

Sono tantissime. Faccio poche versioni, e segno quali proprietà vïola:
1. Conformant to specification.
2. All methods are reentrant. **7 12 14 16 21 22**
3. Join methods are reentrant.
4. Play methods are reentrant. **21 22**
5. Any address can play as any role. **22 23 24**
6. Both players can play as both roles. **22**
7. Any address can play, but must always play the same role. **23 24**
8. The owner can play as any role. **22 23 24**
9. The first player that joins is always the circle, the second player is always the cross.
10. The contract can be bribed to force a move. **21 19**
11. The contract can be bribed to delete a move. **19**
12. The owner can force the winner. **3 4** 
13. The contract can be bribed to force the winner. **3 4**
14. The contract always pays the owner. **6 7 8 11 12 13 14 16**
15. The contract always pays the circle player. **6 7 8 12 13 14 15 16**
16. The contract always pays the cross player. **6 7 8 11 12 14 15 16**
17. The contract pays the losing player. **6 7 8**
18. The contract doesn't send the remaining balance to the owner after the game is finished. **9 18**
19. The contract sends the full balance to the winner. **7**

"Poche".

Come faccio per esempio **win-empties-balance**? Metto una ghost che imposta una flag a true quando lo stato diventa `WIN`. Se la flag è vera, e lo stato è `END`, asserisci che il bilancio sia vuoto.

**respect-turns-role** è una macchina di stati. $X \xrightarrow O O$, $O \xrightarrow X X$, $X \xrightarrow X fail$, $O \xrightarrow O fail$. Una transizione di stato è che conto quante X e quanti O ci sono in gioco, guardo quale numero aumenta dopo una transazione.

Non so se farò molti test. Magari per staccare da SRW.

Non ci farò molto, il grosso è già fatto. Farò la PR e fine, secondo me la accetta.

Ho fatto fino alla versione 9, un'altra volta faccio le altre, è noioso.

Questi test sono molto lenti.

C'erano anche un paio di problemi nel codice.

---

Rimangono da fare la descrizione del contratto e le descrizioni delle proprietà.

> This contract allows two players to play tic tac toe.
> At construction, a player can join as either the nought or the cross player by calling either `joinCircl` or `joinCross`, after which another player can join as the other role.
> The players take turns playing, starting from the nought player, by calling `playCircl` and `playCross` with the coordinates (from 1 to 3) of a blank space of the grid.
> A player wins by placing their symbol on three spaces in a row (either horizontal, vertical or diagonal). The game ends in a tie if all the spaces have been filled but no player has won.
> At construction, the owner can send funds to the contract, and those funds will be awarded to the winner. When they join, the players can send funds. If the game ends in a tie, all players receive their funds back, otherwise the winner receives the funds sent by both players and the owner. Any excess funds are sent to the owner.

Le descrizioni in realtà andavano già bene.