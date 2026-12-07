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
- NNUE evaluation: dual-perspective 128-input network (own/opp men and
  kings, board mirrored for Black) with 16 SCReLU hidden units,
  int3-quantized weights, and incrementally maintained accumulators.
  Trained by distillation on multi-generation self-play (teacher
  engines of successive strength) plus synthetic endgame positions,
  with quantization-aware clipping; each network generation replaced
  the previous one only after paired A/B matches at equal node
  budgets showed a clear strength gain.
- `main.py` is packed from the readable source with the kit's official
  `makefun compress` (LZMA stub); it speaks the env protocol via
  `MAKEFUN_ENV_URL` (POST /game, POST /move).

## Local results

- Move generation verified against an independent rules port on
  20,064 positions with zero mismatches; every search and
  evaluation change was accepted only after paired self-play
  A/B matches at equal node budgets.
- The final network generation scored about +36 Elo over the
  previous submitted generation across 144 paired games at
  10,000 nodes per move, and about +20 over the strongest
  intermediate generation across 240 games, at the same
  nodes-per-second and thinking budget (roughly two thirds of
  the 360 s trial clock), comfortably above the house baseline.
