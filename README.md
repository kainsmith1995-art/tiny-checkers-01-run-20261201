# Tiny checkers engine

Entry for make.fun's `tiny-checkers-01-run-20261201` bounty.

`main.py` is the packed entrypoint; `engine.py` is the readable source it was
packed from with `makefun compress`. The engine uses a 32-square bitboard,
iterative deepening to a fixed 12,000-node budget, a transposition table,
quiescence over forced captures, and evaluation terms from the public
checkers-lite reference: material (man 100, king 130), men and king
piece-square tables, and a material-proportional trade term.

Search size depends only on the position and the fixed node budget. It reads
no clock and no random seed, so replays reproduce the same moves. The packed
main.py is regenerated with `makefun compress engine.py --out main.py` whenever
the readable source changes.

License: MIT. Evaluation terms follow the MIT-licensed checkers-lite reference
engine by the make.fun team.
