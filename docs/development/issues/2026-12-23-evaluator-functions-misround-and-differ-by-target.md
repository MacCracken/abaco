# The evaluator's functions misround, `x^y` by up to 302 ulp, and eleven give other bits on aarch64 than on x86_64 — fixed in 2.9.0

**Status:** ✅ **FIXED** in 2.9.0, 2026-12-23. The thirteen functions that ganita has are its `_cr` ones, `deg` and `rad` round once, and the five hyperbolics go through
`src/real.cyr` until ganita has theirs (20-35 µs a call). The repro exits 0 on x86_64 and aarch64, its 14 waiting rows
included. `tests/test_eval.tcyr` pins 264 results by their bits, and CI runs it on both targets.
**Filed:** measured on abaco 2.8.0 with cyrius 6.7.18 and 6.7.24, 2026-12-23, x86_64 and aarch64 (qemu).
**Placement:** Unplaced — filed by muharrir for triage. It fits 2.9.0 (evaluator: functions).
**Discovered:** 2026-12-23, while muharrir's `expr` moved from the Rust abaco 1.1 to this one.
**Severity:** Medium. `^` with a fractional exponent loses up to three digits, and the same expression in a project file gives
two values on two machines: `ln(3)` is 1.0986122886681098 on x86_64 and 1.0986122886681096 on aarch64.
**Affects:** `call_function` and `eval_pow` in `src/eval.cyr`.

## Summary

The evaluator calls ganita's and the stdlib's plain functions. They are not correctly rounded, and on x86_64 five of the
primitives under them are x87 instructions where aarch64 has software (cyrius guide, "What is NOT promised is the same bits on
every target"). ganita has had a correctly rounded tier, `ganita_f64_*_cr`, with the same bits on every target, since 1.3; falak
uses it for the same reason. The evaluator does not, and on the present pin it cannot: cyrius 6.7.18 carries ganita 1.2.15, and
6.7.19 is the first with the tier (ganita 1.5.0). So [the bump](2026-12-23-bump-to-cyrius-6.7.24.md) comes first.

400 random arguments for each function (`sinh` and `cosh`: those that do not overflow), each an exact f64, through
`Evaluator_eval`, against MPFR:

| Function | Off, x86_64 | Worst, ulp | Other bits on aarch64 | Repaired by |
|---|---:|---:|---:|---|
| `x^y`, y no integer | 173 | **302** | 2 | `ganita_f64_pow_cr` |
| `log`, `log10` | 221 | 2 | 5 | `ganita_f64_log10_cr` |
| `acos` | 100 | 1 | 2 | `ganita_f64_acos_cr` |
| `asin` | 53 | 1 | 1 | `ganita_f64_asin_cr` |
| `tanh` | 46 | 1 | 0 | `ganita_f64_tanh_cr` |
| `sin`, `cos`, `tan` | 7, 5, 4 | 1 | 0 | `_sin_cr`, `_cos_cr`, `_tan_cr` |
| `ln` | 0 | 0 | 6 | `ganita_f64_ln_cr` |
| `atan` | 0 | 0 | 1 | `ganita_f64_atan_cr` |
| `exp`, `log2` | 0 | 0 | 0 | `_exp_cr`, `_log2_cr`: their builtins are x87 too |
| `sinh`, `cosh`, `asinh`, `acosh`, `atanh` | 53, 41, 38, 7, 38 | 1 | 2, 3, 2, 6, 0 | ganita's G-6, not there yet |
| `deg`, `rad` | 92, 45 | 1 | 0 | one rounding in place of two, here |

`exp` differs too, only more rarely: `exp(-13.481605855036383)` is right on x86_64 and one unit low on aarch64. `sqrt`, `abs`,
`fract` and whole powers were right everywhere.

## Reproduction

[`repros/2026-12-23-evaluator-functions-misround-and-differ-by-target.cyr`](repros/2026-12-23-evaluator-functions-misround-and-differ-by-target.cyr):
43 expressions with their correctly rounded bits. The exit code counts the wrong ones among the 29 that ganita's tier repairs.

```sh
F=docs/development/issues/repros/2026-12-23-evaluator-functions-misround-and-differ-by-target.cyr
cyrius build $F build/misround && build/misround; echo "exit=$?"                                 # 2.8.0: exit=20
cyrius build --aarch64 $F build/misround-arm && qemu-aarch64 build/misround-arm; echo "exit=$?"  # 2.8.0: exit=26
```

## Fix, tried on a copy

Fourteen lines of `src/eval.cyr`, one call each. In `call_function`, `f64_sin(a)` becomes `ganita_f64_sin_cr(a)`, and the same for
`cos`, `tan`, `exp`, `ln`, `log2`, `asin`, `acos`, `atan`, `tanh` and `atan2`; `_eval_log10(a)`, in two places, becomes
`ganita_f64_log10_cr(a)`. The last line of `eval_pow` becomes `return ganita_f64_pow_cr(base, exp);`. Whole exponents stay with
`_pow_int_dd` (ADR 0002).

With that, on cyrius 6.7.24:
- the repro exits 0 on both targets;
- 120 random arguments for each of those functions: none off, none different between the targets;
- `test_eval` (1016), `test_integration` (63) and `test_ntheory` (246) pass unchanged.

`_eval_log10` then has no caller. What the tier costs in time was not measured: a bench row before and after is due.

## Ask

1. The fourteen lines above.
2. `deg` and `rad` rounded once: a·(180/π) with the constant as a pair, as `_two_product` allows.
3. The five hyperbolics when ganita has their `_cr` twins. falak filed four of them:
   `ganita/docs/development/issues/2026-12-18-correctly-rounded-sinh-cosh-asinh-atanh.md`. This is a second consumer, and it needs
   `acosh` too.
4. A test that runs the evaluator on both targets and compares bits.

## What muharrir does until then

It uses 2.8.0 as it is and lists the expressions that miss its limit of half a unit in the last place.
