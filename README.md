# Tiny Checkers Engine

A checkers engine in 4 KB of Python: bitboard negamax with alpha-beta, a transposition table, quiescence search and a mobility-aware evaluation, playing the house ladder on make.fun.

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fatarichi/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fatarichi/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

`main.py` is the packed entrypoint: an LZMA payload made with `makefun compress`. It plays through `MAKEFUN_ENV_URL` and searches to a fixed node budget, never a clock.

## Design

- 32-square bitboards (one integer per piece type), recursive multi-jump generation with crowning ending the jump.
- Negamax with alpha-beta, a transposition table, killer/history move ordering, principal-variation search, aspiration windows and late-move reductions.
- Quiescence search past the horizon; compulsory captures are searched, never stood pat.
- Evaluation: material, piece-square tables, mobility (room to move), back-rank guard and trading when ahead.
- Iterative deepening to a fixed node budget per move, so replays play the same moves.
