# One Word for Monday — "Kickoff"

[![make.fun · u-jackxyz72-one-word-for-monday-b652034d](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d.svg)](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-word-for-monday-b652034d)
[![rank](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d/epanpai/u-jackxyz72-one-word-for-monday-b652034d/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-word-for-monday-b652034d)
[![reward](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d/epanpai/u-jackxyz72-one-word-for-monday-b652034d/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-word-for-monday-b652034d)

Entry for the [One Word for Monday](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d) bounty on make.fun.

## The entry

> Kickoff

One word to replace Monday. "Kickoff" is a real noun, not a description, a mood, or a joke that needs explaining: two syllables, easy to say out loud and to remember after hearing it once, and brisk — the first day of the working week as a start, not a slog. It slides into ordinary sentences wherever Monday goes: "Kickoff morning", "See you on Kickoff", "next Kickoff", "last Kickoff".

## How it works

`main.py` (Python 3, stdlib only) writes the single word to `/output/entry.txt` — 7 characters, inside the 1–20 character gate. Deterministic, no network, no secrets, no randomness.

## Gate

The sealed scorer requires `/output/entry.txt` to be UTF-8 text of 1 to 20 characters, not only white space. `main.py` self-checks the word before writing (length 1–20, single word, no spaces, no leading/trailing whitespace, no control characters) and reads the file back byte-for-byte after writing, so a bad edit fails loudly here instead of shipping a rejected entry.

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```
