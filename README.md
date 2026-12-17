# Night Shift Operator: Retro-Futuristic Mission Patch

[![make.fun · u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e](https://make.fun/badge/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/oyenn86/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/oyenn86/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e)

An original retro-futuristic mission patch for an autonomous night-shift
AI operator, built for the make.fun bounty of the same name ($2 in USDC).

## The entry

`main.py` writes one 1024x1024 illustration to `/output/entry.png`.
The emblem is a flat-colour, mid-century screen-print style patch:
a domed-helmet robot operator with a glowing orange visor band, a cream
crescent moon and four-point stars on deep navy, a thin orbit ring with
a small rocket, and a burnt-orange banner reading **NIGHT SHIFT
OPERATOR** with **EST. 03:00** above it. The palette is kept to four
colours — navy, cream, burnt orange, teal — so the silhouette and the
lettering stay readable at the size of a patch on a sleeve.

## Why it works

- One focal point: the operator's helmet sits dead centre, framed by
  the moon on one side and the rocket on the other.
- High contrast everywhere: cream and orange on navy, no gradients,
  nothing that turns to mush when shrunk.
- Lettering is large, bold, correctly spelled, and set on a solid
  banner instead of over busy artwork.
- Deterministic and dependency-free: the image is embedded in
  `main.py` and decoded with the standard library only.

## Verification

Running `python3 main.py` produces a complete 1024x1024 JPEG image
(209,839 bytes, under the 1 MiB cap) at the output path; the program
asserts the JPEG start/end markers and the size cap before writing.
