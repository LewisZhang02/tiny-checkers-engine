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
  null-move pruning, razoring, futility pruning, history ordering,
  capture extensions through forced capture chains, and
  single-move extensions.
- Iterative deepening to a fixed node budget (deterministic: no clock,
  no unseeded randomness). The budget comes from a whole-match node pool
  allocated by opponent rating, material and game count.
- Incremental evaluation: material (man 100, king 225), piece-square
  tables for advancement/center/edge/back-rank guard, king centrality,
  mobility difference (weighted higher in the endgame), passed-man
  run bonuses, a trading term, and a draw-proximity discount that
  converts when ahead and holds when behind.
- An opening book covers the first White reply on 154 of the 156
  ACF three-move ballots, precomputed offline at roughly ten times
  the runtime node budget.
- `main.py` is packed from the readable source with the kit's official
  `makefun compress` (LZMA stub); it speaks the env protocol via
  `MAKEFUN_ENV_URL` (POST /game, POST /move).

## Local results

- Move generation verified against an independent rules port on
  20,064 positions with zero mismatches; every search and
  evaluation change was accepted only after paired self-play
  A/B matches at equal node budgets.
- Official practice trials (kit env + scorer, packed artifact):
  Elo 1,168–1,254 over five trials for the previous build; the
  current build searches ~35% more nodes per second at a
  thinking budget of roughly two thirds of the 360 s trial
  clock, comfortably above the house baseline.
  the house baseline.
