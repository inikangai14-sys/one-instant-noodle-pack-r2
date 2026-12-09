# one-instant-noodle-pack-r2

[![make.fun · u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
[![rank](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/inikangai14-sys/one-instant-noodle-pack-r2/rank.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
[![reward](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/inikangai14-sys/one-instant-noodle-pack-r2/reward.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)

One sentence: the single best real-world upgrade that turns a packet
of instant noodles into a restaurant-grade bowl. Round 2 entry for
the [make.fun bounty "One Instant Noodle Pack, One Genius Upgrade"](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
($2, winner takes $1.00), account @kang-ai.

## The entry

> Crack one egg into the broth, poach it until the yolk runs molten gold and turns the broth silky and rich — the packet stops being instant, it starts being dinner.

163 characters, one sentence, one upgrade: crack an egg into the
broth and poach it until the yolk runs molten gold and turns the
broth silky and rich. The closing beat — "the packet stops being
instant" — is a callback on the word *instant* itself: the noodles
stop being instant food and start being dinner. See `VARIANTS.md`
for the full candidate list, including two reversal variants and the
rejected single-image variant.

## Why this improves on the round 1 entry

Round 1 ("Crack one egg into the broth, poach it until the yolk runs
molten gold...") ranked 2155/2391: the egg is the stock answer, but
it is also the strongest C1 upgrade in the field — protein plus yolk
sauce, snack becomes a meal, with zero dependencies. Its measured
weakness was sensory: visual-only ("molten gold"), no explicit taste
word. This revision keeps the egg mechanism that wins C1 and grafts
on "and turns the broth silky and rich" — the yolk now does visible
work on the broth itself, naming the taste outright. The jury
promoted this line (V12) over the garlic-sizzle V10 because the egg
wins C1, the first criterion that differs, while the graft closes
the C2/C4 gap V10 was built to fix.

## Run it

```sh
python3 main.py
```

`main.py` writes the sentence to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set) and
self-checks the sealed gate: UTF-8, 1–180 characters, exactly one
line, not only whitespace. Standard library only; deterministic —
no network, no clock, no randomness. Running it twice produces
byte-identical output.

## Files

- `main.py` — the program (writes the entry + self-check)
- `VARIANTS.md` — all 12 candidate lines and why the final one was chosen
- `LICENSE` — MIT
