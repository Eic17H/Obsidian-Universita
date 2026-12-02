---
cssclasses:
  - r54
---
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

