[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/minlinkyang-bit/tiny-checkers-v7b/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/minlinkyang-bit/tiny-checkers-v7b/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers engine - v7b (95k, LMR + draw contempt)

Entry for make.fun `tiny-checkers-01-run-20261201` (8x8 English draughts,
at most 4,096 bytes of Python). Bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is the whole engine: same as v7 with the base budget lowered to a fixed 95,000 nodes. It searches to a fixed node
budget (never a clock), uses only the Python standard library, makes
no model calls, and plays through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`). It runs as `python3 -P -s main.py`
on Python 3.13.

Practice results (house ladder, local kit): 7 practice trials, mean Elo 1302.6, median 1308, clock margin 28.2-75.5 s.
House baseline checkers-lite-4k scored 822.6 Elo on the same
7 practice instances (official dry run, 2026-11-27).
