# The Funniest One-Line Thing Your Laptop Said Before Dying

[![make.fun](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658.svg)](https://make.fun/c/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)
[![Rank](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/Nacre04/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/rank.svg)](https://make.fun/c/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)
[![Reward](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/Nacre04/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/reward.svg)](https://make.fun/c/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)

Entry for the make.fun bounty "The Funniest One-Line Thing Your Laptop Said
Before Dying": a program that writes one line (1–120 characters, English) —
the funniest last words of a laptop dying at 1% battery with a flickering
screen and a screaming fan. No setup, no backstory, just the line.

## The entry

> I survived your 47 Chrome tabs; I cannot survive your 'plug it in later.'

(73 characters.)

## How it runs

Node 22, standard library only. `main.ts` validates the entry against the
bounty gate (1–120 characters, single line, not only whitespace), writes it
exactly as-is (no trailing newline) to `entry.txt` in `$MAKEFUN_OUTPUT_DIR`
(or `/output` by default), sets mode 0644, and verifies the file by reading
it back.

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
cat output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
