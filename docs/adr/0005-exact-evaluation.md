# 0005 — Evaluate exactly beside `Evaluator_eval`, and refuse what cannot be decided

- **Status**: accepted
- **Date**: 2026-12-23
- **Version**: 2.9.0

## Context

`Evaluator_eval` rounds after every step, π and 0.1 included. Each function can
be the f64 nearest to its own result and the whole expression still have no
error bound: `0.1+0.2` is 0.30000000000000004, `1e16+1-1e16` is 0, and `sin(pi)`
is 1.2246467991473532e-16. A caller that needs a bound for the whole expression
cannot get it from better functions.

Three ways to have one:

1. **More precision throughout** (double-double, or a wide float). It moves the
   error, and bounds nothing: cancellation can use up any fixed precision.
2. **Interval arithmetic at a rising precision** until both ends round to one
   f64. It gives a proof for every result it returns, but never finishes where
   the exact result is itself a rounding boundary, as `sin(pi)` = 0 or
   `sqrt(2)^2` = 2 are.
3. The same, with **rationals held exactly** and a stated convention for what no
   precision settles.

Whether an expression of this kind is zero has no general decision method
(Richardson 1968), so the third way needs a way to say "not decided".

## Decision

**`Evaluator_eval_exact(e, expr)`, by the third way.** `Evaluator_eval` keeps its
bits' rule and its speed; the two share the tokenizer, the parser and the
function table, so the grammar and the error codes cannot drift apart.

- **Numbers** (`src/real.cyr`) are rationals, held exactly up to 6,800 bits, or
  balls: a midpoint and a radius that the value is proven to lie within.
  Everything is integer arithmetic, so every target gives the same bits.
- **Passes** at 128 bits, 320 bits, and 1,280 bits plus the binary exponents the
  expression meets (up to 2,200 each way, past the product of two f64s). A pass
  that leaves the result, a sign or an integer part open is made again with more.
- **The convention.** On the last pass, two numbers that agree to 1,100 bits
  below the smallest number met on the way are taken for equal. That is what
  makes `sin(pi)` 0, `floor(4*atan(1)/pi)` 1 and `sqrt(2)^2` 2. It is not a
  proof. An expression built to differ by less would be answered as if equal;
  none that comes from ordinary use is known to.
- **What is not that close, and still open, is `ABACO_ERR_UNDECIDED`** with the
  value 0, never a guess. In practice: a number past 2^(2^40), or near or below
  2^(−2^40), with something still to be done to it, numbers past 2^±2200 beside an equality, `isprime`
  of an integer past 3317044064679887385961980 that has no small factor, and a
  text that takes more work than the limit below.
- **A variable is the f64 it holds**, exactly: `x` set to the f64 0.1 is
  0.1000000000000000055…, while the text `0.1` is one tenth.
- **What is no real number is as in `Evaluator_eval`**, with `ABACO_ERR_NONE`:
  `sqrt(-1)` is NaN, `1/ln(0)` is 0, a result past the largest f64 is ±Inf. Zero
  has no sign, so −0 never comes out, and `tan` at a pole is ±Inf by the sign of
  the sine (IEEE 754-2019 §9.2, tanPi).
- **The integer functions keep `Evaluator_eval`'s domains**, i64 for all but
  `isprime`.
- **A text that is one literal** takes the tokenizer's value, which is correctly
  rounded at any length.

The hyperbolics with no correctly rounded twin in ganita (`sinh`, `cosh`,
`asinh`, `acosh`, `atanh`) go through the same numbers in `Evaluator_eval` too.
They cost 20–35 µs there, where the f64 forms took about 1.5 µs. Accuracy and
equal bits on every target were taken over that time; when ganita ships the
twins, `_eval_hyper` and its cost go.

## Consequences

- The bundle grows by `src/real.cyr`: about 2,000 lines, with its own naturals,
  because the stdlib's big integer is 256 bits wide.
- An everyday expression costs 5–60 µs, and one that needs the last pass about
  1 ms, or several with Γ ([0006](0006-special-functions.md)). A text written to be
  slow is stopped by the work limit (below) after about 2 s.
- Each Evaluator that is used this way keeps its own arenas, about 100 KB for everyday
  texts. They are made on first use and rewound, not grown, by later evaluations. The
  heaviest text known, the `median` (from 2.10.0 also `min` and `max`) of 32 fractions of
  nearly 6,800 bits, leaves 53 MB; this said ~1.6 MB until 2.10.0. Γ on the last pass
  may leave 13 MB ([0006](0006-special-functions.md)).
- Every new function needs both forms: one on f64s, and one on these numbers.
- The reference that checks it (Python integers and MPFR at 12,000 bits) lives
  outside the repository; `tests/test_eval_exact.tcyr` pins its answers.

## Update — 2.9.1: a limit on the work, and stricter bounds

- **Work.** The 2.9.0 review took 0.5 s for the worst case; the 2.9.1 one wrote
  texts within the same caps that ran for 10 s, and one for 210 s. Every limb
  product, quotient step, gcd round and factored integer now counts towards 2·10⁹
  units, tested inside every loop whose length depends on the text, after which
  the evaluation is `ABACO_ERR_UNDECIDED`. A count rather than a clock: a text must
  not be answered on one machine and refused on another. The series for π and ln 2
  are not counted, because whether they run depends on what was evaluated before.
- **The convention needs its numbers in range.** An equality is accepted only when
  the numbers met on the way stay below 2^2200, the range the last pass allows
  for. Past it, 1,100 bits below the smallest number is not 1,100 bits below the
  difference: `floor((10^2100-1)/10^2100)` was 1 (it is 0) and is now undecided.
  What a function forms on the way counts too: the square inside `asinh` or `stddev`
  is past it from about 10^331 on. So does the power of five of a literal with 948
  decimal places or more (fewer beside a large integer part). Only a choice that rests
  on an equality is refused; the sums and functions of such numbers are answered.
- **Bounds.** Far numbers (past 2^(2^40)) keep a proven end, or are undecided;
  through 2.9.0 a few came out as ±Inf or 0 with no error, and two functions of a
  fraction just above 2^(−2^40) crashed or never ended.
- **`floor` of a number past 2^2200** that is not known to a unit is a ball around it,
  not undecided: `floor(exp(10000))` is +Inf, as `exp(10000)` is.

## Update — 2.11.0: the last pass has to have the bits

The bits of the last pass come from the numbers the passes before it met. When those
stopped early, at `sin(pi) == 0` or a `floor`, a large number behind that place was met for
the first time on the last pass, and an equality with it was accepted at too few bits:
`floor(sqrt(2)^2) + floor(sqrt(2)^2*((10^400-1)/10^400))` was 4 in 2.9.1 and 2.10.0, and is
3. Now an equality is accepted only at 1,180 bits more than lie between the largest and the
smallest number met so far; otherwise the pass is made again with them. Conditions
([ADR 0007](0007-comparison-logic-and-bits.md)) would have made such texts common.
