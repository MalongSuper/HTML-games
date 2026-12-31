# Twisty Gomoku

Five in a row with superpowers that can turn a match around. The whole game is in `gomoku.html` (HTML, CSS and JavaScript), with no frameworks, images or external libraries.

## Run it

Open `gomoku.html` in a modern browser. No installation or server is needed.

## How to play

- The board is 15 × 15. Get **five or more** stones in a row: across, down or diagonally.
- Black moves first, and players take turns placing one stone on an empty, unfrozen square.
- There are no Renju restrictions (no forbidden moves for Black).
- If no playable square is left and nobody has five, the game is a draw.

### Modes

- **Player vs Player:** two people share one screen.
- **Player vs CPU:** each new match randomly picks who starts (50/50). Whoever starts plays Black.

### Controls

| Action | Input |
|--------|-------|
| Place a stone or pick a target | Click or tap a square |
| Move the cursor | Arrow keys (with the board focused) |
| Place or pick at the cursor | Enter or Space |
| Restart | `R` or the **Restart** button |
| Back to menu | `Esc` or the **← Menu** button |

During a game, restarting or leaving asks for confirmation first.

## Superpowers

Up to three times a match, one randomly chosen player (50/50) receives a power.

| Activation | Median | Stones on the board |
|------------|--------|---------------------|
| First (about 15%) | 34 | 30–38 |
| Second (about 30%) | 68 | 64–72 |
| Third (about 50%) | 113 | 107–119 |

The exact count is drawn from each range at the start of every match and is not shown. Each activation happens only once.

| Power | Chance | Effect |
|-------|--------|--------|
| Shield: Ice Barrier | 30% | Pick a row, then a column. Both are frozen for the rest of the match. Stones already there stay and still count. |
| Removal: Piece Elimination | 30% | Pick three opponent stones to remove. |
| Swap: Piece Conversion | 20% | Pick three opponent stones and make them yours. This can win the game at once. |
| Disability: Turn Lock | 10% | The opponent skips 3 turns (47.5%), 4 turns (47.5%) or 5 turns (5%). |
| Disguise: Hidden Board | 10% | Every stone looks like the recipient's colour until the match ends, then the true board is revealed. |

- Powers can repeat, and one player can receive all of them.
- If the opponent has fewer than three stones, Removal and Swap apply to those available.
- Click a selected target again to deselect it.
- A disabled player can still receive and use a power. A second lock restarts their count.
- On a hidden board, valid targets are not highlighted.

## The CPU: Minimax

The CPU plays using the **Minimax algorithm with Alpha-Beta pruning**, written in the negamax form. It looks ahead at its own moves and your best replies, scores the resulting positions, and picks the move that leaves it best off even if you answer well.

| Technique | What it does |
|-----------|--------------|
| Immediate win / block | Takes a winning square, or blocks yours, without searching |
| Iterative deepening | Searches 1 move deep, then 2, and so on until the time limit (about 1.2 s) |
| Alpha-Beta pruning | Skips branches that cannot change the result |
| Move ordering | Tries the most promising squares first |
| Candidate limit | Considers only squares near existing stones (top 16 at the root, top 10 deeper) |
| Forced blocks | A forced reply does not use up search depth |
| Transposition table | Reuses positions already searched, using Zobrist hashing |

**Evaluation:** every possible five-square segment is scored. A segment with one colour is worth more the more stones it has. A segment with both colours, or with an empty frozen square, is worth nothing.

**With superpowers:** the CPU always reads the true board, even when it is hidden. It chooses power targets by scoring the board each choice would leave. While you are locked, it builds the line closest to five instead of searching.

The search runs in a Web Worker so the page stays responsive, or on the main thread if the browser does not allow a worker. Because of the time and candidate limits, the CPU is not a perfect player.

## Key functions

| Function | Purpose |
|----------|---------|
| `createGomokuAI()` / `choose()` | Build the CPU and return its move |
| `search()` | Recursive Minimax with Alpha-Beta pruning |
| `newGame()` | Resets the board, powers and thresholds |
| `place()` / `advance()` | Place a stone, then pass the turn and skip locked players |
| `findWinLine()` | Returns the squares of a winning line |
| `rollThresholds()` / `activate()` | Set the milestones and hand out a power |
| `usePower()` / `applyPick()` | Carry out a power and its target choices |
| `cpuMove()` / `cpuPick()` | Make the CPU's move and power choices |
| `endGame()` | Ends the match and reveals a hidden board |
| `drawBoard()` / `updatePanel()` | Draw the board and update player cards and status |
