# The evaluator writes through a refused allocation and ends the program — fixed in 2.9.0

**Status:** ✅ **FIXED** in 2.9.0, 2026-12-23. `Evaluator_new` returns 0, `Evaluator_set_variable` -1, and an evaluation sets `ABACO_ERR_NOMEM` (8). The repro exits 0;
`tests/test_eval_errors.tcyr` refuses each allocation in turn.
**Filed:** measured on abaco 2.8.0, 2026-12-23.
**Placement:** Unplaced — filed by muharrir for triage.
**Discovered:** 2026-12-23, while muharrir's `expr` moved to this abaco.
**Severity:** Low: it takes a system that has no memory left. A library that must not end its program cannot rule it out from
outside, though.
**Affects:** `Evaluator_new`, `_eval_begin`, `_eval_run`, `_tokenize_a`, `_implicit_mul_a`, `parse_primary` in `src/eval.cyr`.

## Summary

None of these looks at what the allocator returned:

- `Evaluator_new`: `alloc(56)`, and then `store64(e, map_new())`;
- `_eval_begin`: `arena_new_growable` may be 0; `arena_reset(0)` is harmless, and `_eval_alloc(0, …)` then goes to `alloc`;
- `_tok_alloc_a`, an identifier's copy and a call's 256 bytes for its arguments: written to at once.

## Reproduction

[`repros/2026-12-23-evaluator-writes-through-a-refused-allocation.cyr`](repros/2026-12-23-evaluator-writes-through-a-refused-allocation.cyr)
refuses the first request. 2.8.0 exits 139 (SIGSEGV). It uses `alloc_push`, which cyrius has from 6.7.19 on, so it does not build on the
present pin; this was run on a copy at 6.7.24.

## Ask

`Evaluator_new` returns 0, and an evaluation that is refused memory sets a code of its own, at the end of `EvalErr`.

## What muharrir does until then

It keeps its evaluators and uses them again, so the first evaluation on a thread takes most of the memory. A refusal there still
ends the program, and its documents say so.
