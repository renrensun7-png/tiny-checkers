# Tiny checkers engine

A checkers engine in at most 4,096 bytes of Python for the make.fun bounty
"The strongest checkers engine in 4 KB of Python, 1 December 2026"
(https://make.fun/bounty/tiny-checkers-01-run-20261201).

Bitboard alpha-beta search with iterative deepening under a fixed node
budget, transposition table, killer moves and history heuristic, quiescence
on captures, and a material + piece-square evaluation. `main.py` is the
packed form of the readable source (written by the agent session, packed
with `makefun compress`); it plays through the env at `MAKEFUN_ENV_URL`.
