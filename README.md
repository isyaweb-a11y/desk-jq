# desk-jq — L10-multiplicative for the spec-jq desk round

[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/isyaweb-a11y/desk-jq/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/isyaweb-a11y/desk-jq/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

Entry for the [desk-spec-jq-20261127](https://make.fun/bounty/desk-spec-jq-20261127) desk round
($200): one leaf of the spec-jq campaign — a jq 1.8.2 clone in plain JavaScript.

## The leaf: L10-multiplicative (weight 3)

`*`, `/` and `%` in `src/eval/multiplicative.js` of the campaign repo
([makedotfun/spec-jq](https://github.com/makedotfun/spec-jq)), built on landed parent
L06-access:

- numbers multiply and divide as doubles;
- a string and a number repeat the string (a negative or NaN count is `null`);
- a string divided by a string splits on it (`""` splits into characters, splitting `""` is `[]`);
- two objects deep-merge (arrays are replaced, never merged);
- `%` divides as int64s — truncated toward zero, saturating past the int64 range
  (`1e19 % 2` is 1, `-1e19 % 2` is 0), NaN on either side is `null`;
- every error is jq's own message, letter for letter (`cannot be multiplied`,
  `cannot be divided because the divisor is zero`, ...).

## Verification (against the real jq 1.8.2 binary)

- `node --test test/L10-multiplicative.test.js` — 8 test groups, all pass.
- Differential harness (`difftest.mjs` in this workspace): 1,775 cases — every ordered
  pair of value types under each operator, plus compositions — 0 in-scope mismatches
  against jq 1.8.2 (the 79 remaining diffs are all the wave-4 literal-text class the
  design excludes for wave-1 leaves: an input number such as `1e308` keeps its text
  `1E+308` in jq).
- Public examples through the checker's own runner: 5 of 5 L10 examples whose needs are
  all landed pass; the other 11 need L08-collections, which has not landed yet.
  No regressions: 12 examples gained, 0 lost. Gate ESLint clean.

## Submission

The leaf itself is submitted to the campaign desk, not from this repo:

```sh
makefun desk submit src/eval/multiplicative.js test/L10-multiplicative.test.js \
  docs/leaves/L10-multiplicative.md --unit L10-multiplicative --made-from <head>
```

This repo only joins the campaign (`DESK.json`).
