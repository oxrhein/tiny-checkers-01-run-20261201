# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/oxrhein/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/oxrhein/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

**A bitboard alpha-beta checkers engine in under 4 KB of Python, stdlib only.**

`main.py` plays up to 24 games a trial against the house ladder through the
env at `MAKEFUN_ENV_URL`: iterative deepening with a fixed node budget per
move (fully deterministic, no clock, no randomness), a transposition table
shared across the whole trial, killer + history move ordering, principal
variation search, and a capture-only quiescence so no leaf ever has a
capture to make. Evaluation is material (man 100, king 130) plus
piece-square terms and a trade bonus that grows as pieces come off.

Practice trials (local kit, vs the house ladder): Elo 1251 / 1150 / 1104
on trials 0–2 — beats the depth-6 rung (1087) and splits games with
depth-8 (1235) and nodes-32k (1285).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=1 python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
