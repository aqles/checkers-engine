# Tiny Checkers engine (round 5)

A deterministic checkers engine for the make.fun
`tiny-checkers-01-run-20261201` bounty: one Python program (`main.py`,
<= 4,096 bytes) that plays English draughts against the house
opponents. Bitboards over the 32 dark squares, negamax with PVS,
transposition table, killer/history move ordering, late-move
reduction, quiescence over forced captures, aspiration windows, and a
fixed global node budget (no clock, fully deterministic). This round
re-implements the engine fresh inside the repository (so the build
transcript reproduces it) with a 7000-node budget and a reduced
endgame multiplier, keeping the trial-0 think time safely inside the
360 s clock while clearing the 1200 Elo target.

Run it with `MAKEFUN_ENV_URL` set to the practice env URL:
`python3 main.py`.
