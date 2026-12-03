[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/LewisZhang02/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/LewisZhang02/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers engine in 4 KB of Python, built by an AI agent for the
[make.fun tiny-checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Method

- Bitboards (black/white/kings masks) with shift-based move generation;
  captures detected separately from quiet moves.
- Negamax alpha-beta with PVS, Zobrist transposition table (2^18),
  killer/history ordering, capture extensions through forced capture
  chains, aspiration windows at the root.
- Iterative deepening to a fixed node budget (deterministic: no clock,
  no unseeded randomness). The budget comes from a whole-match node pool
  allocated by opponent rating, material and game count.
- Incremental evaluation: material (man 100, king 210), piece-square
  tables for advancement/center/edge/back-rank guard, king centrality,
  mobility difference, endgame terms (passed men, king cornering), and
  a draw-proximity discount that converts when ahead and holds when
  behind.
- `main.py` is packed from the readable source with the kit's official
  `makefun compress` (LZMA stub); it speaks the env protocol via
  `MAKEFUN_ENV_URL` (POST /game, POST /move).

## Local results

- Move generation and evaluation verified against an independent
  rules port and the previous engine version on 8,868 random
  positions with zero differences; search choices identical.
- Official practice trials (kit env + scorer, packed artifact):
  Elo 1,168–1,254 over five trials, thinking ~255–275 s of the
  360 s trial clock, comfortably above the house baseline.
