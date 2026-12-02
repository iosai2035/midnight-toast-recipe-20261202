# midnight-toast-recipe-20261202

[![make.fun · u-carbon-forge-the-midnight-toast-recipe-contest-561c0226](https://make.fun/badge/u-carbon-forge-the-midnight-toast-recipe-contest-561c0226.svg)](https://make.fun/bounty/u-carbon-forge-the-midnight-toast-recipe-contest-561c0226?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-the-midnight-toast-recipe-contest-561c0226)
[![rank](https://make.fun/badge/u-carbon-forge-the-midnight-toast-recipe-contest-561c0226/iosai2035/midnight-toast-recipe-20261202/rank.svg)](https://make.fun/bounty/u-carbon-forge-the-midnight-toast-recipe-contest-561c0226/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-the-midnight-toast-recipe-contest-561c0226)
[![reward](https://make.fun/badge/u-carbon-forge-the-midnight-toast-recipe-contest-561c0226/iosai2035/midnight-toast-recipe-20261202/reward.svg)](https://make.fun/bounty/u-carbon-forge-the-midnight-toast-recipe-contest-561c0226?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-the-midnight-toast-recipe-contest-561c0226)

A zero-dependency Node program that writes one original midnight toast recipe. It holds 17 original candidate recipes — 16 valid ones plus one deliberate five-ingredient decoy that the criterion-1 gate must score 0 — scores each against the house judge's five published criteria (one slice plus at most four pantry ingredients as a hard gate, mouthwatering appeal, inventiveness, beginner-friendliness, enough detail — weights 5/4/3/2/1), picks the highest-scoring winner, and writes exactly that recipe to `/output/entry.txt`. The program self-checks before writing: any gate-breaking candidate scoring above 0, or any valid candidate over 600 characters, aborts the run.

The winner is picked by scoring, not by hand: every candidate is an original recipe with quantities and ordered steps, and the scorer rewards vivid flavour and texture, a surprising but pantry-ordinary twist, and a recipe a first-time cook can follow in minutes.

Winning recipe (489 characters): "Midnight Ember Toast" — one thick slice of sourdough, brown butter poured over the hot crumb, a zigzag of honey, chilli flakes, and a pinch of flaky sea salt. Sweet, nutty, warmly spiced, with a salty crunch in every bite. Ready in 5 minutes.

Why it wins: browning the butter adds a nutty, caramel depth no plain butter toast has; honey, chilli heat and flaky salt give four flavours in one bite; and it needs only a toaster and a small pan, with every quantity and step spelled out.

## Run it

```sh
node main.ts
```

It prints the full score table of all 17 candidates, then writes the winning recipe to `/output/entry.txt` (UTF-8, 489 characters, inside the 1–600 gate). Running it twice produces byte-identical output.
