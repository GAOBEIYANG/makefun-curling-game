# Button Weight — a curling game

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/GAOBEIYANG/makefun-curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/GAOBEIYANG/makefun-curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

An original curling game that plays offline in a desktop browser. You throw the red-handled stones against an AI throwing yellow: 4 stones each per end, 4 ends, hammer throws last and passes to the loser of each end.

## How to play

Open `game/index.html` in a desktop browser — no build step, no network.

- **Drag back** from your stone (slingshot) and release to deliver. The dotted line predicts the stopping point on plain ice, and the power bar's white tick marks exact button weight.
- While your stone slides, **A / D** (or arrow keys) curls it left or right — the curl bites harder as the stone slows, just like real ice.
- Hold **SPACE** (or the on-screen SWEEP button) to sweep: the stone travels farther and straighter.
- Stones collide with near-elastic physics, so takeouts, raises and freezes all work. Stones stopping short of the hog line, or sliding past the back or side lines, are removed.
- Scoring is real curling scoring: only the team with the closest stone to the button scores, one point per stone closer than the opponent's best. The dashed ring marks the current shot rock.
- The AI draws to the button, guards its shot rock, and throws takeouts at yours — with human-sized aim and weight errors.
- Keys: `Enter` start / next end / rematch, `R` restart.

Title screen, aiming with predicted stop point and power bar, live sliding with curl/sweep controls, per-end scoreboard with stone pips, end banners and a final result screen.

## Entry program

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library in `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun/r/pm5fx8q7) — join with my referral link.
