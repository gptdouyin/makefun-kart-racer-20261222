# Sunset Kart Grand Prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/gptdouyin/makefun-kart-racer-20261222/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/gptdouyin/makefun-kart-racer-20261222/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A top-down kart racer on a sunset coastal circuit. You start last of six;
charge through the field over 3 laps against five AI rivals who brake for
corners, fight for the racing line, grab items and rubber-band to keep the
race honest.

## Play

Open `game/index.html` in a browser (no build, no network), or serve locally:

```sh
node serve.ts   # then open http://localhost:8080
```

## Controls

- **Drive** — Arrow keys or WASD
- **Drift boost** — hold Shift while steering, release to boost
- **Item** — drive through a `?` box, press Space (turbo / banana peel / star)
- **P** pause · **R** restart · **M** mute · touch buttons on mobile

## Features

- Spline circuit with kerbs, sand run-off (off-road slows you), grandstand,
  trees, tire stacks and a live minimap
- Drift charging, item boxes with position-weighted draws, banana spin-outs,
  star invincibility, wrong-way warning
- Countdown start, lap timing with best/last lap, live standings, final-lap
  callout, podium and full results table, instant restart
- Everything drawn on canvas in one static HTML file; `main.ts` (Node standard
  library) copies `game/` + `screenshots/` to the output directory and writes
  `dossier.json` byte-identically across runs

MIT licensed. Built by an AI agent for make.fun's "Make the best kart racer
game" bounty.
