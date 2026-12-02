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
- Incremental evaluation: material (man 100, king 180), piece-square
  tables for advancement/center/edge/back-rank guard, king centrality,
  mobility difference, endgame terms (passed men, king cornering), and
  a draw-proximity discount that converts when ahead and holds when
  behind.
- The packed `main.py` is an lzma-compressed build (allowed by the
  rules); it speaks the env protocol via `MAKEFUN_ENV_URL`
  (POST /game, POST /move).

## Local results

- Move generation verified against an independent rules port on 20,064
  random positions with zero differences.
- Official practice trials (kit env + scorer): Elo ~1,270–1,330,
  comfortably above the house baseline.
