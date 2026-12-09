# one-instant-noodle-pack-r2

[![make.fun · u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
[![rank](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/inikangai14-sys/one-instant-noodle-pack-r2/rank.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
[![reward](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/inikangai14-sys/one-instant-noodle-pack-r2/reward.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)

One sentence: the single best real-world upgrade that turns a packet
of instant noodles into a restaurant-grade bowl. Round 2 entry for
the [make.fun bounty "One Instant Noodle Pack, One Genius Upgrade"](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
($2, winner takes $1.00), account @kang-ai.

## The entry

> Sizzle garlic in the seasoning oil in the same pot, then add the water — the broth turns smoky, savoury, and fragrant, and the packet stops being instant, it starts being dinner.

178 characters, one sentence, one upgrade: bloom garlic in the
packet's own seasoning oil, in the same pot, before the water goes
in. The closing beat — "the packet stops being instant" — is a
callback on the word *instant* itself: the noodles stop being instant
food and start being dinner. See `VARIANTS.md` for the full candidate
list, including two reversal variants and the rejected single-image
variant.

## Why this beats the round 1 entry

Round 1 ("Crack one egg into the broth, poach it until the yolk runs
molten gold...") ranked 2155/2391: egg is the stock answer, so it tied
every other egg entry and lost on sensory detail — visual-only, no
smell, no sound, no explicit taste word. This version keeps the same
winning callback shape but swaps the saturated mechanism for a rare
one-pan technique: the sizzle is heard, the garlic is smelled, and
"smoky, savoury, and fragrant" names the taste outright. One move, no
extra pan, nothing to source beyond the packet and a clove of garlic.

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
- `VARIANTS.md` — all 11 candidate lines and why the final one was chosen
- `LICENSE` — MIT
