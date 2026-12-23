# An evaluation error says what kind it is and not what is wrong: `foo(1)+2` is `ABACO_ERR_UNKNOWN_FN`, without `foo` — fixed in 2.9.0

**Status:** ✅ **FIXED** in 2.9.0, 2026-12-23. `eval_err_at(e)` is the byte and `eval_err_name(e)` the name, or 0. Codes and values are as they were.
**Filed:** as a feature request, on abaco 2.8.0, 2026-12-23.
**Placement:** Unplaced — filed by muharrir for triage.
**Discovered:** 2026-12-23, while muharrir's `expr` moved from the Rust abaco 1.1 to this one.
**Severity:** Low.
**Affects:** `eval_err` in `src/eval.cyr`.

## Summary

The Rust crate's `EvalError` carried a text, which an editor shows beside the field. The port has the code alone:

| Text | Rust abaco 1.1 | abaco 2.8.0 |
|---|---|---|
| `foo(1)+2` | `Unknown function: foo` | `ABACO_ERR_UNKNOWN_FN` |
| `1+x` | `Unknown variable: x` | `ABACO_ERR_UNKNOWN_VAR` |
| `sin(1,2)` | `Parse error: Function sin expects 1 argument, got 2` | `ABACO_ERR_ARITY` |
| `2*(3` | `Parse error: Missing closing parenthesis` | `ABACO_ERR_PARSE` |

An infinity and a NaN are no error here and were one there: `sqrt(-1)` was `Math error: sqrt produced undefined result (NaN)` and
is now a NaN with `ABACO_ERR_NONE`.

## Ask

After a failure, two readers: where in the text it happened, in bytes, and the name in question where there is one (function,
variable, wrong argument count). Codes and values stay as they are. The byte needs a place in the token, which holds a type and a
value today.

## What muharrir does until then

It finds the name from `eval_toks` and `eval_pos`, which rests on the parser stopping at its first error. For the rest it shows
"Parse error" or "Math error" and no more.
