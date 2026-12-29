# Aurora Sheet — Curling Club

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/kaiserslent/makefun-curling-game-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/kaiserslent/makefun-curling-game-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

An original top-down curling game for the make.fun bounty
[Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125).

You are **Ember** (coral stones) against the **Frost** club AI (blue stones):
a full match with alternating stones, hammer, ends, house scoring, guards,
draws, takeouts and sweeping with a visible brush trail.

## Play

Open `game/index.html` in a desktop browser (works offline, no network), or:

```sh
node serve.ts   # then open http://localhost:8080
```

- **Aim** with the mouse — the dotted line previews the stone's curl.
- **Weight** with the mouse wheel or W/S (Guard / Draw / Hit / Peel).
- **Curl** with A/D; stones bend more as they slow, like real ice.
- **Deliver** with click or Space, then **sweep** by holding/wiggling the
  mouse ahead of the stone to make it run farther and straighter.
- Three AI levels (Club / League / Skip), 2–8 ends, extra end on a tie,
  house-cam inset, synthesized sound (M mute, H help, P pause).

## Entry layout

- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to the
  output and writes `dossier.json` via `vendor/makefun-game.ts` (kit copy,
  unchanged).
- `game/` — the static game (single `index.html`, no dependencies).
- `screenshots/` — 4 real renders (`?shot=sweep|aim|score|menu` scenes).

Local check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
(Node.js 22.18+).

MIT licensed; all art, names and sounds are original and generated in code.
