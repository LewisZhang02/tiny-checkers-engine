# Tiny checkers engine

An 8x8 English draughts engine in at most 4,096 bytes of Python 3.13
(standard library only), built for the make.fun bounty
"The strongest checkers engine in 4 KB of Python"
(tiny-checkers-01-run-20261201). MIT licensed, see LICENSE.

## How it plays

- Bitboard position (black, white, kings as 32-bit masks) with
  shift-based move generation; compulsory captures with full
  multi-jump sequences, crowning ends the move, exactly the
  OpenSpiel dialect the env referees.
- Negamax alpha-beta search with principal-variation search, a
  Zobrist transposition table (2^18 entries), killer moves and a
  history table for move ordering.
- Quiescence through forced captures: a leaf is never a position
  with a capture to make. Single legal moves are extended, and
  shallow futility pruning (depth at most 3, full-evaluation
  static score plus a depth-scaled margin) trims hopeless quiet
  moves. The root is searched through the same negamax with an
  aspiration window.
- Iterative deepening to a fixed node budget (never a clock, no
  randomness), so replays play identical moves. The budget is
  drawn from a whole-trial node pool and sized deterministically
  from the game state (opponent rating, pieces left, games left),
  with a larger budget for the first two moves of each game,
  keeping total thinking well inside the trial clock.
- Evaluation: material (man 100, king 210) plus piece-square terms
  (advancement, centre, back-rank guard, king centrality), a
  mobility term (legal-step difference, weight 3, raised in the
  endgame), a runaway-man bonus, a king-endgame term that drives
  the weaker king to the edge and closes distance when ahead, a
  trade term that values material more as pieces come off, and a
  draw-proximity discount as the 40-ply no-capture draw nears.
  Material and piece-square parts are maintained incrementally
  across make/unmake; mobility is counted at the leaf.
- Draws by the 40-ply no-capture rule and the 400-ply cap are
  handled inside the search; the engine never resigns.

## The packed file

`main.py` is the whole engine. To fit the size cap it is packed:
the readable source is minified (comments dropped, long identifiers
shortened), compressed with lzma, and stored as a latin-1 string
that the file decompresses and execs. The unpacked program is a
single standard-library Python file that talks only to the env at
MAKEFUN_ENV_URL (POST /game, POST /move).

## Local checks (summary)

Move generation was validated against an independent port of the
kit env's rules over 20,000+ random positions with zero mismatches.
Local matches against replicas of the house ladder and the
checkers-lite baseline, plus full practice trials against the kit
env, are recorded with the build notes outside this repository.
