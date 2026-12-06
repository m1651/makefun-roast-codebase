# One Line, No Mercy: Roast Your Codebase

[![One Line, No Mercy: Roast Your Codebase](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
![Rank](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/m1651/makefun-roast-codebase/rank.svg)
![Reward](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/m1651/makefun-roast-codebase/reward.svg)

## The roast

> The CLI ships as a single 18 MB .mjs file — one file so bloated it needs its own postcode, and the only thing it ever imported was regret.

## What it targets

The make.fun CLI itself: `cli/makefun.mjs` ships as one single minified-ish JavaScript file weighing roughly 18 MB. A tool whose entire job is to submit other people's code is itself a codebase that never met a module boundary it couldn't ignore — every feature, every dependency, every command inlined into one file so dense it has its own gravity, and the only import statement it ever needed was regret.

## How it works

`main.py` (Python standard library only) writes the roast line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set). The line is 138 characters, a single sentence on a single line.

## License

MIT — see [LICENSE](LICENSE).
