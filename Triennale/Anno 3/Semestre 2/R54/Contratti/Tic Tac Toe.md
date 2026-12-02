---
cssclasses:
  - r54
---
```Solidity
contract TicTacToe is ReentrancyGuard {
	uint immutable internal ownerBet;
	uint internal circleBet;
	uint internal crossBet;
	address immutable internal owner;
	address internal circle;
	address internal cross;
	bool internal circleJoined;
	bool internal crossJoined;
	uint8[] board;
	
	enum State {JOIN0, JOIN1, PLAYO, PLAYX, WIN, TIE, END};
	State internal state;
	address internal winner;
	
	constructor() payable {
		ownerBet = msg.value;
		owner = msg.sender;
		state = State.JOIN0;
		circleJoined = false;
		crossJoined = false;
		for(uint i=0; i<8; i++) {
			board[i] = 0;
		}
	}
	
	constructor() {
		ownerBet = 0;
		owner = msg.sender;
		state = State.JOIN0;
		circleJoined = false;
		crossJoined = false;
		for(uint i=0; i<8; i++) {
			board[i] = 0;
		}
	}
	
	receive() payable {
		require(false);
	}
	
	function checkWin() internal {
		// todo
		winner = address(0);
		state = state;
	}
	
	function f(uint8 x, uint8 y) pure internal returns (uint8) {
		require(x<4);
		require(y<4);
		return x-1 + 3*(y-1);
	}
	
	function joinCircle() payable nonReentrant {
		require(state == State.JOIN0 || state == State.JOIN1);
		require(!circleJoined);
		circle = msg.sender;
		circleBet = msg.value;
		circleJoined = true;
		if(state == State.JOIN0) {
			state = State.JOIN1;
		} else {
			require(cross != circle);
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
			require(cross != circle);
			state = State.PLAYO;
		}
	}
	
	function playCircle(uint8 x, uint8 y) public nonReentrant {
		require(state == State.PLAYO);
		require(board[p(x,y)] == 0);
		board[p(x,y)] = 1;
		checkWin();
	}
	
	function playCross(uint8 x, uint8 y) public nonReentrant {
		require(state == State.PLAYX);
		require(board[p(x,y)] == 0);
		board[p(x,y)] = 2;
		checkWin();
	}
	
	function endGame() public nonReentrant {
		require(state == State.WIN || state == State.TIE);
		if(state == State.TIE) {
			// pay all their bets
		} else {
			// pay winner all bets
		}
		// pay owner all balance
		state = State.END;
	}
}
```