# Review — 2026-12-23 (2.9.0, of its own changes)

**Scope.** What 2.9.0 changes in `src/`: the new `src/real.cyr`, and in
`src/eval.cyr` `Evaluator_eval_exact`, the correctly rounded functions, the error
places and the refused allocations. Also what Cyrius 6.7.18 → 6.7.24 changes
under unchanged source.

**Not in scope.** The P(-1) review of the 2.8.0 changes (the FFT) has not been
done.

**Method.** By the author of the changes, with means that share no code with them:

| Check | Extent | Result |
|---|---|---|
| Exact evaluation against a reference on Python integers and MPFR (12,000 bits, its own parser) | ~62,000 random texts on x86_64, ~12,700 on aarch64: functions at random and hard arguments, the grammar, near-ties, identities, spoilt texts, integer functions, infinities and NaNs | 0 differences in value, code or place; about 1 in 2,000 refused as undecided |
| gcd against Python's | 53,000 pairs up to 13,600 bits | 0 wrong |
| Every allocation of an evaluation refused in turn | 12 texts by 4 entry points, both targets | 1 finding (2) |
| 97,944 evaluator, unit and number-theory records, 6.7.18 against 6.7.24, unchanged source | | 160 NaN sign bits and 306 one-ulp `asinh` / `acosh` results differ; no code changed |
| 20,004 mutated rates bodies on both pins | | 74 refused that were accepted, all with a raw control character inside a string (6); no rate changed |
| Worst-case texts | 25 shapes at the token cap | 1 finding (1) |

**Result.** 1 medium, 4 low and 3 info. All five are fixed before release.

| # | Severity | Finding |
|---|---|---|
| 1 | medium | A 2.5 KB sum of fractions took 11.2 s in `Evaluator_eval_exact` |
| 2 | low | A refused allocation inside a hyperbolic kept a place and a name |
| 3 | low | A lone literal of over 2,047 digits just past a tie rounded to the tie's f64 |
| 4 | low | An argument plainly outside i64 was undecided, not `ABACO_ERR_MATH` |
| 5 | low | The evaluator wrote through a refused allocation (filed issue) |
| 6 | info | Rates bodies with raw control characters are now refused |
| 7 | info | Five hyperbolics cost about 20 times what they did |
| 8 | info | The toolchain's DCE refuses some x86_64 programs |

## 1 — Quadratic gcd with a large constant (medium)

Fractions stay in lowest terms, and the gcd subtracted and halved, about 1.4 bits
at a time. With 110 denominators of 60 bits and 270 more terms, each step was a
gcd of 6,800-bit numbers, in each of three passes. It is now Lehmer's algorithm,
about 28 bits at a time: 11.2 s → 0.45 s. The slowest text found since takes about
0.5 s; `Evaluator_eval`'s own slowest (`totient` 140 times) takes 0.16 s.

## 2 — `NOMEM` with a place (low)

`eval_err_at` is −1 for `ABACO_ERR_NOMEM`. A refusal inside `sinh` was filed again
by the call that made it, with the call's place and name. `_eval_fail` now drops
both for that code. `test_eval_errors` refuses every allocation in turn.

## 3 — A long literal just past a tie (low)

Digits past the 2,100th are kept as a radius, and on the last pass a tie inside so
small a radius is taken for the value. `Evaluator_eval` reads such a literal
correctly, so the exact form was the worse one. A text that is one literal now
returns the tokenizer's value. Inside a longer expression the convention of
[ADR 0005](../adr/0005-exact-evaluation.md) still applies.

## 4 — Out of range is a domain error (low)

`binomial(10, exp(3897))` asked first whether the argument is an integer, which no
pass could say. A ball wholly past 2^64 is now out of the domain without asking.

## 5 — Refused allocations (low)

As filed. `Evaluator_new` is 0, `Evaluator_set_variable` −1, a `Value` 0, and an
evaluation `ABACO_ERR_NOMEM`.

## 6 — Stricter JSON (info)

bayan 1.11.7 refuses a raw control character in a string, as RFC 8259 §7 does, so
such a rates body is `AI_ERR_CURRENCY`.

## 7, 8 — Cost and toolchain (info)

See ADR 0005 for the hyperbolics. For DCE, CI builds the x86_64 fuzz and bench
programs without it until Cyrius fixes the defect (cyrius issue
2026-12-23-dce-refuses-a-live-fn-after-a-dead-jump-table). The compiler refuses to
write the file, so no wrong program can come of it.
