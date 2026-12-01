# tiny-checkers engine — notes

Original checkers (8x8 English draughts) engine, Python 3.13 stdlib only,
for make.fun bounty tiny-checkers-01-run-20261201 (deadline 2026-12-08
12:00 CST, $250, 10 paid places). Bitboard alpha-beta + transposition
table + killers + history + capture quiescence, iterative deepening to a
fixed node budget (deterministic, no clock, no randomness, no model calls).
Plays the env at MAKEFUN_ENV_URL (POST /game, POST /move).

## Repo contents (this directory)
- main.py — 3436 bytes: tiny unpacker + lzma/base85 payload. Payload
  decompresses to the readable source (7666 bytes). Compression is allowed
  by the rules (payload + unpacker count toward the 4096 cap). Verified
  byte-identical on decompression.
- LICENSE — MIT. README.md — one line. NOTES.md — this file.
Readable source kept at ~/workspace/makefun-checkers-src/engine.py
(NOT in the repo — it would exceed the 8192-byte repo cap). Rebuild with
/tmp/build_compressed.py.

## Validation (grade-local, --driver process, practice trials)
- Trial-0 singles: 773 (ordering bug) -> 902 (fixed) -> 848 (2x budget)
  -> 771 (mobility term, reverted). King=200 test: 825 (no benefit).
- 3-trial run, final version: 783 / 911 / 812; MEAN Elo 835, 90%
  interval 722-948. Final COMPRESSED main.py, 1 trial: Elo 860
  (5W/13D/6L), wall 168 s — plays identically to the readable source.
- Move gen verified vs kit rules (compulsory captures, multi-jumps,
  crowning ends the move, no-move loss, 40-ply no-capture draw, 400-ply
  cap). Eval verified vs an independent reference (0 mismatches) and
  matches the house eval formula. Mean depth ~9 plies in real trial
  positions. Trial wall ~150-170 s of the 360 s clock.
- House ladder: random 0, depth-1 594, depth-2 697, depth-4 911, depth-6
  1087, depth-8 1235, nodes-125k 1385, nodes-125k+2 2022. Engine sits
  around house depth-4 level. Baseline to beat: checkers-lite, depth 7,
  man 100 / king 300 + rank bonus (Elo unpublished, est. ~950-1100, but
  no TT/quiescence so may be lower). This engine's mean 835 is likely
  near or just below the baseline — beating it is NOT assured. Top 46
  on the practice board play the 7 scored instances.

## Submit (parent agent, NOT done here)
Public GitHub repo (owner ilenium889, created after the competition
opened), commit main.py + LICENSE + README.md (+ NOTES.md optional),
run `makefun check`, submit with the makefun CLI. Transcripts REQUIRED;
bundle this build session. Limits: 1/day, 5 total; last counts.
