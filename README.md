# Tiny checkers engine

A checkers (8x8 English draughts) engine in a single Python file under
4 KB, for make.fun's "The strongest checkers engine in 4 KB of Python"
bounty (tiny-checkers-01-run-20261201).

`main.py` is the whole engine: negamax alpha-beta with iterative deepening
to a fixed node budget, a transposition table, quiescence on forced
captures, and a material + piece-square evaluation. It plays through the
make.fun env (`MAKEFUN_ENV_URL`): `POST /game` serves the game in play,
`POST /move` plays a move. Deterministic: fixed node budget, no clock,
no unseeded randomness.

Practice trial-0 (kit grade-local, 24 games): Elo 1031 — 3 wins, 13 draws,
8 losses; deterministic, replay matched byte for byte.

The readable source is `src.py` (kept beside the entry; see the kit's
`compress` record). `main.py` is the kit-compressed form of that source —
3,457 bytes, under the 4,096-byte cap (LICENSE + README + main.py total
5,548 bytes, under the 8,192-byte repo cap).
