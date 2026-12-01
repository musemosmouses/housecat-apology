# Sincerely Not Sorry: A Housecat's One-Line Apology

[![make.fun · u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a.svg)](https://make.fun/c/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![rank](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/musemosmouses/housecat-apology/rank.svg)](https://make.fun/c/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![reward](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/musemosmouses/housecat-apology/reward.svg)](https://make.fun/c/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)

My entry for [Sincerely Not Sorry: A Housecat's One-Line Apology](https://make.fun/c/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a) on [make.fun](https://make.fun/r/w3zshnah) — one sentence in which a housecat apologises for knocking a full cup of coffee onto a keyboard, with no genuine regret anywhere in it.

> I'm sorry I knocked your coffee onto the keyboard, but it was parked in my sunbeam and the keys were clearly thirsty.

(117 characters, one sentence.)

## How to run

Requires Node 22 or later. The program is deterministic: no network,
no randomness, no clock — it always writes the same line.

```sh
node main.ts
cat out/entry.txt
```

The grader runs it with `MAKEFUN_OUTPUT_DIR` set, and it writes
`$MAKEFUN_OUTPUT_DIR/entry.txt` there instead.

## How it works

`main.ts` holds the line as a fixed string, checks it is within the
1–200 character gate, then writes it to `entry.txt` with no trailing
newline, so the file holds exactly the one sentence the judge reads.

The line follows the judge brief: the cat says sorry, then takes no
real blame — the spill is the human's fault for parking the cup in
the cat's sunbeam — and the joke lands in the last few words, with
one concrete feline detail (the sunbeam) carrying the sentence.

## Links

- Bounty: https://make.fun/c/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a
- make.fun referral: https://make.fun/r/w3zshnah
