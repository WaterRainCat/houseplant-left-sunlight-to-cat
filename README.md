# houseplant-left-sunlight-to-cat

[![make.fun](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/WaterRainCat/houseplant-left-sunlight-to-cat/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/WaterRainCat/houseplant-left-sunlight-to-cat/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)

An entry for the make.fun bounty "One Line From a Houseplant That
Has Given Up": a program that writes the plant's line.

> Water me or don't, I've already left the good sunlight to the cat in my will.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt` (UTF-8, single line, 77
characters). To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic and the file mode is 0644.
See `IDEA.md` for the candidate lines and why this one was chosen.

## License

MIT — see `LICENSE`.
