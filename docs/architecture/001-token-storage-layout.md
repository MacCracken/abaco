# 001 — Token storage layout

`src/eval.cyr` stores the tokenized expression as a flat array, not a struct
vector.

- `ABACO_MAX_TOKENS = 1024` (512 through 2.3.x) — the per-expression token cap.
  `tok_alloc()` allocates `ABACO_MAX_TOKENS * ABACO_TOK_SIZE` bytes from the evaluator's
  scratch arena (2.4.9; `alloc` outside an evaluation), which is rewound at the
  start of every evaluation.
- `tokenize()` and `implicit_mul()` **enforce** the cap. Both return a
  `(count, ok)` tuple (since 2.4.1; before that an overflow came back as the
  negative count `ABACO_TOK_OVERFLOW`). With `ok == 0` the evaluators report
  `ABACO_ERR_PARSE` — the cap was exceeded, a literal was malformed, a name was
  longer than `ABACO_MAX_IDENT`, or (since 2.4.9) a byte was outside the grammar —
  `ABACO_ERR_MATH` for an integer in base 16, 8 or 2 past 2^53 (2.11.0), or
  `ABACO_ERR_NOMEM` when memory was refused. `implicit_mul` needs its own check because it can
  insert one `*` per token, so its output can exceed the cap even when its
  input did not.

> **Corrected 2026-08-13 (2.3.4).** The cap was declared and allocated against
> but never checked: `tokenize` incremented its counter with no bound, so input
> needing more than 512 tokens wrote past the allocation. Because the bump
> allocator hands out the per-number `nend` scratch cells from the region
> immediately after the token array, the overflow interleaved with them and
> results went **silently wrong** (a 343-term sum of ones returned 342) well
> before it reached a SIGSEGV. This document previously asserted "512 tokens is
> a hard cap per expression" — true of the allocation, not of the code.
- **Each token is exactly 24 bytes** (`ABACO_TOK_SIZE`; 16 through 2.8.0): the
  type tag at offset `+0`, the payload at `+8`, and at `+16` the byte of the text
  where the token starts, which `eval_err_at` reports. The accessors are
  `tok_type(toks, i)`, `tok_val(toks, i)`, `tok_at(toks, i)`,
  `tok_set_at(toks, i, typ, val, at)` and `tok_set(toks, i, typ, val)`, which
  stores 0 for the place. A `*` that `implicit_mul` inserts has the place of its
  right operand.
- The payload is type-dependent:
  - `TOK_NUMBER` → the **f64 bit pattern** of the literal.
  - `TOK_IDENT` → a **pointer** to a NUL-terminated identifier string.
  - operators/parens → `0`. What an operator means is in its type; the types and their
    precedence are in [005](005-operator-precedence.md).

Consequences if you touch this:

- The stride is `ABACO_TOK_SIZE` everywhere since 2.9.0. Code outside
  `src/eval.cyr` that computed `toks + i*16` reads the wrong token.
- `Evaluator_eval_exact` rereads a literal's digits from the text at `tok_at`: the
  payload holds the literal already rounded to an f64. An integer in base 16, 8 or 2 is
  below 2^53 or equal to it, so its payload is exact.
- `TOK_END` is never stored: it is what `_tok_here` answers past the last token (2.11.0).
- A NUMBER payload is raw f64 bits, never an integer — read it with the f64
  accessors, not as an `i64` magnitude.
- `ABACO_MAX_TOKENS` is a hard cap per expression; the tokenizer does not grow
  past it.
