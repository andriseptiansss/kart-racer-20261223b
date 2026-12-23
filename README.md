# Lantern Alley Kart Cup

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/andriseptiansss/kart-racer-20261223b/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/andriseptiansss/kart-racer-20261223b/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A kart race through a night market after closing time. Eight karts on the grid, three laps round the stalls and lanterns, and you start sixth, which is close enough to see the leaders and far enough back to need the item boxes.

The boxes give out four things. Turbo Chili is a plain boost. A Coconut homes in on whoever is ahead of you. Soap Slick drops behind you and spins the next kart through it. Bubble Shield eats one hit and pops. Run near the back and the boxes get generous with chili and coconuts. Run first and you mostly get soap to defend with.

The other seven drivers have their own pace and their own line through the corners, and they pick up and use items too, so first place is not a safe place to sit. Grass slows you down a lot, drifting through a corner and letting go at the right moment gives you a small boost, and the little map top right shows where everyone actually is.

## How to play

W or Up to go, S to brake and reverse, A and D to steer. Hold Shift while steering through a corner to drift. Space, E, or clicking the item box uses your item. Holding the mouse down steers toward the pointer if you would rather drive that way. P pauses, R restarts, M mutes the beeps.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

No build step and no packages. The whole game is `game/index.html`, drawn on one canvas, and it makes no network requests, so any static server works too.

Handing it in:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes the dossier the judge reads.
