# 0007 — Comparison, logic and bits in expressions: what they mean and what is refused

- **Status**: accepted
- **Date**: 2026-12-24
- **Version**: 2.11.0

## Context

2.11.0 adds `<` `<=` `>` `>=` `==` `!=`, `&&` `||` `not`, `if(c, a, b)`, `&` `|` `<<`
`>>` `xor(a, b)`, and integers in base 16, 8 and 2. Languages disagree about nearly every
detail of these, and an expression that a person types should not quietly mean something
else than it says. Whatever is an error now can be given a meaning later; a meaning
cannot be changed.

There are also two evaluators. `Evaluator_eval` rounds after every operation, and
`Evaluator_eval_exact` holds numbers that it knows exactly, or to a proven bound, or not
at all.

## Decision

**The operators of bits bind tighter than comparisons**, as in Python and Rust. In C
`x & 1 == 0` is `x & (1 == 0)`: `&` kept the place it had when it was the logical operator
too, and Ritchie wrote in 1993 that moving it would have been better. The full table is in
[architecture note 005](../architecture/005-operator-precedence.md).

**`not` is a word, and binds looser than a comparison**, as in Python: `not a == b` is
what it reads as. `!` was taken, by the factorial. On the right of something tighter it
is refused (`1 + not 0`) and not given a second precedence there.

**Comparisons do not chain.** `1 < x < 3` is `ABACO_ERR_PARSE`. C's reading, (1 < x) < 3,
is always 1 and never what was meant. Python's, 1 < x and x < 3, is what was meant, and
could be added; until someone asks for it, `1 < x && x < 3` says it.

**The part that does not decide is not evaluated.** `if(x != 0, 1/x, 0)` is 0 at 0, and so
`x != 0 && 1/x > 2`. That part is still parsed, and an error of form in it is an error: a
misspelt name is found when the text is first evaluated, not on the day the condition
turns. An integer literal that is too large, below, is one too.

**A condition holds when it is not 0**, so a NaN holds, as NaN != 0 does. Comparisons
with a NaN are 0, and `!=` is 1 (IEEE 754). Results are 1 and 0; there is no type of
truth values.

**The exact evaluator compares numbers and not their f64s**: `0.1 + 0.2 == 0.3` is 1 there
and 0 in `Evaluator_eval`. A difference that its last pass cannot tell from 0 is 0, by the
convention that every sum already follows ([ADR 0005](0005-exact-evaluation.md)):
`sqrt(2)^2 == 2` is 1. Where a difference is undecided, so is the comparison: of two
numbers on one side of 0 when one is past 2^(2^40), where numbers are not followed, and
the other past 2^(2^38); and of equal numbers past 2^2200 or below 2^-2200 that are not
held exactly. A fraction is, up to 6,800 bits, so `1e1000 == 1e1000` is 1 and
`1e3000 == 1e3000` is undecided. So is whether a number below 2^-(2^40) is 0, in a
comparison or as a condition.

**The operators of bits take integers below 2^53 in size, and refuse everything else**
with `ABACO_ERR_MATH`, in both evaluators. Past 2^53 an f64 no longer holds every integer,
so the low bits of an operand would be rounding, and the two evaluators would disagree.
Truncating a fraction, as C's conversions do, would hide a mistake. Negative integers are
two's complement without end, as in Python, so `-1 & 255` is 255 and `>>` divides and
rounds down. `<<` may pass 2^53 but not an i64.

**`^` stays the power**, so exclusive or is the function `xor(a, b)`. There is no `~`:
`-1 - x` is the same thing.

**An integer literal past 2^53 in base 16, 8 or 2 is `ABACO_ERR_MATH`**, though a decimal
one is rounded. These bases are for bit patterns, and one with its low bits rounded off
is a wrong one. `0x` without a digit of its base after it stays 0 times a name, which
needs no new rule, and `_` separates digits only where a digit stands on both sides.

## Consequences

- **Texts that meant something else.** `0x10` was 0 times the variable `x10`, and is 16;
  `1_000` was 1 times the variable `_000`, and is 1000. `not` can no longer name a
  variable (`Evaluator_set_variable` returns −1); `if` and `xor` can, as any function's
  name can. Every other text that had a value has the same one.
- **`not(x) + 1` is `not (x + 1)`**, which surprises whoever reads `not` as a function.
  Python has the same trap. Refusing a `(` after `not` would refuse `not (a || b)`.
- **A variable is an f64**, so in the exact evaluator `x == 0.1` is 0 for the x that
  comes nearest to 0.1: it is not a tenth. `Evaluator_eval`, which rounds the literal the
  same way, gives 1.
- **`5!==120` is refused**: the longest operator wins, so it is `5 != =120`.
- **One loop reads the nine levels from `||` to the products** instead of a function to a
  level, so that the new ones cost no stack
  ([note 005](../architecture/005-operator-precedence.md)). A sum or a product takes 1 to
  5 % more instructions than in 2.10.0, a chain of products up to 9 %.
- **A chain of comparisons, `~`, a lone `=`, `===` and `>>>` are free** to be given a
  meaning.
