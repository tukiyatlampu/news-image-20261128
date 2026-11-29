# THE SATURDAY LEDGER — news-image-20261128

One image that sums up the world's news of **Saturday 28 November 2026**:
a 1024×1024 broadsheet poster drawn entirely by `main.py` (Python 3, stdlib + Pillow).

[![make.fun bounty](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/c/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/tukiyatlampu/news-image-20261128/rank.svg)](https://make.fun/c/news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/tukiyatlampu/news-image-20261128/reward.svg)](https://make.fun/c/news-image-20261128)

## What's on the page

- **35 stories, 10 regions, 13 fields, 12 picture stories** — every story first
  reported on Saturday 28 November 2026 (any time zone).
- Hero leads: the Kunar school-depot blast in Afghanistan (10 students killed),
  Taiwan's referendum scrapping the "nuclear-free homeland" policy, and Spain's
  snap election — each with two sources and a WHY IT MATTERS line.
- A UTC timeline strip, a DAY IN NUMBERS rail, a dotted world map (numbered
  pins 1–12 for the picture stories, dots for the briefs), 23 numbered briefs
  in ten region bands with outlets in brackets, and a DATE CHECK strip that
  lists what was left out (29 Nov and 27 Nov items) and what had not happened yet.
- Contested claims are attributed in the panel: Russia's 1,246-drone claim is
  labelled as Moscow's, and Iran's Hormuz tanker claim runs beside CENTCOM's rebuttal.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (1024×1024 PNG, 215,532 bytes)
```

No network. The program is deterministic: repeated runs write byte-identical
output (verified, see TEST_RESULTS.md). `entry.png` in this repository is the
exact image the program writes.

## License

MIT — see LICENSE.
