# Review — 2026-12-24 (2.11.0, of its own changes)

**Scope.** What 2.11.0 changes in `src/`: integers in base 16, 8 and 2 and `_` between
digits in the tokenizer; the operator-precedence loop of `parse_expr`; comparison, logic,
`if` and the operators of bits in both evaluators; what `src/ai.cyr` takes for a number and
a calculation. Also the tests, the fuzz harnesses and the documents.

**Not in scope.** What 2.11.0 leaves as it was: the [audit](2026-12-24-audit.md) before
2.9.1 and the [review](2026-12-24-functions-audit.md) of 2.10.0 cover it. (3) and (4) are
of that kind all the same, and were found because conditions lead to them.

**Method.** Two rounds, each by reviewers who had not written the code, with a second one
trying to refute every finding. The second round covered the repairs made after the first,
and every statement in the documents. Precedence and values were judged by parsers written
for it in Python and in the fuzz harness, and by fractions.

| Check | Extent | Result |
|---|---|---|
| Random expressions against a parser and fractions in Python | 500,000 texts and more by the reviewers: value, code and place | no difference |
| Literals against a lexer in Python, each before a page that cannot be read | 280,000 texts | no difference |
| Comparisons beside 2^(2^40) against logarithms | 54,000 since the repair | (1) and (2) before it, none since |
| Texts of 2.10.0's grammar on both versions | over 900,000: value, code and place, all entry points | only what the new literals and the names `not`, `if` and `xor` change |
| Exchange rates taken by 2.10.0 and by 2.11.0 | all 17.9 million strings of up to 6 characters over 16 | (5) before the repair, none since |
| Work limit reached and memory refused at every step | 150 new texts, one process each | no wrong answer, no crash |
| Faults planted in copies | about 60 | a test or fuzz check for each that changes a result |
| Statements in the documents against the code | all of 2.11.0's | those that did not hold corrected (9) |

**Result.** Everything below is repaired in 2.11.0, with a test that fails without the
repair where a test can see it. (3) and (4) were in releases, the others only in drafts.

| # | Severity | Finding |
|---|---|---|
| 1 | medium | A comparison with a number whose computation went past 2^(2^40) could be wrong |
| 2 | medium | So could one with a difference that the first pass had not told from 0 |
| 3 | medium | An equality was accepted at too few bits after an earlier condition (2.9.1 and 2.10.0 too) |
| 4 | low | An error bound squared past an i64 wrapped to almost none (2.10.0 too) |
| 5 | low | A quoted exchange rate `"0x5"` or `"1_0"` was taken for a rate |
| 6 | low | `nl_parse` did not take `pi < e` for a calculation |
| 7 | low | `Evaluator_eval_partial` and `1 < 2 <` |
| 8 | info | Checks in the harnesses and tests that could not fail |
| 9 | info | Statements in the documents and comments that did not hold |

## 1, 2 — What is not followed is not always larger (medium)

The exact evaluator does not follow a number past 2^(2^40), and took one for larger than
every number that it does follow. But it is the computation that went past: `stddev` squares
its numbers, `rad` multiplies by π before it divides. So `stddev(0-X, X) == X` was 0 for
X = 2^(2^39+10), where it is 1. The smallest such value is about 2^(2^39 − 3). And a
difference that 128 bits do not tell from 0 may, once multiplied, reach as far:
`(sqrt(2+1e-60)-sqrt(2))*1e300000000000*1e300000000000 < 1e400000000000` was 1.

Beside a number that is not followed, one on the same side of 0 that may reach 2^(2^38) is
now asked for in more bits, and `ABACO_ERR_UNDECIDED` on the last pass. Numbers on either
side of 0 are compared as before, if neither may be 0.

## 3 — The last pass without its bits (medium)

The exact evaluator works at 128, 320, and then 1,280 bits plus what the numbers met so
far need. A first condition that rests on an equality, `sin(pi) == 0`, ends the first two
passes, so what stands behind it is met for the first time on the last, and
`sqrt(2)^2 == 2 && sqrt(2)^2*((10^400+1)/10^400) == 2` was 1. Two `floor`s in a sum did the
same in 2.10.0. An equality now needs the bits for every number met; without them the
pass is made again ([ADR 0005](../adr/0005-exact-evaluation.md)).

## 4 — A bound past an i64 (low)

A ball about 0 was passed on however wide it was. `svar(v, 0)` squares without a sign, so
24 of them doubled the exponent of the radius past 2^63, and it wrapped: the unknown number
became a proven 0. A ball that may be 0 and reaches past 2^(2^40) now asks for more bits.

## 5, 6 — The sentence parser's numbers (low)

`_nl_parse_f64` takes the evaluators' new literals. The currency loader used it for the
rates in a server's answer too, where a JSON string `"0x5"` became a rate of 5. A rate is
again what 2.10.0 took for one. In a sentence the new operators are now a sign of a
calculation, as `+` is.

## 7 — A preview (low)

The first round had `1 < 2 <` refused while typing, as the start of a chain that is no
expression. The second round found that it is also the start of `1 < 2 << 3`. A `<` or `>`
that ends the text is left out of the preview again, and `1 < 2 ==` is refused.

## 8 — Checks that could not fail (info)

`fuzz_eval` did not run the exact evaluator on texts its reference parser refuses;
`fuzz_ai` had no literal in the new bases, and then none with a sign; a test of `1 << 2 & 6`
had one value under both readings.

## 9 — Statements that did not hold (info)

Among them: that a chain of products costs at most 5 % more (it is 9 %), that every equal
pair past 2^2200 is undecided (a fraction held exactly is not), that `ABACO_ERR_MATH` never
comes from a part that is left out (a literal past 2^53 is refused before the parse), and
that nothing is gone from the bundle (`parse_term` is).
