# Lantern Harbor — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/c/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/vansouthrace/spot-diff-lantern-1215/rank.svg)](https://make.fun/c/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/vansouthrace/spot-diff-lantern-1215/reward.svg)](https://make.fun/c/best-spot-the-difference-game-20261215-0400)

A cozy spot-the-difference game with three original hand-drawn canvas scenes — a lantern-lit harbor at night (a cat, a gull, a crescent moon), a morning market (an OPEN sign that lies), and a garden tea party (a teapot that changes its mind) — each hiding exactly seven differences, and no accidental eighth.

Bounty: https://make.fun/bounty/best-spot-the-difference-game-20261215-0400

## Play

Open `game/index.html` in desktop Chrome. No network, no build step, no dependencies.

- Click either picture where the two scenes differ; found differences get a golden ring on both pictures.
- HUD tracks differences remaining, time, mistakes, and score.
- Three hints per level (blue dashed ring), restart, and next-scene progression.
- Keyboard: arrow keys move the crosshair, Tab switches picture, Enter/Space marks, H asks for a hint.
- Soft generated chimes via WebAudio; no audio files.

## Hand in

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Copies `game/` and `screenshots/` to the output directory and writes `dossier.json`.
