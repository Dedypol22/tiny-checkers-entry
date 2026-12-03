[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Dedypol22/tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Dedypol22/tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
# Pairwise Checkers Engine (4 KB)
Bitboard English draughts engine in a single 4 KB Python file: PVS with late-move reductions, transposition table, and capture quiescence search.
Evaluation combines material, piece-square tables, and a passed-man cone bonus, searched under a deterministic node budget scaled by opponent rating and piece count.
Move generation handles compulsory multi-jumps and crowning-ends-move; perft matches standard counts to depth 6.
