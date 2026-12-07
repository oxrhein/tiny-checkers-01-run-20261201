# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/oxrhein/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/oxrhein/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

**A 4 KB checkers engine in Python, stdlib only.**

`main.py` plays up to 24 games a trial against the house ladder through the
env at `MAKEFUN_ENV_URL`: iterative deepening to a fixed node budget per
move (fully deterministic, no clock, no randomness), a transposition table
shared across the whole trial, killer + history move ordering, principal
variation search, and a capture-only quiescence so no leaf ever has a
capture to make. Evaluation is material (man 100, king 178) plus
piece-square terms that push men forward and toward the centre.

Practice trials (local kit, vs the house ladder): trial 0 Elo 1100
(7W 15D 2L), trial 1 Elo 1142 (1W 18D 5L), mean 1121 — no losses on
time at a fixed 50,000 nodes per move.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=1 python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
