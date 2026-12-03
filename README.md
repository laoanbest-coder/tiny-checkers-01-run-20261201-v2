# Tiny Checkers v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/laoanbest-coder/tiny-checkers-01-run-20261201-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/laoanbest-coder/tiny-checkers-01-run-20261201-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A fresh 64-bit bitboard checkers engine in 4 KB of Python for make.fun's
tiny-checkers-01-run-20261201 bounty. Alpha-beta with a transposition
table, iterative deepening to a fixed 20,000-node budget per move, PVS with
late-move reductions, capture quiescence, and move ordering (TT move /
captures by victim / crowning / killers / history). Eval: man 100, king 175,
piece-square terms (advancement, centre, back-rank guard) plus an endgame
material term. Deterministic: fixed nodes, no clock, no randomness.

`main.py` is the packed form (kit `makefun compress`, stdlib only); it
unpacks to the same engine. Local practice trial-0 (packed main.py):
Elo 1230 (2W/18D/4L) and 1138 (4W/13D/7L) over two runs, mean 1184 —
v1's local practice was Elo 1175 (5W/18D/1L). Think ~208s of the 360s
trial clock, max move ~0.42s, no illegal moves or crashes. Full numbers
in STATUS-v2.md.

## License

MIT — see `LICENSE`.
