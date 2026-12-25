# 0006 — Compute Γ, ln Γ, erf and erfc in abaco, correctly rounded

- **Status**: accepted
- **Date**: 2026-12-24
- **Version**: 2.10.0

## Context

The roadmap planned to port fdlibm's `e_lgamma_r.c` and `s_erf.c` into ganita, as
`tan` once went there, and to have abaco expose them, with `gamma(x)` taken from ln Γ
and an error budget for each function.

Three things had changed since that was written:

- **2.9.0 made every function of one real number correctly rounded**, with the same
  bits on every target. fdlibm's `erf` and `lgamma` are within one unit or so, and
  `lgamma` is worse beside its zeros. Γ as e^(ln Γ) loses up to ten bits near 171,
  where ln Γ is about 700.
- **`Evaluator_eval_exact` needs these functions to any precision**, which no f64
  routine helps with. That half has to be written in `src/real.cyr` in any case.
- **The pinned toolchain's ganita has none of the four**, so a port would wait for
  another project's release and a new pin.

## Decision

**Both evaluators take the four from `src/real.cyr`.** One implementation gives the
exact evaluator its proven bounds and `Evaluator_eval` the nearest f64, through the loop
at a rising precision that the hyperbolics already use.

- **Γ and ln |Γ|**: Stirling's series after a shift, and the reflection formula for a
  negative x, from the exact distance to the nearest integer. **erf and erfc**: a series
  of positive terms, and the asymptotic one far out. Both have their remainders in the
  bound ([`sources.md`](../sources.md), "Exact real arithmetic").
- **Integers are answered as integers** as far as the exact evaluator holds them:
  `gamma(5)` is 4! exactly, and so up to `gamma(918)`, whose odd part still has fewer
  than 6,800 bits. `lgamma(1)` and `lgamma(2)` are 0.
- **Special values are C's** (`tgamma`, `lgamma`): `gamma` is ±∞ at ±0 and NaN at a
  negative integer, `lgamma` +∞ at all of those. Neither is an error, as `ln(0)` is
  none.
- **`x!` is Γ(x + 1) for any x that is no integer**, with x + 1 formed exactly. It
  keeps its rule for what has no value: a negative integer, and a result past the
  largest f64, are `ABACO_ERR_MATH`, while `gamma(172)` is +∞.

`log(x, b)` goes the same way, and so do `lerp` and the sample statistics where a fast
form leaves the rounding open. `cbrt` and `hypot` are ganita's in `Evaluator_eval`, which
has both correctly rounded, and `src/real.cyr`'s in the exact evaluator.

## Consequences

- **Time.** 20–80 µs a call, and `erfc` of 6 to 10 up to 0.3 ms, where an fdlibm port
  would take about 1 µs. An exact expression with Γ that needs the last pass takes a few
  milliseconds, and once a few more for the table below. Should ganita ship the four
  correctly rounded, `Evaluator_eval` takes them and this cost goes; the ask is on the
  [roadmap](../development/roadmap.md). The exact evaluator keeps its own.
- **Memory.** The first Γ of an evaluator makes a table of Stirling coefficients, 2 KB,
  kept with its other constants. An exact expression that needs the last pass makes
  another of 70 KB, and one that also meets numbers near 2^±2200 one of up to 1.2 MB,
  which takes about 0.2 s, once. Making the table also takes scratch, which the
  evaluator keeps for later use like all of its own: 0.7 MB on the last pass, 11 MB for
  the largest table. `Evaluator_eval` needed neither for any argument tried.
- **A tie cannot be ruled out by proof.** e^x or sin x of an f64 is known never to lie
  half-way between two f64s. For Γ and erf no such theorem is known, so the loop ends
  at the exact evaluator's precision and convention instead of running for ever. No
  argument compared with mpmath came near it.
