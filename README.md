# Checkers Engine (4 KB Python)

An 8x8 checkers (English draughts, OpenSpiel dialect) engine in `main.py` (<= 4,096 bytes, Python 3.13 stdlib only).

## Features
- 32-bit bitboard move generation and O(1) capture detection
- Iterative deepening under a fixed deterministic node budget (no wall clock in search)
- Negamax alpha-beta search with PVS, aspiration windows, LMR, single-move extension, and capture quiescence search
- Collision-free transposition table, killer moves, and history heuristic
- Evaluation: material, piece-square tables, back-rank bridge defense, mobility, trade scaling, endgame king mop-up, and 40-ply draw scaling

## License
MIT (see `LICENSE`).
