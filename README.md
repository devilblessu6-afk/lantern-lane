# Lantern Lane — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/devilblessu6-afk/lantern-lane/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/devilblessu6-afk/lantern-lane/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**Lantern Lane** is a spot-the-difference picture book: two twin
pictures side by side, a few quiet changes hiding in one of them,
and a string of paper lanterns burning down overhead. Every scene
is painted in code on a single canvas — no assets, no network,
no build step.

- **Four storybook scenes** — Lantern Lane at dusk, Harbor Morning,
  Forest Cottage and The Snowy Bakery, with 7–9 differences each
  (32 in all): a crescent moon, a vanished cat, teal lighthouse
  stripes, a flipped carrot nose…
- **Click either picture** — a find rings green on both twins at
  once, with a tick badge, a floating score popup and a caption
  naming what changed.
- **Combo scoring** — chained finds pay more; a wrong tap flashes
  a red cross, shakes the pictures and costs 5 seconds.
- **Hints that help** — three per scene; a pulsing golden ring
  shows where to look, for a small score fee.
- **Beat the lanterns** — a draining timer bar, time bonuses,
  1–3 star ratings per scene, pause (P), restart (R), hint (H),
  mute (M), and synthesised WebAudio chimes that rise with your
  combo.

## Run it

```sh
# Play: open game/index.html in a desktop browser, or serve it:
python3 -m http.server 8080 --directory game
# Hand-in dossier (what make.fun's grader runs):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
