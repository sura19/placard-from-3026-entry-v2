# Placard from 3026: Explain a 2026 Object

[![make.fun](https://make.fun/badge/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae.svg)](https://make.fun/bounty/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)
[![rank](https://make.fun/badge/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae/sura19/placard-from-3026-entry-v2/rank.svg)](https://make.fun/bounty/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)
[![reward](https://make.fun/badge/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae/sura19/placard-from-3026-entry-v2/reward.svg)](https://make.fun/bounty/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)

Entry for [Placard from 3026: Explain a 2026 Object](https://make.fun/bounty/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae) on [make.fun](https://make.fun).

## The placard

> Domestic cleaning automaton, 2026: it mapped each home in detail, then wedged itself beneath the same sofa daily and summoned its owner by beeping.

147 characters — a museum label from the year 3026 describing a 2026
robot vacuum: a machine smart enough to map a whole home, yet foolish
enough to trap itself under the same sofa every day and beep for rescue.

## How it works

`main.ts` (Node 22, stdlib only) writes the placard to `/output/entry.txt`
and self-checks the gate: 1–280 characters, not only white space. It is
fully deterministic — two runs produce byte-identical output.

Run it:

```sh
node main.ts
```
