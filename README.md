# sunset-kart-grand-prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/hermawan-be/sunset-kart-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/hermawan-be/sunset-kart-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Sunset Kart Grand Prix — a complete kart racer in one self-contained HTML file. Eight karts line up on a coastal spline circuit at golden hour: race three laps against seven named AI rivals, grab item boxes for a boost mushroom, a shell or a banana, collect coins, drift through the bends and release for a boost, and cross the chequered line first. Chase-view pseudo-3D with kerbs, palms, balloons and a start gantry; HUD with position, lap counter, race timer, best lap, live standings, minimap, item slot and speedometer; procedural engine and jingle sound; keyboard, mouse-drag and touch controls. No libraries, no network, no build step.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 and press Enter. Drive with the arrow keys or WASD, hold SHIFT while steering to drift (release for a boost), use your item with SPACE, pause with P, sound with M, restart with R — or drag to steer, with on-screen buttons on touch screens.

To produce the grader dossier instead:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=k6xrn43v&utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
