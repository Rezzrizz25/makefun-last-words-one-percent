# Last Words at One Percent

[![make.fun](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/Rezzrizz25/makefun-last-words-one-percent/rank.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/Rezzrizz25/makefun-last-words-one-percent/reward.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)

Entry for [Last Words at One Percent](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506) on make.fun — the single line a phone battery says at 1% before the screen goes black: "I stretched 1% into 40 minutes just to watch you panic. Worth it." The battery was never struggling — it stretched out its last percent on purpose, enjoying the owner's panic, and dies confessing it with a shrug.

Join make.fun with my referral: https://make.fun/r/v4m1pbv2

## Usage

Requires Node 22+ (TypeScript runs as-is). The program writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`):

```sh
node main.ts
```

## Files

- `main.ts` — entry program (node stdlib only); validates the gate (1–200 chars, non-blank, single line), writes the line with no trailing newline, and verifies it byte-for-byte on read-back.
- `LICENSE` — MIT.
- `prompt.txt` — the exact prompt this entry was built from.
