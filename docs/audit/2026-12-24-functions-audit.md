# Review — 2026-12-24 (2.10.0, of its own changes)

**Scope.** What 2.10.0 changes in `src/`: Γ, ln Γ, erf, erfc, cube root, `hypot` and the
logarithm to any base in `src/real.cyr`; in `src/eval.cyr` the twelve new names, the
longer argument lists, x! for any x and the correctly rounded `stddev`, `svar`, `sstdev`
and `lerp`; and `abaco_perm`. Also the tests, the fuzz harness and the documents.

**Not in scope.** What 2.10.0 leaves as it was: the [audit](2026-12-24-audit.md) before
2.9.1 covers it.

**Method.** Four rounds, each by reviewers who had not written the code, with a second
one trying to refute every finding. Each round after the first covered the repairs made
after the one before. The values were judged by mpmath and Python's fractions.

| Check | Extent | Result |
|---|---|---|
| Balls of `_xr_gamma`, `_xr_erf` and the others called directly, against mpmath, at 64 to 6,000 bits | over 100,000 calls: beside poles, wide balls, around Γ = 2^(2^40) | 1 false radius (1), 1 gap in a proof (6) |
| Expressions of 2.9.1 on both versions | over 250,000 random texts: value, code and place | `stddev`'s last bit, factorials of fractions, new argument counts, and (5) |
| Work limit reached and memory refused at every step | 2,414 texts, one process each | 2 crashes (7) |
| Faults planted in copies | 25 by the reviewers that no test saw | a test for each (12) |
| Statements in the documents against the code | all of 2.10.0's | those that did not hold corrected (13) |
| aarch64 (qemu) against x86_64 | 46,000 texts, all four entry points | the same bytes |

**Result.** Everything below was in drafts of 2.10.0 and is repaired in it, with a test
that fails without the repair where a test can see it. Only (3) was in a release.

| # | Severity | Finding |
|---|---|---|
| 1 | medium | `gamma` just past −32829495572 was taken for 0 when a factor made it count |
| 2 | medium | `log(x, b)` was an infinity for x just below 2^(2^40) and a base like 4 or 1/4 |
| 3 | low | `stddev`, `svar` and `sstdev` could be −Inf for numbers near 2^(2^40) (`stddev` in 2.9.1 too) |
| 4 | low | `lgamma` of about −2^−(2^40) was +Inf, and undecided for a positive x below 2^−(2^39) |
| 5 | medium | x! beside 0 was refused, and the factorial of a computed integer was no integer |
| 6 | info | A radius of Stirling's series left out one of the cuts |
| 7 | medium | Two crashes on a computation stopped halfway, in `hypot` and in `gamma` |
| 8 | low | 17 bytes, `lgamma(0-2^4e9/3)`, took 3.3 GB |
| 9 | low | Steps on the way were noted as numbers met, and later choices became undecided |
| 10 | low | erf took four times the time its work count said; `lgamma(900)` took 3 ms |
| 11 | low | The fuzz harness could fail on a right answer |
| 12 | info | Tests that would not have seen 25 faults |
| 13 | info | Statements in the documents that did not hold |
| 14 | low | Long texts of factorials of computed integers reached the work limit |

## 1 — A false bound beside a pole (medium)

For a negative x the reflection formula divides by sin(πx)·Γ(1 − x). Where Γ(1 − x) is
past 2^(2^40), the result was taken for a number below 2^(4 − 2^40). But beside a pole
1/sin(πx) is as large as one likes, and `gamma(0-32829495572-2^-3000)*2^(2^40-3000)+1`
was 1 instead of 0.99914…. Such values now come from logarithms, which stay small.

## 2, 3, 4 — Overflow of a step taken for the value's (medium, low)

A step past 2^(2^40) stops the evaluation with an infinity. Three steps were none of the
result's: the power bᵏ that shows whether a logarithm is an integer, a deviation from the
mean (whose square is positive whatever its sign), and π/|sin πx| inside ln |Γ|.

## 5 — x! beside an integer (medium)

A ball beside a negative integer is a pole's neighbour, and beyond every f64. The first
rule for it also caught numbers just below 0, whose factorial is 1:
`(exp(1000)*exp(0-1000)-1)!` lost the value 2.9.1 gives it. The repair of that then made
the factorial of a computed 3 a ball about 6 instead of 6, which a floor or a gcd beside
very large numbers could not settle. 20,000 factorials of computed integers now give
2.9.1's answer or, for about 1,000, one where it gave none.

## 7, 8 — Stopped and oversized computations (medium, low)

After a step stops, the numbers it would have made are missing, and nothing may read
them. `test_eval_functions` now stops every function of `src/real.cyr` that is new at
400 points of its work. A fraction with more than 27,200 bits before the point is no
longer shifted whole.

## 9 — What counts as a number met (low)

On its last pass the exact evaluator takes a difference for zero that is 2^1100 times
smaller than the smallest number the expression met
([ADR 0005](../adr/0005-exact-evaluation.md)). bᵏ, the distance to the next integer and
the limit of an f64 were counted among those numbers, and are not.

## 10 to 13

The work count of erf's series now allows for what a short factor leaves of its cost.
`lgamma` of an integer from 32 on uses Stirling's series. The harness expected `gamma` of
a negative subnormal to be +Inf. The documents had the time of a call, the memory an
Evaluator keeps, the share of `stddev`s that change and a citation wrong, and left
`log10` out of the README's list.

## 14 — A dearer last pass (low)

The fourth round found that the repair of (5) cost some texts their value:
`floor((exp(ln(9))! + …)/1e600*1e600)` with 88 such terms was undecided at the work limit,
where 2.9.1 answers in 64 ms. Its first two passes stop at a factorial whose argument may
be an integer; now they went on through Γ, met 10^600, and so asked for a last pass of
about 5,300 bits instead of 1,280. They stop there again. 1,600 long texts of such
factorials now give 2.9.1's value with at most 0.8 % more work. What 2.9.1 refused may be
slow in return: `(tanh(5000))!` takes up to 0.6 s. From 170.75 on, where x! is past the
largest f64 whether x is an integer or not, it is refused at once.
