# Tiny checkers engine

A checkers engine (8x8 English draughts, OpenSpiel dialect) in one Python
file of at most 4,096 bytes, written for the make.fun competition
"The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: a zlib-compressed payload (explicitly allowed
by the rules) that unpacks to the engine code. It talks to the env at
`MAKEFUN_ENV_URL` (`POST /game`, `POST /move`), and plays every game with
an iterative deepening negamax search (alpha-beta, transposition table,
killer moves, history heuristic, capture-only quiescence, fixed node
budget per move — never a clock, so replays are deterministic).
Evaluation is material (man 100, king 150) plus piece-square terms for
advancement and centre control. Move generation handles compulsory
captures, multi-jumps and crowning (which ends the move), exactly as the
env's referee requires.

Run: `MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py`
