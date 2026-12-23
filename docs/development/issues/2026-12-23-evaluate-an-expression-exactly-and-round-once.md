# An entry point that evaluates a whole expression exactly and rounds once: `0.1+0.2` is 0.30000000000000004 today — fixed in 2.9.0

**Status:** ✅ **FIXED** in 2.9.0, 2026-12-23. `Evaluator_eval_exact(e, expr)`, with `ABACO_ERR_UNDECIDED` (9) for what cannot be decided: ADR 0005. The repro calls it
now and exits 0 on x86_64 and aarch64.
**Filed:** as a feature request, measured on abaco 2.8.0, 2026-12-23.
**Placement:** Unplaced — filed by muharrir for triage. A minor of its own, after
[the functions](2026-12-23-evaluator-functions-misround-and-differ-by-target.md).
**Discovered:** 2026-12-23, while muharrir's `expr` moved from the Rust abaco 1.1 to this one.
**Severity:** Low for a calculator that rounds what it shows. For muharrir it is the difference between having an error limit and
having none.
**Affects:** `Evaluator_eval`.

## Summary

muharrir evaluates what an artist types into a number field. Its rule is one error limit for every function, never raised, and
the same results on every target. `Evaluator_eval` rounds after each step, π and 0.1 included, so the error of a whole expression
has no bound, however good each function is:

| Expression | abaco 2.8.0 | Exact, rounded once |
|---|---|---|
| `0.1+0.2` | 0.30000000000000004 | 0.3 |
| `4.35*100` | 434.99999999999994 | 435 |
| `1e16+1-1e16` | 0 | 1 |
| `sin(pi)` | 1.2246467991473532e-16 | 0 |
| `sin(pi/6)` | 0.49999999999999994 | 0.5 |
| `sqrt(2)^2` | 2.0000000000000004 | 2 |
| `5.5 % 0.1` | 0.0999999999999997 | 0 |
| `1e308*10/100` | inf | 1e307 |
| `exp(710)/exp(700)` | inf | 22026.465794806718 |
| `factorial(sqrt(3)^2)` | `ABACO_ERR_MATH` | 6 |
| `round(0.5-2^-60)` | 1 | 0 |

This is no defect of 2.8.0, and correctly rounded functions do not change it: with them, all the rows below stay wrong.

## Reproduction

[`repros/2026-12-23-evaluate-an-expression-exactly-and-round-once.cyr`](repros/2026-12-23-evaluate-an-expression-exactly-and-round-once.cyr):
18 expressions with the bits of their exact values rounded once.

```sh
F=docs/development/issues/repros/2026-12-23-evaluate-an-expression-exactly-and-round-once.cyr
cyrius build $F build/exact && build/exact; echo "exit=$?"      # 2.8.0: exit=18; 0 when check() calls the new entry
```

## Ask

`Evaluator_eval_exact(e, expr)`, beside `Evaluator_eval`, which keeps its bits and its speed:

- It takes the text for the real number that it describes (`0.1` is one tenth, `pi` is π) and returns that number rounded once,
  ties to even.
- The same grammar, functions, variables and error codes. A variable is the f64 it holds, exactly.
- One new code at the end of `EvalErr`, for what cannot be decided. Whether two such numbers are equal has no general method (D.
  Richardson, "Some undecidable problems involving elementary functions of a real variable", *J. Symbolic Logic* 33, 1968,
  514–520), so there must be a way to say so and never a guess.

## An implementation to take or leave

muharrir wrote one before this was filed, and it belongs here: `muharrir/scripts/oracle/exact/` (`real.cyr`, 1,596 lines, and
`expr.cyr`, 1,259).

- **Method.** Numbers are rationals, held exactly, or balls: a midpoint and a radius within which the value is proven to lie. The
  expression runs at 128 bits, then 320, then 1,280 and more, until both ends of the ball round to the same f64. On the last pass
  two numbers that agree to 1,100 bits below the smallest one met are taken for equal, which makes `sin(pi)` 0.
- **Integer arithmetic only**, so the bits are the same on every target.
- **Checked** against a reference written apart from it, on Python integers and MPFR intervals (`scripts/oracle/expr_ref.py`):
  2,200 fixed expressions and 61,000 random ones, with no difference. Of the fixed ones, 2,138 also on aarch64 and Windows. 69 of the random ones, with
  numbers past 2^±2200, were refused as undecided.
- **Time**, on a busy machine: 4.4 µs for `1 + 2 * 3`, 0.1 ms for `sqrt(sin(pi/4)^2 + cos(pi/4)^2)`.

What has to change to live here:

- It has the grammar and the functions of the Rust abaco 1.1: `%` takes the sign of the dividend and not of the divisor, and there
  are no variables. `modinv`, `modpow`, `jacobi`, `isqrt`, `mobius`, `numdiv`, `sigma`, `carmichael`, `totient`, `nextprime`
  and `binomial` are missing.
- Its memory comes from the freelist through muharrir's `src/owned.cyr`. Here the evaluator's arena would do.
- Its errors carry text, and abaco's are codes.

## What muharrir does until then

It uses `Evaluator_eval`, and lists the expressions that miss its limit.
