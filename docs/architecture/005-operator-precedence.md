# 005 — Operator precedence and the parser's loop

The levels of an expression, from the loosest to the tightest. An operator takes as its
sides whatever binds tighter than it does.

| Level | Operators | Several in a row |
|---|---|---|
| 1 | <code>&#124;&#124;</code> | from the left; the right side is left out once the left is not 0 |
| 2 | `&&` | from the left; the right side is left out once the left is 0 |
| 3 | `not x` | `not not x` |
| 4 | `<` `<=` `>` `>=` `==` `!=` | refused: `1 < x < 3` is `ABACO_ERR_PARSE` at the second |
| 5 | <code>&#124;</code> | from the left |
| 6 | `&` | from the left |
| 7 | `<<` `>>` | from the left |
| 8 | `+` `-` | from the left |
| 9 | `*` `/` `%`, a product without a sign (`2x`, `2(3)`), and `%` as percent | from the left |
| 10 | `^` | from the right: `2^3^2` is 2^9 |
| 11 | `x!` | `5!!` is (5!)! |
| 12 | `-x` `+x` | `--x` |

So `x & 1 == 0` is `(x & 1) == 0`, as in Python and Rust and not as in C; `not a == b` is
`not (a == b)`, as in Python; and `-2^2` is `(-2)^2` = 4, as it has been in abaco from the
start and is not in Python. The reasons are in
[ADR 0007](../adr/0007-comparison-logic-and-bits.md).

`xor(a, b)` and `if(c, a, b)` are calls. A comma separates arguments and is no operator.

## What does not show in any one function

- **Levels 1 to 9 are one loop, and one stack frame.** `parse_expr` keeps the operators
  that wait for their right side in `held`, two slots each: the left side, and the token
  with its level. An operator is held only over one that binds looser, so at most nine
  wait at a time, and 18 slots are enough. A run of `not` is one entry, counted modulo 2.
  With a function to a level every parenthesis would cost nine frames where it costs one,
  up to `ABACO_MAX_DEPTH` times ([002](002-expression-depth-bound.md)).
- **`_tok_level` is a table indexed by the token's number.** A token added to `TokType`
  needs its digit in that string, at its own place. `TOK_NOT` has a level there for the
  entry in `held`; met after an operand it ends the expression, since it has no left side.
- **A side that is left out is still parsed.** The evaluator's `mode` (+88) goes up by 2
  for each such part around the current token, and `_eval_skips` is then 1: no value is
  formed, and only errors of form are reported (`ABACO_ERR_PARSE`, `_INVALID`,
  `_UNKNOWN_FN`, `_UNKNOWN_VAR`, `_ARITY`). `ABACO_ERR_MATH` comes from such a part only for
  an integer in base 16, 8 or 2 past 2^53, which the tokenizer refuses before anything is
  parsed. What the functions return meanwhile means nothing. An error can leave the mode
  raised, so `_eval_rewind` clears it before every parse, those of
  `Evaluator_eval_partial` included.
- **`%` is one token for two operators.** `_at_operand` decides after it has been read:
  modulo before a number, a name or a `(`, percent before anything else but a `!`. That
  can follow neither: `5%!` is refused at the `!`, before a percentage is formed.
  `50% & 3` is therefore (50%) & 3, and `5 % not x` is refused at the `not`.
- **The longest operator wins.** `5!=3` is 5 ≠ 3 and `5!!=3` is (5!) ≠ 3. For the
  factorial before `==` write a space or parentheses: `5! == 120`, as `5!==120` is `!=`
  and then a stray `=`. An operator may therefore be the start of a longer one while it is
  being typed: `Evaluator_eval_partial` takes `1 < 2 <` for the start of `1 < 2 << 3`.
- **`TOK_XOR` is never read from a text**: it carries the function `xor` into the code
  that the operators of bits share.

`fuzz_eval` holds these rules to a second parser, written as a grammar with one function
to a level: it writes each random text again with every operation in parentheses, and
both evaluators must give both texts one answer. A new operator goes into the table
above, `_tok_level`, and that parser.
