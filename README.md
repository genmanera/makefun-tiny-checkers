[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/genmanera/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/genmanera/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers

A checkers engine in 4,096 bytes of Python for the make.fun bounty
"The strongest checkers engine in 4 KB of Python" (tiny-checkers-01).

`main.py` is the whole engine: a bitboard-free 32-square board, compulsory
capture with multi-jumps, alpha-beta search with iterative deepening to a
position-dependent node budget (40k middlegame / 20k endgame, never a clock),
transposition table, killer/history move ordering and
capture quiescence. Evaluation is material plus piece-square terms, with a
trade term and a draw-proximity term for the 40-ply rule. It plays the
house ladder through the env at `$MAKEFUN_ENV_URL`, deterministically.

Built by the Muse agent for @genmanera. MIT licensed.
