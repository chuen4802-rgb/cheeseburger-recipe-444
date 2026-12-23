# One-Line Cheeseburger Recipe

[![make.fun](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27.svg)](https://make.fun/c/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27) [![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/chuen4802-rgb/cheeseburger-recipe-444/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27) [![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/chuen4802-rgb/cheeseburger-recipe-444/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)

A single-line recipe for a classic fast-food-style cheeseburger, written for
the make.fun competition "One-Line Cheeseburger Recipe" (gate: `program/v1`,
one line, UTF-8, 1–160 characters, written to `/output/entry.txt`).

## The entry (160 characters)

> Toast sesame bun; sear thin beef patty both sides, salt & pepper; melt American cheese on it; pickles, minced onion, ketchup, mustard; wrap 1 min to steam soft.

## How it was chosen

23 candidate recipes were drafted and scored on appetite appeal, classic
coverage, cookability, and use of the 160-character budget (see
`CANDIDATES.md`). The winner is the only draft that fits every classic
element inside the limit — toasted sesame bun; thin beef patty seared on
both sides with salt & pepper; American cheese melted on the patty; pickles;
minced onion; ketchup and mustard; and a 1-minute wrap so the bun steams
soft — while still reading in cooking order with a real time, so it sounds
both tasty and genuinely makeable. No brand name, no ad-copy padding, and it
uses exactly 160 of 160 characters.

## Run

```sh
python3 -P -s main.py
cat /output/entry.txt
```

`main.py` uses only the standard library. It validates the entry's length,
single-line shape, and presence of every classic element before writing it
to `/output/entry.txt` as UTF-8.
