# Tiny Checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/airdropjepe45-svg/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/airdropjepe45-svg/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in a single `main.py` (3,304 bytes, LZMA-packed),
Python 3.13 standard library only, entered in the
[Tiny Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
on make.fun.

## How it plays

- Bitboard move generation for English draughts (compulsory capture,
  multi-jumps, crowning ends the move).
- Negamax alpha-beta search with a fixed budget of 19,000 nodes per
  move — sized by nodes, never by the clock, so replays are identical.
- Capture and promotion extensions: forcing sequences are searched
  deeper. Late-move reductions for quiet late moves.
- Transposition table (2^18 entries) with exact/lower/upper bounds.
- Evaluation: man 100, king 175, mobility 3 per legal move, plus
  advancement and back-rank terms.

Practice trials (local grade): Elo 1284 and 1315 over two 24-game trials.
