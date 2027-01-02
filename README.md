# curling-clash

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/moehamad-areza/curling-clash/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/moehamad-areza/curling-clash/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Curling Clash is a complete browser curling game: you (red) against an AI opponent (yellow) over 1, 3, or 5 ends of 8 stones each, with real curling scoring, drag aiming with a curl preview and rest-position ghost, in-turn/out-turn choice, and hold-and-rub HARD sweeping with stamina that leaves a polished brush trail and ice spray on the sheet. The AI calls its shot out loud before throwing — draw, guard, takeout, peel, freeze — so you can read its plan and answer it. On the last stone of an end (or a close final end) the game goes dramatic: a pulsing decisive-stone banner, slow motion and a heartbeat as your stone nears the house, a zooming camera, and SWEEP HARD sweeping that can carry it home. Gold rings mark every counting stone with a live distance-to-the-button label; there are stone collisions for draws, guards and takeouts, a follow camera with house inset, last-shot replay, shot callouts with confetti celebrations, three AI difficulties, and generated sound. One self-contained HTML file, no network needed, playable with mouse, touch, or keyboard.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser. To produce the entry dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
