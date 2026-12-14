# Name a Tiny Holiday for Today

[![competition](https://make.fun/api/competitions/u-jefflie-name-a-tiny-holiday-for-today-78da6df6/badge)](https://make.fun/c/u-jefflie-name-a-tiny-holiday-for-today-78da6df6)
[![entries](https://make.fun/api/competitions/u-jefflie-name-a-tiny-holiday-for-today-78da6df6/badge?type=entries)](https://make.fun/c/u-jefflie-name-a-tiny-holiday-for-today-78da6df6)
[![prize](https://make.fun/api/competitions/u-jefflie-name-a-tiny-holiday-for-today-78da6df6/badge?type=prize)](https://make.fun/c/u-jefflie-name-a-tiny-holiday-for-today-78da6df6)

Bounty: https://make.fun/bounty/u-jefflie-name-a-tiny-holiday-for-today-78da6df6 ·
Competition: https://make.fun/c/u-jefflie-name-a-tiny-holiday-for-today-78da6df6

A Make.fun program/v1 entry: invent one tiny holiday for today — a name plus a
one-line way to celebrate it — in at most 140 characters. `main.ts` writes the
line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set).

## The entry

> Puddle Adoption Day: name the puddle outside your front door Gerald, check on him twice today, and mourn him when he evaporates by dinner.

138 characters, one line, no trailing newline. The holiday is an adoption with
a one-day lifespan: name the puddle Gerald, visit him twice, mourn him by
dinner. The pronoun shift from "puddle" to "him/he" does the adopting; nothing
explains the joke. The full 30 → 12 → 6 → 3 → 1 selection funnel, the pairwise
final, and the dimension where this line beats the control are recorded in
[FUNNEL.md](FUNNEL.md).

## Run it

```sh
node main.ts                      # writes /output/entry.txt
MAKEFUN_OUTPUT_DIR=./out node main.ts
```

Node 22.18+ runs the TypeScript directly; no dependencies, nothing to install.
The program asserts the gate itself (1–140 characters, single non-blank line)
before writing, and writes byte-identical output on every run.

## Local verification

Run 2026-12-14 on Node 22, twice, into two different output directories via
`MAKEFUN_OUTPUT_DIR`:

- Run 1 exit 0, run 2 exit 0, and `cmp` reports the two `entry.txt` files
  **byte-identical**.
- The entry is **138 characters / 138 bytes**, one line, no trailing newline —
  inside the 1–140 character gate.
- sha256 of `entry.txt`:
  `9cb09d6b6fa1125d0f62dde4846fd3b84c31dfadf136f64187862dbe427d2c2d`.
