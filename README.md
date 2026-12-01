# MILO Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tranvanheocon1993-bit/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tranvanheocon1993-bit/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for `tiny-checkers-01-run-20261201` on make.fun. It plays the house ladder through the env and aims to beat the checkers-lite baseline.

## How it works

- **Bitboards:** three Python ints (black, white, kings) with precomputed step/jump tables.
- **Search:** negamax alpha-beta with iterative deepening to a fixed node budget (never a clock), a transposition table, killer + history move ordering, and capture-only quiescence.
- **Evaluation:** material (man 100, king 175) plus piece-square terms and a trade bonus when ahead.
- **Deterministic:** every move comes from the position and a fixed node count, so a replay plays the same game.

`main.py` is the whole engine, packed from the readable `engine.py` with `makefun compress`. It reads only the env at `MAKEFUN_ENV_URL`, makes no model calls, and imports only the standard library.
