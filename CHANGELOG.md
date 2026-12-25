# Changelog

All notable changes to Abaco will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.11.0] — 2026-12-24

**Comparison, logic, `if`, the operators of bits, and integers in base 16, 8 and 2 in
expressions.** In both evaluators, with one table of what binds tighter than what
([note 005](docs/architecture/005-operator-precedence.md)). Why each means what
it does, and what is refused, is in [ADR 0007](docs/adr/0007-comparison-logic-and-bits.md);
what a caller may notice is in the
[upgrade notes](docs/guides/consuming-abaco.md#2110--literals-and-operators-in-expressions).

Suite 8845 → **18683** asserts in 13 files; fuzz 5/5 at 20,000 iterations and
`fuzz_eval` at 500,000; fmt / lint / vet clean; aarch64 (qemu) green.

### Added

- **`<` `<=` `>` `>=` `==` `!=`**, 1 or 0. The exact evaluator compares the numbers:
  `0.1 + 0.2 == 0.3` is 1 there and 0 in `Evaluator_eval`. A chain, `1 < x < 3`, is
  `ABACO_ERR_PARSE` at its second operator and not C's (1 < x) < 3.
- **`&&`, `||`, `not` and `if(c, a, b)`**. What does not decide is not evaluated:
  `if(x != 0, 1/x, 0)` is 0 at 0. It is still read, so a misspelt name or a missing
  argument in it is an error at once.
- **`&`, `|`, `<<`, `>>` and `xor(a, b)`** on integers below 2^53 in size;
  `ABACO_ERR_MATH` for anything else, for a negative count and for a `<<` past an i64.
  Negative numbers are two's complement: `-1 & 255` is 255, `-41 >> 3` is −6. They bind
  tighter than a comparison, so `x & 1 == 0` tests a bit.
- **Integers in base 16, 8 and 2**: `0x1F`, `0o17`, `0b1011`, in either case, exact up to
  2^53 and `ABACO_ERR_MATH` past it.
- **`_` between the digits of any number**: `1_000_000`, `0xdead_beef`, `3.141_592`.
- **`nl_parse` takes both** in a sentence, `5_000 km to mi`, and a text like `pi < e` for
  a calculation. A fetched exchange rate is still a decimal number and nothing else.

### Changed

- **`0x10` is 16**, where it was 0 times a variable `x10`; likewise `0o` and `0b` before a
  digit of their base, and `1_000`, which was 1 times a variable `_000`.
- **`not` cannot name a variable** any more: `Evaluator_set_variable` returns −1.
- **Sums and products are read by the loop that reads the new operators** instead of a
  function for each, and `parse_term` is gone from the bundle. An expression with one
  sum, product or percentage takes 1 to 5 % more instructions, a chain of products up to
  9 % more, and one with neither from 5 % fewer to 2 % more. At 255 nested calls the stack
  is 143 KB, from 139.

### Fixed

Two wrong values of `Evaluator_eval_exact` without an error, in 2.10.0 too:

- **An equality beside a number past about 10^385 that only the last pass met** was
  accepted at too few bits: `floor(sqrt(2)^2) + floor(sqrt(2)^2*((10^400-1)/10^400))` was
  4 and is 3 ([ADR 0005](docs/adr/0005-exact-evaluation.md)).
- **An error bound squared past the range of an i64** was taken for none: 24 nested
  `svar(…, 0)` of a very large number not yet told from 0 were 0, and are
  `ABACO_ERR_UNDECIDED`.

### Checked

- Two rounds of independent [review](docs/audit/2026-12-24-operators-audit.md), the second
  of the first one's repairs and of every statement in the documents.
- Over 900,000 random texts of 2.10.0's grammar have the same value, code and place in
  both versions, but for the literals and names under "Changed".
- `fuzz_eval` reads random expressions with a second parser, one function to a level, and
  compares value and error in both evaluators. 500,000 more were compared with a parser
  and fractions in Python, without a difference.

## [2.10.0] — 2026-12-24

**More functions in expressions: Γ, erf, cube root, hypot, any logarithm, sample
statistics.** Twelve names more, 68 in all, in both evaluators; the ones of real
numbers are the f64 nearest to the exact result, with the same bits on every target,
like the others since 2.9.0. What a caller may notice is in the
[upgrade notes](docs/guides/consuming-abaco.md#2100--more-functions-in-expressions).

Suite 7088 → **8845** asserts in 12 files; fuzz 5/5 at 20,000 iterations and
`fuzz_eval` at 1,000,000; fmt / lint / vet clean; aarch64 (qemu) green.

### Added

- **`gamma(x)`, `lgamma(x)` (ln |Γ|), `erf(x)` and `erfc(x)`.** The roadmap had planned a
  port of fdlibm into ganita, within a unit or so; they are computed by abaco's own
  exact arithmetic instead, which `Evaluator_eval_exact` needs in any case
  ([ADR 0006](docs/adr/0006-special-functions.md)): `gamma(0.5)^2` is π there. 20–80 µs a
  call, and `erfc` of 6 to 10 up to 0.3 ms. Special values are C's: `gamma(0)` is +Inf,
  `gamma(-1)` NaN, `lgamma(-1)` +Inf.
- **`x!` and `factorial(x)` for an x that is no integer: Γ(x + 1).** `3.5!` was
  `ABACO_ERR_MATH`, which a negative integer and a result past the largest f64 still
  are.
- **`cbrt(x)`, `hypot(x, y)`, `lerp(a, b, t)`** (a + t(b − a), rounded once) and
  **`clamp(x, lo, hi)`**.
- **`log(x, b)`**, the logarithm to the base b, beside `log(x)`: `log(8, 2)` is 3 and
  `log(1/9, 3)` is −2 in the exact evaluator.
- **`min`, `max`, `gcd` and `lcm` of 2 to 32 numbers.** Three were `ABACO_ERR_ARITY`.
- **`mod(a, b)`**, the floored modulo of `%` as a function: `mod(7, -3)` is −2, where
  `7 % -3` is 7 % − 3.
- **`perm(n, k)`**, n!/(n − k)!, worked out exactly and `ABACO_ERR_MATH` where it is past
  i64, and the library function under it, `abaco_perm`, which returns the i64.
- **`svar` and `sstdev`**, the variance and the standard deviation of a sample (over
  n − 1), beside the population's `stddev`.

### Changed

- **`stddev` is correctly rounded.** Of ordinary data about one result in six was
  one unit off. It takes 4 % more instructions.
- **A call to a function** takes up to 2.5 % more instructions, for the longer table of
  names; expressions without one take the same.
- **`(0-1e3000)!` in the exact evaluator is `ABACO_ERR_UNDECIDED`**, and so is the
  factorial of any other negative number too large to be told from an integer: past
  6,800 bits without its factors of two, or about 2^3480 for an irrational one. It was
  `ABACO_ERR_MATH`, as every number but a small integer was.

### Fixed

- **An exact `stddev` could be −Inf**, where the first number to lie more than 2^(2^40)
  from the mean lay below it. It is +Inf.

### Checked

- Against mpmath and Python fractions at 1,200 to 3,000 bits: every function of real
  numbers on 388,000 random and chosen f64 arguments in both evaluators, and 31,500
  expressions with fractions and irrational arguments in the exact one. All are the
  nearest f64.
- Four independent reviews of the change, each after the first also of the repairs
  that followed the one before
  ([report](docs/audit/2026-12-24-functions-audit.md)). What they and the sweeps found
  in the drafts, wrong answers for numbers near 2^(2^40), factorials beside 0 and two
  crashes among it, is repaired, with tests that fail without the repairs.
- `fuzz_eval` ties the functions to each other (recurrence, reflection and duplication
  of Γ, erf + erfc, cbrt(x)³ and so on), and compares the two evaluators on any f64
  bits. It catches each of eight faults planted in copies. The tests catch 39
  others, planted where the reviews had found no test that would notice and in the
  repairs that followed.
- With every allocation refused in turn, and the work limit reached at every point, over
  2,400 calls: an error value each time, and no crash.

## [2.9.1] — 2026-12-24

**The P(-1) audit: exact evaluation made sound, unit conversions rounded once, and
refused memory handled everywhere.** The first audit of the whole project since
2.4.9, the FFT of 2.8.0 included
([`docs/audit/2026-12-24-audit.md`](docs/audit/2026-12-24-audit.md)). No function is
added, removed or changed in its arguments; the
[upgrade notes](docs/guides/consuming-abaco.md#291--the-p-1-audits-fixes) list what a
caller may notice.

Suite 5189 → **7088** asserts in 11 files; fuzz 5/5 at 20,000 iterations; fmt / lint
/ vet clean; aarch64 (qemu) green.

### Fixed

- **`Evaluator_eval_exact` gave a wrong value with no error** in several kinds of
  expression, all but the last with numbers far outside the f64 range on the way. Each
  is now the right value, or `ABACO_ERR_UNDECIDED` where no value can be proven:
  - `tanh(x)` was ±Inf for |x| from 7.6·10¹¹ to 1.1·10¹², and an overflow inside
    `asinh`, `atan2`, `%`, `^` or `mean` came back as the function's value:
    `atan2(2^(2^39+5), 2^-(2^39))` was Inf and is π/2;
  - a ball was judged by its middle, not its ends, in `exp`, `tanh` and the overflow
    test: `sin(pi)*2^(2^40-1)*2^200` was −Inf and is undecided;
  - a literal with an exponent below −2^38, and 1 over a power that just passes
    2^(2^40), had too small an error bound: `1e-274877906945*1e274877906944` was 0
    and is 0.1;
  - two numbers past 2^2200 could be taken for equal: `floor((10^2100-1)/10^2100)`
    was 1. A `floor`, `sign` or comparison that rests on an equality beside such a
    number is now undecided, also where 2.9.0 had guessed right;
  - `fract`, `floor`, `ceil` and `%` of a power of two from 2^900 on, with something
    beside it that is zero to every bit looked at, took an integer 2^(k−900) away:
    `fract(2^1000+(tanh(6)-sinh(6)/cosh(6)))` was −2^100 and is 0.
- **`Evaluator_eval_exact` crashed or never returned** for the square root or the
  logarithm of a fraction just above 2^(−2^40), such as `sqrt(2^-1099511627775/5)`
  (SIGFPE) and `ln` of it.
- **`floor`, `ceil`, `round` and `trunc` of a number past the f64 range**, such as
  `floor(exp(10000))`, are ±Inf like the number itself; they were undecided, and still
  are past 2^(2^40).
- **A short text could run for minutes or take gigabytes.** A `floor` or `%` of
  a fraction shifted it by its exponent, however large; a 4 KB text ran 210 s. The
  first kind is answered at once, and every evaluation now stops with
  `ABACO_ERR_UNDECIDED` after a fixed amount of work, about 2 s ([ADR 0005](docs/adr/0005-exact-evaluation.md)).
- **Unit conversions are rounded once.** One in five missed the nearest f64: 1 ft was
  12.000000000000002 in, 1 N was 99999.99999999999 dyn, −253.6 °C was
  −424.47999999999996 °F. They no longer overflow on the way either: 1e308 km is
  6.2e307 mi (it was Inf), and −459.67 °F is 0 K (it was −5.7e-14 K). The kelvin's
  offset is still the f64 nearest to 273.15, which is 2.3e-14 low, so a conversion from
  or to K is off by that much: 300 K is still 26.850000000000023 °C, and 762 K was
  911.93 °F and is 911.9300000000001 °F.
- **Refused memory is an error value in every module**, as it was in the evaluator
  since 2.9.0. `UnitRegistry_*`, `Unit_new`, `Value_to_latex`, `ConversionResult_new`,
  `Currency_new`, `factor` and all of `ai` crashed. A call that fails leaves what it
  was changing as it was.
- **A null text is an error, not a crash**, in the evaluator, `category_from_str`,
  `Value_to_latex`, `Value_as_f64`, `reg_add`, `CurrencyCache_convert` and
  `CalcHistory_save_to_file`. In a history entry it is an empty text.
- **Evaluator:**
  - `x^n` for an integer n is always the nearest f64 (`9007199254740991^-1` was one
    unit off);
  - `median` of an even count no longer overflows between two finite values;
  - `rad` of a negative subnormal keeps its sign when it becomes 0;
  - `Evaluator_set_variable` refuses `pi`, `PI`, `e`, `E`, `tau` and `TAU` with −1. It
    said 0, and expressions went on using the constant;
  - a NaN has the same bits on every target.
- **Units:** `reg_add` refuses a null name or symbol and a factor that is 0 or not
  finite; two units with one symbol are no longer taken for one; a lookup keeps no
  memory (a plural or mixed-case name kept 16 to 48 bytes, a long unknown one twice
  its length).
- **`Value_as_f64` of a fraction** is the nearest f64 with parts past 2^53 too (up to
  2.2 units off before).
- **DSP:** `f64_rms2` and `window_enbw` no longer return +Inf where the answer is
  finite; `window_scalloping_loss` accepts a window whose sum is negative; `irfft`
  may write to `re` or `im` itself (half of those samples were wrong).
- **Natural language:** "X% of Y" no longer overflows where the answer is finite.
- **Currency:** `base` is decoded like any other JSON string, and an empty one, raw
  control bytes, or `base`, `rates` or a currency given twice are `AI_ERR_CURRENCY`; a
  currency also as `EUR` and `eur`, where both have a usable rate and no escapes. A
  plaintext base URL with something else after its port is refused; the fetch asked for
  `/` instead of the path.
- **CI's security scan** saw neither typed arrays, computed sizes, hexadecimal syscall
  numbers nor the process functions; it does, and fails when it cannot run.

### Changed

- **The bundle needs Cyrius ≥ 6.7.21** (2.9.0: ≥ 6.7.19), for the stdlib calls that
  report refused memory where the older ones end the process. abaco's own pin stays at
  6.7.24.
- **Faster, with the same results** (instructions, against 2.9.0; in time, an
  interleaved A/B has a geomean of ×0.82 over 155 benchmarks):
  - everyday expressions −25 to −41 %: `2+3` −30 %, `2 * x + 1` −41 %,
    `sqrt(144) + sin(pi/2)` −25 %, a `stddev` of eight −25 %;
  - `is_prime` −66 % for a prime near 10⁹ and −25 % near 2^61, by fewer witnesses where
    they are proven enough, and about half over all composites: one whose smallest factor
    is 5, 7, 11 or 13 is now found by division (−97 %), the others hardly change;
  - `km` → `mi` −24 %, a lookup by symbol −47 %;
  - `Evaluator_eval_exact` of `sqrt(2)` −41 %, `asin(0.3)` −30 %, a `stddev` of
    eight −18 %: a square root by doubling precision, a division without a branch;
  - `window_kaiser_fill` −48 %, `fft_twiddles` −74 %.
- **Slower:** `UnitRegistry_new` +11 %, `Evaluator_eval_exact` of `0.1+0.2` +4 %,
  `factor` of a small number +9 % (1 % in cycles), `Value_as_f64` of a fraction (21 ns
  to 34 ns), and `x^n` itself 1 to 9 %, for the nearest f64 (a text with a power in it
  still evaluates faster than before). A power whose rounding is hard to decide takes
  more: `10^23` 2.3 times, `9007199254740991^-1` 30 times, about 3 µs.
- **`UERR_NOMEM`** (4) at the end of `UnitErr`; `reg_add`, `reg_add_inv`, `reg_alias`
  and `reg_spelling` return −1 when they refuse.
- **`Unit` has a seventh field**, what rounding the factor to an f64 left out.
- **Six `simd_*` bench rows time `batch_*`**, abaco's functions, where they timed the
  toolchain's builtins. The difference is 0.2 %. New row `rfft_irfft_1024`.
- **CI:** GitHub's actions are pinned by commit, as the release action was.

### Added

- **Tests for lines that could be changed with every suite green.** The audit ran 3,286
  single-line mutants of the source; 1,111 survived, and 268 of those were shown to be
  real gaps: in the error bounds and later passes of exact evaluation, the 10 s TLS step
  limit, the JSON reader, the unit aliases and the FFT's edges, among others. `fuzz_dsp`
  is new, and the other four harnesses reach branches they never did.

### Documentation

- `window_nuttall` is the window with the lowest side lobes (−98 dB, 6 dB an octave).
  The documents gave the figures of another of Nuttall's.
- The 2.8.0 entry below says that every twiddle is within 1.13 u and that n ≤ 4 is
  exact. It is 1.13 u in each part (1.42 u as a complex number), and n ≤ 4 is exact
  where its sums are. `stddev` is within 1.5 units in the last place, not 1.
- The pow entries of `docs/sources.md` describe the code of 2.9.0; five citations were
  missing, and three named the wrong section (C99's pow, RFC 9110 on fragments, RFC
  9525 on IP addresses).

## [2.9.0] — 2026-12-23

**Correctly rounded functions, exact evaluation, and errors that say where.**
On Cyrius 6.7.24. Five filed issues are closed
([`docs/development/issues/`](docs/development/issues/)), and the changes were
reviewed ([`docs/audit/2026-12-23-exact-evaluation-audit.md`](docs/audit/2026-12-23-exact-evaluation-audit.md)).
The P(-1) review of the 2.8.0 changes is still open.

Suite 2723 → **5189** asserts in 11 files; fuzz 4/4; fmt / lint / vet clean;
aarch64 (qemu) green.

### Added

- **`Evaluator_eval_exact(e, expr)`** takes the text for the real number that it
  describes and rounds that once, ties to even: `0.1+0.2` is 0.3, `1e16+1-1e16`
  is 1, `sin(pi)` is 0, `factorial(sqrt(3)^2)` is 6. It has the grammar,
  functions, variables and error codes of `Evaluator_eval`, and the same bits on
  every target. A variable is the f64 it holds, exactly. How it works, and the one
  convention it needs: [ADR 0005](docs/adr/0005-exact-evaluation.md).
  - About 75,000 random texts agree with a reference on Python integers and MPFR,
    in value, code and place; about 1 in 2,000 is refused as undecided.
  - It costs 5–60 µs for everyday expressions, and about 1 ms where only the last
    pass decides, such as `floor(4*atan(1)/pi)`.
- **`src/real.cyr`**: the exact rationals and proven bounds under it. Internal.
- **`eval_err_at(e)` and `eval_err_name(e)`**: after a failure, the byte of the
  text it is about, and the function or variable in question (0 if there is none).
  For `1+foo(2)` they are 2 and `foo`; for `2*(3`, 4 and 0.
- **Two error codes at the end of `EvalErr`**: `ABACO_ERR_NOMEM` (8), the
  allocator refused memory; `ABACO_ERR_UNDECIDED` (9), from
  `Evaluator_eval_exact` alone.
- **Tests:** `test_eval_exact` (1196) and `test_eval_errors` (742), which refuses
  every allocation of an evaluation in turn. `test_eval` gains 264 function rows
  with MPFR's bits; 121 of them fail on 2.8.0. `fuzz_eval` checks every error's
  place, and exact a/b ± c/d against one division of integers.
- **Bench rows:** 14 `eval_*` rows for the functions, 10 `exact_*`.

### Changed

- **The evaluator's functions of real numbers are correctly rounded**, so they
  give the same bits on x86_64 and aarch64. Results move by one unit in many
  places (`log10`, `acos`, `sinh`, …). `x^y` with a non-integer y was up to
  302 ulp off. `deg` and `rad` round once.
  - `sin`, `cos`, `tan`, `exp`, `ln`, `log2`, `log10`, `asin`, `acos`, `atan`,
    `atan2`, `tanh` and `^` use ganita's correctly rounded functions: about 10 %
    more instructions a call, 30 % for `^`.
  - **`sinh`, `cosh`, `asinh`, `acosh` and `atanh` now take 20–35 µs, from about
    1.5 µs.** ganita has no such function for them yet, so they go through
    `src/real.cyr`.
- **Cyrius 6.7.18 → 6.7.24**, stdlib re-vendored (bayan 1.11.1 → 1.11.7, sigil
  3.14.9 for TLS builds); `cyrius.lock` 41 → 38 files. The bundle now needs
  ≥ 6.7.19, for ganita's functions. What the stdlib brings:
  - bayan no longer pulls its Unicode tables into every binary: the smoke binary
    is 429,560 → 25,256 B;
  - fewer instructions for unchanged source: `is_prime` −67 %, a unit conversion
    −59 %, `totient` of a 40-bit semiprime −52 %, a 1024-point `fft` −20 %;
  - a rates body with a raw control character inside a string is
    `AI_ERR_CURRENCY`, as RFC 8259 requires.
- **A token is 24 bytes, not 16**, and carries its place in the text. Read tokens
  through `tok_type` / `tok_val` / `tok_at`.
- **CI and `fuzz/run.sh` build the x86_64 fuzz and bench programs without DCE.** From 6.7.20 the
  toolchain's DCE refuses to emit them (cyrius issue
  2026-12-23-dce-refuses-a-live-fn-after-a-dead-jump-table). The smoke build, the
  release and the aarch64 job keep it.

### Fixed

- **A refused allocation no longer ends the program.** `Evaluator_new` returns 0,
  `Evaluator_set_variable` −1, a `Value_*` constructor 0, and an evaluation sets
  `ABACO_ERR_NOMEM`. Through 2.8.0 each wrote through address 0.
- `test_ccy_tls` no longer reads 16 flags that sigil 3.14 removed.

## [2.8.0] — 2026-10-31

**The FFT: complex and real transforms, the STFT frame and the spectra.**
Before it, the P(-1) pass reviewed the 2.7.0 changes
([`docs/audit/2026-10-31-dsp-audit.md`](docs/audit/2026-10-31-dsp-audit.md)).
It found 3 low and 6 info issues:
- the three low ones are fixed in code: an out-of-bounds read in `stddev`,
  unstable `biquad_design` results returned as Ok, and window metrics that
  overflowed;
- two of the info items are fixed in code (biquad coefficients near fs/4 and
  fs/2, and the error code for an unknown name past the argument cap);
- the rest are documented.

Suite 2633 → **2723** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; aarch64 (qemu) green.

### Added

- **FFT (`src/dsp.cyr`):** radix-2 decimation in time (Cooley & Tukey 1965),
  in place on split re / im arrays, for power-of-two sizes, with numpy.fft's
  conventions.
  - **`fft_twiddles(tw, tn)`** fills a caller-owned table of `8 * tn` bytes.
    It serves every power-of-two size up to tn, and gives the same bits as a
    table of the transform's own size. Each angle is reduced to its octant,
    so every twiddle is within 1.13 u of exact. The quarter turn is exactly
    (0, 1), and the eighth turn is √½ on both sides.
  - **`fft(re, im, n, tw, tn)` / `ifft(...)`:** the inverse divides by n,
    exactly.
  - **`rfft(x, re, im, n, tw, tn)` / `irfft(re, im, x, n, tw, tn)`** go
    through the half-length complex transform: n/2 + 1 bins, with im[0] and
    im[n/2] ignored on the way back, as in numpy. `irfft` uses re / im as
    scratch.
  - **`stft_frame(src, len, start, w, n, re, im, tw, tn)`** is one frame,
    times a caller-filled (periodic) window and zero-padded off either end.
  - **`magnitude_spectrum` (hypot), `power_spectrum` (SIMD) and
    `bin_frequency(k, n, fs)`.**
  - The transforms return `Ok` / `Err`. They refuse a non-power-of-two n or
    tn, and an n > tn, leaving the data untouched.
  - **SIMD:** stages with half-length 8 or more run their butterflies through
    the `f64v_*` batch wrappers, with twiddles gathered once per chunk. The
    roundings are the scalar path's, so the results are bit for bit the same:
    270 transforms of up to 16,384 points compared identical. A 1024-point
    fft + ifft costs 160 → 101 µs.
  - **Accuracy:** checked against O(n²) DFTs in 80-bit long double for every
    n up to 16,384, and in 45-digit Decimal for n ≤ 64.
    - The norm-wise error is 0.17–0.30·u·log₂ n (2.4 u at 16,384), against
      Higham's bound of ~6.7·u·log₂ n.
    - `rfft` is within 2.45 u, and `ifft∘fft` and `irfft∘rfft` within 3.5 u.
    - n ≤ 4 and impulse and constant inputs are exact.
    - Subnormal input loses relative precision, as any f64 sum does.
- **Tests (`test_dsp`, 427 → 510):**
  - against the suite's own O(n²) DFT, which shares no code with the FFT, for
    n ≤ 256;
  - the twiddle table: exact points, symmetries bit for bit, and Decimal rows;
  - exact transforms; table-size independence; round trips within
    2u·log₂ n up to 4096;
  - `rfft` against `fft`; `stft_frame` against `rfft` of the windowed
    samples, off either end and at i64 extremes;
  - the spectra; every refused size.

  All 17 targeted mutants are caught.
- **Bench rows:** `fft_twiddles_1024`, `fft_ifft_1024`, `rfft_1024`,
  `stft_frame_1024`, `magnitude_spectrum_513`, `power_spectrum_513`.

### Fixed

From the P(-1) review. Each fix has tests that fail on 2.7.0.

- **`stddev` no longer reads below its buffer** (low; a 2.7.0 regression).
  With a trailing Inf or NaN the exact sum's expansion was left at length −1,
  and `_mean_rem` read 16 bytes below the stack array. The value read only
  ever reached a NaN result, and nothing was written out of bounds. A
  non-finite argument now returns the canonical NaN, `0x7FF8…`, at once; it
  was `0xFFF8…` on x86.
- **`biquad_design` refuses designs that are not stable** (low). At
  extremes the rounded coefficients lose the stability margin, and 2.7.0
  returned Ok with a pole on or outside the unit circle:
  - a low-pass at 5e-5 Hz;
  - a peak at ±700 dB;
  - q = 1e100;
  - a shelf at −20,000 dB.

  Such designs are now Err: |a₂| < 1 and |a₁| < 1 + a₂ (Jury) are checked
  exactly. Every Ok section is stable.
- **Window metrics at any scale** (low). `window_enbw` of 8 × 1e154 was NaN,
  of 8 × 1e-160 0.99999228, and the gain of [DBL_MAX, DBL_MAX] +Inf. Each
  metric now checks its sums. Where one overflowed, or fell below 2^-700
  where terms may have flushed, it runs again on w·2^-e, an exact scaling
  with max |w| in [1, 2). Ordinary windows get the same bits as before.
- **Biquad coefficients near fs/4 and fs/2** (info). w0's rounding swamped
  the small values there. A high-pass b0 at 23,999.9 Hz was 77,269 ulp off,
  and a peak b1 at 11,999 Hz 9,465 ulp. The angles now come from the nearest
  of 0, π/2 and π, with exact frequency differences. Near DC and fs/2 every
  coefficient is within ~2.4 ulp of itself.
- **An unknown function past 32 arguments is `ABACO_ERR_UNKNOWN_FN`** (info),
  as below the cap, not `ABACO_ERR_ARITY`.
- **Documented:**
  - `biquad_process`'s tail ends in a subnormal limit cycle, never 0;
  - `biquad_response`'s error at a resonance grows with Q (~3,000 ulp at
    Q 1,000);
  - the flat-top window's interior dips to −0.0706;
  - f0 past ~2.86e307 is refused;
  - `Evaluator_eval_partial` backs off an open call past the cap, as other
    open calls.

### Changed

- **Differential, 97,944 records against 2.7.0:** 154 differ. All are
  `stddev` / `stdev` with an Inf or NaN argument, NaN `0xFFF8…` → `0x7FF8…`.
  Nothing else changed.
- **Benchmarks:** an interleaved A/B against 2.7.0 (5 rounds, one core) has a
  median of 1.003 over 125 rows.
  - **Cost of the review fixes:** `biquad_design_peak` +4.5% (the stability
    check and the angle regions) and `window_enbw_1024` +2.6% (the check on
    its sums). `stddev8`, `mean8`, `mean_ovf`, `biquad_response` and
    `biquad_process_256` are level.
  - **The slow tail** is `bench_units` rows, which swing between processes
    and have level minimums, and `simd_mac_4096` (+7%). That one is
    bench-binary layout: no `batch_*` code changed, and the 2.8.0 library
    built with the 2.7.0 bench file times it as 2.7.0 does.
  - **New rows:** `fft_ifft_1024` 103 µs, `rfft_1024` 31 µs,
    `stft_frame_1024` 38 µs, `fft_twiddles_1024` 29 µs,
    `magnitude_spectrum_513` 16 µs, `power_spectrum_513` 0.65 µs.
- `dist/abaco.cyr` is 348,846 B / 8,529 lines (was 326,813 / 7,939). The smoke
  binary is unchanged at 429,560 B.

## [2.7.0] — 2026-10-31

**DSP: six more windows, window metrics, and RBJ biquads.** Before them, the
P(-1) pass reviewed the 2.6.0 changes
([`docs/audit/2026-10-31-fix-audit.md`](docs/audit/2026-10-31-fix-audit.md)).
It found 3 issues (1 low, 2 info), and all are fixed:
- `mean`'s overflow path is now correctly rounded too;
- `stddev` is within 1 ulp;
- a malformed call past the argument cap is `ABACO_ERR_PARSE`.

Suite 2435 → **2633** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; aarch64 (qemu) green.

### Added

- **Windows (`src/dsp.cyr`):** Nuttall, Blackman–Harris (4-term), flat-top
  (5-term), Bartlett, Tukey(α) and Gaussian(σ), each as `window_<name>(n,
  size[, p])` and `window_<name>_periodic(n, size[, p])`.
  - The conventions are the existing windows': 0 outside [0, size) and [1]
    for size 1. Every window is bit-exact symmetric on the integer 2n − d, and
    periodic(n, N) is symmetric(n, N + 1) bit for bit.
  - **Accuracy,** against 45-digit Decimal formulas over every sample of sizes
    1–130, 1000 and 4097:
    - the cosine sums and Tukey are within 1.54 ulp of the peak;
    - the Gaussian is within 0.65 ulp of the peak;
    - Bartlett, (d − |2n − d|)/d, is correctly rounded.
  - **Tukey:** α ≤ 0 is rectangular and α ≥ 1 is Hann bit for bit.
  - **Gaussian:** σ is in samples (scipy's `std`). σ = 0 is the centre
    impulse and +Inf is rectangular.
  - A NaN parameter gives NaN.
- **Window metrics:** `window_coherent_gain(w, n)`, `window_enbw(w, n)` (in
  bins) and `window_scalloping_loss(w, n)` (in dB), as Harris 1978 tabulates
  them. The sums are compensated, and no samples give NaN.
- **Biquads, from the RBJ Audio EQ Cookbook:**
  - **`biquad_design(out, kind, f0, fs, q, gain_db)`** writes
    `b0, b1, b2, a1, a2` (normalised by a0) and returns `Ok` / `Err`. The
    kinds are `DSP_BQ_LOWPASS`, `_HIGHPASS`, `_BANDPASS` (0 dB peak),
    `_BANDPASS_SKIRT`, `_NOTCH`, `_ALLPASS`, `_PEAK`, `_LOWSHELF` and
    `_HIGHSHELF`.
    - It returns `Err` for an unknown kind, an fs or q that is not finite and
      positive, an f0 outside (0, fs/2), a non-finite gain where one is used,
      or a design that overflows.
    - The coefficients are within 3.6 ulp of a 45-digit reference over 1,135
      designs.
    - 1 ∓ cos w₀ is formed as 2 sin²(w₀/2) or 2 cos²(w₀/2), so low and high
      corners do not cancel.
  - **`biquad_response(c, f, fs)`** returns `(magnitude, phase)`. Near DC
    and near Nyquist it expands about that end, where the sums of the
    coefficients are exact; mid-band it uses the direct form.
    - Over 10,581 points against exact evaluation of the stored
      coefficients, p99 is 5.5 ulp, where the direct form gives 250,098.
    - For a 20 Hz, Q 20 low-pass at 48 kHz the direct form is ~11,500 ulp
      off at f0, and this is 1 ulp off.
  - **`biquad_process(c, state, src, dst, n)`** is transposed direct form II.
    The state is the caller's 16 bytes, blocks chain through it, and in place
    works.
- **Tests:**
  - **`test_dsp`** (252 → 427 asserts):
    - window values, symmetry, periodic structure, parameter ends and
      metrics;
    - the cookbook's analytic gains at DC, f0 and Nyquist for all nine
      kinds;
    - coefficients against Decimal;
    - responses on pinned coefficients where the direct form cancels;
    - TDF-II impulse response against exact long division, block chaining,
      in place, and a steady tone at |H| and arg H;
    - every refused input;
    - 20,000 random designs, all stable.
  - **Mutants caught:** the tests catch 14 of 16 mutants. The two misses are
    equivalent within rounding: a 1-ulp change in a coefficient, and
    (φ+φ)+φ for 3φ.
- **Bench rows:** `window_nuttall` (158 ns), `window_blackman_harris` (158),
  `window_flattop` (200), `window_bartlett` (15), `window_tukey` (78),
  `window_gaussian` (49), `window_enbw_1024` (15.6 µs),
  `window_scalloping_1024` (111 µs), `biquad_design_peak` (176 ns),
  `biquad_response` (273 ns), `biquad_process_256` (3.0 µs, ~12 ns a
  sample), `stddev8` (3.2 µs), `mean_ovf` (6.0 µs).

### Fixed

From the P(-1) review. Each fix has tests that fail on 2.6.0.

- **`mean`'s overflow path is correctly rounded** (low; a 2.6.0 regression).
  When a partial sum overflowed, 2.6.0 scaled every argument by 2^-k and
  rounded on the scaled grid. That flushed small arguments and their
  tie-breaks, and rounded results below 2^(k−1022) on a grid 2^k times too
  coarse, normal results included. The answer also depended on the argument
  order:
  - `mean(M, M, -M, -M, 1.78e-307)` was 27 ulp off, with M = DBL_MAX;
  - `mean(M, M, -M, -M, 2^-1070)` was 0.

  Now each argument is split exactly as 2^k·a + b, so the residues sum to
  one exact double, and the mean either unscales exactly or takes every sign
  exactly. The review's corpus went from 619 of 10,000 wrong to 0; 80,000
  adversarial overflowing means and 420,000 others are exact.
- **`stddev` is within 1 ulp** (info). With data spread less than an ulp of
  the mean, the mean's own rounding swamped the spread: 31 values one ulp
  apart near 3.8e9 gave 57 ulp, and the review saw 89. Now:
  - the mean is a double-double;
  - each deviation is an exact two-sum, renormalised and squared as a
    double-double;
  - Σd² is compensated.

  The worst over every corpus went from 62 ulp to 1. Both pinned cases are
  exact. `stddev8` costs 2.7 → 3.2 µs.
- **A malformed call past the 32-argument cap is `ABACO_ERR_PARSE`** (info).
  2.6.0 reported ARITY at the 33rd comma before reading the rest, so
  `mean(1, …, 1,)` with 32 ones was ARITY. Arguments past the cap are now
  parsed and dropped:
  - a call that parses is ARITY;
  - one that does not is PARSE;
  - an argument's own error, such as an unknown variable, stands first, as
    it always did before the cap.

### Changed

- **Differential, 97,944 records against 2.6.0:** 147 differ, all `stddev` /
  `stdev`. 145 move by 1 ulp and 2 by 2 ulp, from 1 ulp below the exact
  value to 1 ulp above it. 110 are closer to the exact value, 35 are 1 ulp
  further, and 2 are the same distance. Over the 3,188 scorable `stddev` records, 2.6.0 had 2,906
  exact and 282 at 1 ulp; 2.7.0 has 2,981 and 207. Nothing else changed.
- **Benchmarks:** an interleaved A/B against 2.6.0 (5 rounds, one core) has a
  median of 1.000 over 112 rows.
  - The slow tail is `bench_units` rows, which swing between processes.
    Their minimums are level.
  - `value_as_f64` (21 → 27 ns) and `sci_mul` (+5%) are bench-binary layout:
    the 2.7.0 library built with the 2.6.0 bench files times them as 2.6.0
    does.
- `dist/abaco.cyr` is 326,813 B / 7,939 lines (was 301,816 / 7,369).

## [2.6.0] — 2026-10-31

**Number theory: modular arithmetic, integer roots and the multiplicative
functions**, in the library and in the evaluator. Before them, the P(-1)
hardening pass reviewed everything that changed since the 2.4.9 audit
([`docs/audit/2026-10-31-audit.md`](docs/audit/2026-10-31-audit.md)). It found
8 issues (1 medium, 4 low, 3 info), and all are fixed. The largest: **`mean`
is now correctly rounded in every case**, where 292 of 20,000 random means
were wrong, some by everything.

Suite 2308 → **2435** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; aarch64 (qemu) green.

### Added

- **Library (`src/ntheory.cyr`):**
  - `mod_inverse(a, m)`: extended Euclid.
  - `crt(residues, moduli, count)`: moduli need not be coprime; refused when
    there is no solution or the lcm passes i64.
  - `jacobi(a, n)`: the binary algorithm.
  - `isqrt(n)`, `iroot(n, k)` and `is_perfect_power(n)`.
  - `mobius(n)`, `num_divisors(n)`, `sum_divisors(n)` (refused past i64),
    `carmichael(n)` and `primitive_root(n)`.

  Fallible ones return `Ok` / `Err`. All are exact for every i64, and those
  that need a factorization share 2.5.2's trial-division-plus-Pollard–Brent
  path. Sources are in `docs/sources.md`: Knuth, Cohen, Hardy & Wright,
  Carmichael 1910 and Gauss.
- **Evaluator names:** `modinv(a, m)`, `modpow(b, e, m)`, `jacobi(a, n)`,
  `mobius(n)`, `numdiv(n)`, `sigma(n)`, `carmichael(n)` and `isqrt(n)`.
  - They take integers only; out of domain is `ABACO_ERR_MATH`.
  - `modpow` is the first 3-argument builtin. A negative exponent is a power
    of the inverse: `modpow(3, -1, 7)` is 5.
  - `tau` stays the constant 2π.
- **Tests:**
  - `test_ntheory`: OEIS values for n = 1..30 (A008683, A000005, A000203,
    A002322, A046145), Jacobi symbols mod 15 and 21, and edges at the top of
    i64 such as σ(2⁶²) = 2⁶³ − 1 and σ(5²⁷) overflowing. 186 → 246 asserts.
  - `test_eval`: `test_ntheory_names`.
- **Fuzz:**
  - `fuzz_ntheory` checks the new functions against brute force (τ, σ, μ for
    n < 2,000; λ and primitive roots from element orders for n < 200). It
    also checks multiplicativity on coprime pairs below 2³¹, `mod_inverse`
    through the independent `bayan_u64_mulmod`, `crt` recovering a known
    x, Jacobi against Euler's criterion, and `iroot`'s bounds.
  - `fuzz_eval` calls the eight names with right and wrong argument counts,
    and with fractions, NaN and ±Inf.
  - The tests and fuzz checks catch a `carmichael` or `jacobi` mutant.
- **Bench rows:** `mod_inverse` (34 ns), `jacobi` (156 ns), `crt3` (137 ns),
  `mobius` / `sum_divisors` / `carmichael` of 1234567890 (~3.3 µs),
  `primitive_root(10^9 + 7)` (41 µs), `iroot3` (255 ns), `is_perfect_power`
  (541 ns).

### Fixed

From the P(-1) review. Each fix has a test that fails on 2.5.2.

- **`mean` is correctly rounded in every case** (medium; partly a 2.4.10
  regression). The sum is kept exactly as a Shewchuk expansion, the algorithm
  behind Python's `math.fsum`. The division is then corrected by the exact
  remainder, ties go to even, and subnormal results are rounded once.
  2.4.10–2.5.2 scaled the largest argument into [1, 2) and used Neumaier's
  compensated sum:
  - `mean(1e308, -1e308, 1e-300)` was 0;
  - a mean of 2e121 beside ±1.8e308 terms came back 0;
  - subnormal means were 1 ulp off;
  - a tie that only a tiny argument could break went to even.

  The review's corpora went from 292 of 20,000 and 358 of 5,000 wrong to 0 and
  0. `mean8` is 5% faster. `mean(-0, -0)` is −0 again, as in 2.4.9 and as IEEE
  addition gives.
- **`stddev` uses the corrected two-pass sum** (Chan, Golub & LeVeque 1983).
  On clustered data it was up to 443,769 ulp off; it is within 9 ulp on the
  review's 10,000 cases. It is not correctly rounded.
- **The HTTPS fetch deadline counts the name lookup.** It started after
  `net_resolve_ipv4`, so a resolver sending stray replies stretched a fetch to
  38.6 s; it now ends at 30.0 s. The lookup itself cannot be cut (lib/net.cyr
  takes no deadline, ~32 s at worst), which is now documented, and a resolver
  deadline is an upstream ask.
- **More than 32 arguments is `ABACO_ERR_ARITY`**, not `ABACO_ERR_PARSE`.
- **`sinc_kernel`'s envelope computes |x| / hw first.**
  `sinc_kernel(5e-324, 5e-324)` was 0.005, not 0, and |x| past ~5.7e307 inside
  a finite half-width gave NaN.
- **The absolute-zero margin is 1e-12 K, not 1e-9.** −1e-9 K converted to a
  negative temperature.

### Changed

- **Differential, 97,944 records against 2.5.2:** 3 differ, all expected:
  `mean(-0, -0)` and `avg(-0, -0)` (now −0), and one `sinc_kernel` value
  (1 ulp, the reordered envelope).
- **Benchmarks:** an interleaved A/B against 2.5.2 (5–6 rounds, one core) has
  a median of 1.000 over 86 rows. `mean8` is 0.948. `mixed_ops_funcs`
  (`2^3 + sqrt(9) * 2`) reads 1.046 while `pow`, `eval_sqrt` and `mixed_ops`
  are each level, so that is layout. The new names sit last in their lookup
  buckets, so no existing name pays an extra compare.
- `dist/abaco.cyr` is 301,816 B / 7,369 lines (was 280,073 / 6,775).

## [2.5.2] — 2026-10-31

**`factor` and `totient` by Pollard–Brent rho.** Both trial-divided to √n
through 2.5.1: `factor(2147483647 · 2147483629)`, a 62-bit semiprime, took
2.1 s. Now it takes ~1 ms, and the evaluator's `totient` takes any i64. No
other answer changed, and every number under the old path is as fast as
before.

Suite 2291 → **2308** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; aarch64 (qemu) green.

### Changed

- **Factorization is trial division to 8191, then Pollard's rho in Brent's
  form** (`src/ntheory.cyr`; Pollard 1975, Brent 1980, in `docs/sources.md`).
  - What trial division leaves has every prime factor above 8191, so at most
    four. Rho splits it with f(y) = y² + c over `bayan_u64_mulmod`,
    multiplying 128 differences before each gcd, until the deterministic
    Miller–Rabin test (ADR 0003) accepts each part.
  - c runs 1 to 32. Should every polynomial fail, trial division past 8191
    finds the smallest factor, so `factor` always returns.
  - Results are the same as before: sorted, with repetition, and `totient`
    exact.
  - Any n below 8193² (≈ 6.7e7) still takes the trial-division path alone,
    and no allocation was added: the at most four rho primes sit in a 32-byte
    stack buffer.
- **The evaluator's `totient` takes any i64.** Through 2.5.1 it refused
  n > 10¹² with `ABACO_ERR_MATH` (`ABACO_TOTIENT_MAX`, removed), a cap that
  existed only because trial division to √n was slow. `totient(999999999999999)`
  is now 610154104320000. A result past 2^53 is rounded by `f64_from`, like any
  evaluator value.
- **Timings** (x86_64, one core):

  | Input | 2.5.1 | 2.5.2 |
  |---|---:|---:|
  | `factor(2147483647 · 2147483629)` | 2,061 ms | ~1.02 ms |
  | `totient` of the same | 2,059 ms | ~1.02 ms |
  | `factor(3037000493²)`, the largest prime square in i64 | 2,948 ms | ~4 ms |
  | `test_ntheory` (`test_top_of_i64`'s prime near 2^63) | ~10 s | 0.5 s |

  The worst case in an 814-number oracle run is 7.5 ms for `factor` and
  `totient` together. An interleaved A/B (6 rounds, one core) puts every
  existing ntheory row within 2 % of 2.5.1: `factor_small` and `totient` at
  1.000, `factor_large` at 1.018, `is_prime_*` and `next_prime` at 0.997–1.011.
  Two new rows track the rho path: `factor_semiprime62` and
  `totient_semiprime62`, 200 iterations each.

### Added

- `test_factor_rho` (15 asserts): two 31-bit primes, 3037000493², two and
  four primes just past the trial bound, the base-2..31 strong pseudoprime
  3825123056546413051, a semiprime below 2^53, 2^62, and 8191² on the
  trial-division path. Every case is exact for both `factor` and `totient`.
  With the sort removed, 3 of them fail.
- `fuzz_ntheory`: n built from 2–4 known primes (via `next_prime`, from
  below the trial bound up to ~2^31.5), so `factor(n)` must be exactly those
  primes and `totient(n)` their product formula. The oracle never calls
  `factor`. With the sort removed it fails within 2,000 iterations.
- `test_eval`: `totient(999999999999999)` and the totient of a semiprime below
  2^53, in place of the cap test.
- Verified against an independent Python factoriser over 814 numbers
  (semiprimes of two 31-bit primes, prime squares and cubes, products just
  past 8191, Carmichael numbers, edges, random 20–63-bit). There were 0
  mismatches on x86_64 and on aarch64 under qemu.

### Fixed

- `fuzz_eval`'s domain-cap oracle no longer expects the `totient` cap. It
  expects `ABACO_ERR_MATH` exactly when the literal parses to 2^63 or more:
  every 19-digit value from 2^63 − 512 up rounds there.

## [2.5.1] — 2026-10-31

Toolchain **Cyrius 6.7.9 → 6.7.18**, stdlib re-vendored (bayan 1.5.13 →
**1.11.1**, ganita 1.2.15 unchanged; sigil 3.13.11 → 3.13.15 for `-D ABACO_TLS`
builds). **abaco's source is unchanged**: `dist/abaco.cyr` differs from 2.5.0
only in its version header, and the sidecar is the same 12 leaves. A
97,944-record differential is identical on both pins. Two things change
through bayan: binaries grow ~340 KB, and a rates body that lists a currency
twice is refused.

Suite 2288 → **2291** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; aarch64 (qemu) green.

### Changed

- **Toolchain `6.7.9` → `6.7.18`**, stdlib re-vendored with `cyrius deps`.
  `cyrius.lock` pins 41 files, up from 33: `lib/slice.cyr` and seven
  `lib/unicode/` files join transitively, all through bayan. Every symbol abaco
  calls still exists. The 6.7.10–6.7.18 CHANGELOG (~4.4 MB) was read in four
  parts. The language changes in it are refusals of shapes abaco does not
  write. 6.7.11 now refuses a multi-value receive of the wrong arity, and
  abaco's 18 three-value fns all comply. 6.7.11 also makes a pair passed as a
  plain argument (`is_ok(_nl_parse_f64(..))`) the documented rule, which closes
  both 2.5.0 watch items. Differential: 97,944 records, the same corpus as
  2.4.13 and 2.5.0; **0 differ** between 6.7.9 and 6.7.18, no crash or hang.
- **Binaries grow ~340 KB from Cyrius 6.7.13** (bayan 1.9.0+). bayan is now one
  bundle (base64, CSV, u128, bigint, TOML, CYML, YAML, JSON, PDF and Markdown)
  that includes Unicode case-fold, category and normalisation tables for its
  Markdown reader, about 318 KB of string data. DCE removes no data. abaco needs
  bayan (`bayan_u64_powmod`, the rates JSON), so it cannot leave the tables out.
  - The smoke binary `build/abaco` is 83,704 → 425,152 B; its data segment
    grows 38 KB → 379 KB.
  - A program calling `amplitude_to_db`, `window_hann` and the evaluator is
    164,864 B on 6.7.12, 510,096 B on 6.7.13 and 507,064 B on 6.7.18.
- **A rates body that lists a currency twice is `AI_ERR_CURRENCY` from Cyrius
  6.7.18.** bayan 1.11.1 refuses a duplicate JSON object key, compared decoded,
  so `"\u0045UR"` is `"EUR"`. Through bayan 1.11.0 the body loaded. A repeated
  top-level `base` or `rates` still loads with the first one winning, on both
  pins: abaco reads those two keys with its own extractor. Probed on both pins;
  `test_ai` pins the refusal (3 asserts, which fail on 6.7.9).
- **`benches/bench.bcyr` returns its builtins' values.** Cyrius 6.7.17 refuses
  a statement that discards a value builtin's result (`f64_sqrt(x);`), and
  three bench bodies did. The bench file stopped compiling, and with it
  `cyrius lint` on that file. `_bench_sqrt`, `_bench_abs` and
  `_bench_batch_sqrt` return the value; the work timed is the same.
  abaco's sources and the bundle had no such statement.
- **`-D ABACO_TLS`: the native client is stricter** with a server that breaks
  the handshake rules (Cyrius 6.7.12 LIB-15, 6.7.14 LIB-8): an unsolicited or
  duplicate extension, trailing bytes, or an ALPN it did not offer is
  `AI_ERR_TLS`. A conformant server is unaffected, and `test_ccy_tls` passes
  unchanged (its servers are the stdlib's own `tls_accept`).
- **Benchmarks: no change from the toolchain.** An interleaved A/B of the same
  bench sources built on 6.7.9 and 6.7.18 (4 rounds, one core) has a median
  of 0.999 over 101 rows. `addition` is 410–417 → 431–440 ns, and `pow`,
  `tan`, `is_prime_large` and `lit_tie_1e23` are equal. The pinned trail
  agrees with the A/B to a 1.010 median, but reads ~8 % slower than 2.5.0's
  trail. That is machine state after a reboot: the 6.7.9 build itself now runs
  `addition` at 412 ns against the 385 ns it recorded. The trail's
  `mixed_ops` row (1,003 ns, against ~628 ns in the A/B) is noise.
- **bayan's `powmod` slowdown is unchanged in 1.11.1**: `bayan_u64_powmod`
  still shifts the exponent with a `_u128_lshr64` call per bit. Still on the
  roadmap, not yet reported upstream.

### Security (through the toolchain)

Four Cyrius 6.7.18 advisories fix code paths that abaco uses:

- **CYRIUS-2026-0040 (P2), `-D ABACO_TLS`.** Once a process had used more than
  63 crypto threads, threads shared crypto lanes. An on-path attacker with no
  key could then get a forged ChaCha20-Poly1305 record accepted. The 2.4.12
  upgrade note said shared lanes only made fetches fail; that was wrong, and
  the note now says so. From 6.7.18 lanes are a pool held only while in use.
- **CYRIUS-2026-0042 (P2), `-D ABACO_TLS`.** Chain verification ignored
  nameConstraints, so a name-constrained intermediate could vouch for any host.
- **CYRIUS-2026-0049 (P3), plaintext loopback fetch.** `http_get` had no
  deadline, so a stalled local rates server held the fetching thread. Now 5 s
  without progress or 30 s per exchange, reported as `AI_ERR_HTTP`.
- **CYRIUS-2026-0047 (P3), `CalcHistory_save_to_file`.** `file_write_atomic`'s
  temp file was briefly `0644 & ~umask` before taking a 0600 destination's mode.

`SECURITY.md` and the upgrade guide now recommend Cyrius ≥ 6.7.18 for HTTPS.

## [2.5.0] — 2026-10-31

Toolchain **Cyrius 6.6.20 → 6.7.9**, stdlib re-vendored (bayan 1.5.12 → 1.5.13,
ganita 1.2.14 → 1.2.15; sigil 3.13.10 → 3.13.11 for `-D ABACO_TLS` builds). The
bump changes nothing: a 97,944-record differential is identical on both pins.
The release removes five workarounds abaco carried for stdlib gaps that
Cyrius 6.6.13–6.7.9 closed: `tan` is the stdlib's, the HTTPS deadline is
lib/tls.cyr's, and abaco no longer re-checks IP-literal certificates, hand-lists
the TLS warm-up, or sets `TCP_NODELAY` on Linux only. **No result changed and no
error code changed.** It is a minor because it raises the Cyrius pin a consumer
needs: **≥ 6.6.13** for the bundle and **≥ 6.7.9** with `-D ABACO_TLS`.

Suite 2325 → **2288** asserts: 37 tested the removed IP check and 4 the removed
watchdog, and 4 are new. Fuzz 4/4 at 20,000 iterations; fmt / lint / vet clean;
aarch64 (qemu) green. `dist/abaco.cyr` is 274,744 B / 6,618 lines (was 286,298 B
/ 6,887), so consumers re-vendor.

### Changed

- **Toolchain `6.6.20` → `6.7.9`**, stdlib re-vendored with `cyrius deps`; the
  same 33 files are locked. 6.7.x is a language minor: `trait`, `const`,
  `true` / `false`, `do`, `dyn`, `!`, if-expressions, `loop`, compound
  assignment, tuples and named arguments. None of these collides with an abaco
  name. The 6.7.9 behaviour changes (pointer steps, unary `-` / `~` on a
  constant, method-call result types, module-scope `}`) need shapes abaco does
  not use. Bounds checking and checked `dyn` stay opt-in. Differential, as at
  2.4.13: 97,944 records, every evaluator function over special and dense
  arguments plus literals, number theory, units, NL, DSP and windows. **0
  records differ** between 6.6.20 and 6.7.9, and 0 between 2.4.13 and 2.5.0.
- **`tan` is the stdlib's `f64_tan`** (ganita 1.2.11, Cyrius 6.6.13). abaco's
  own fdlibm port (`_eval_tan` / `_eval_k_tan`, 2.4.10) is gone. ganita's is the
  same `s_tan.c` / `k_tan.c` kernel on the same `_f64_rem_pio2` reduction. All
  1,569 `tan` records are bit-identical, and timed alone the two cost the same
  (123–125 ns per call). This is what raises the bundle's floor to Cyrius
  6.6.13: on 6.6.12 a consumer's build fails naming `f64_tan`.
- **HTTPS (`-D ABACO_TLS`) now needs Cyrius ≥ 6.7.9**, and:
  - **The deadline is lib/tls.cyr's** (`tls_set_deadline`, 6.6.13), not a
    watchdog thread per fetch. Each step must finish within
    `CCY_TLS_STEP_MS` (10 s): the connect (`net_connect_nb`), the handshake,
    writing the request, and each response read. The whole fetch must finish
    within `CCY_TLS_DEADLINE_MS` (30 s). abaco re-arms the TLS deadline before
    each step at the sooner of the two.
    - A fetch starts no thread. The bound holds on macOS and Windows as well:
      lib/tls.cyr waits with `poll` / `WSAPoll` before every read and write.
      Through 2.4.13 it was Linux only, and elsewhere a fetch had only the
      socket timeouts.
    - Gone with the watchdog: `_ccy_wd_*`, the `CcyWd` enum, and the
      shutdown + `/dev/null` cut. Also gone: `SO_RCVTIMEO` / `SO_SNDTIMEO`
      (`CCY_TLS_TIMEOUT_S` became `CCY_TLS_STEP_MS`).
    - One tightening: the handshake must finish within 10 s as a whole, where
      through 2.4.13 each read inside it had 10 s.
    - Timings in the suite: a handshake drip is cut at 1,501 ms under a 1.5 s
      deadline, a post-request drip at 4,000 ms under 4 s, and a silent server
      at 10,011 ms. With the deadline disarmed, both drips hang until the
      suite kills them at 100 s.
  - **The IP-literal check is lib/tls.cyr's** (6.6.13 matches an IP literal
    against iPAddress SANs only, RFC 9525 §6.3). `_ccy_ip_host_ok`,
    `_ccy_cert_ip_san`, its DER walker `_ccy_der_tlv` and `CCY_TLS_LEAF_MAX`
    are gone. With them removed, `test_ccy_tls` still refuses `DNS:127.0.0.1`
    and `DNS:*.0.0.1` for `https://127.0.0.1`, so the library refuses them
    itself.
  - **`abaco_tls_init()` warms through `tls_init_main()`** (6.6.13), which
    covers the same initialisers abaco listed by hand. The lazy-init snapshot
    still shows no flag flipped by a later fetch. It is still required and still
    main-thread only. It now also refuses (`AI_ERR_TLS`, nothing touched) while
    the libssl backend is selected, since `tls_init_main` would then load
    libssl.
  - **`TCP_NODELAY` through `sock_set_nodelay`** (6.7.9), which sets it on
    Linux, macOS and Windows; through 2.4.13 abaco called raw `setsockopt` on
    Linux only. Read back with `getsockopt`: 0 → 1. This call is why a TLS
    build needs 6.7.9 (on 6.7.8 a consumer's build fails naming it).
  - **The CA-file cap is abaco's own `CCY_TLS_CA_MAX_CERTS` (300)**, not
    lib/tls.cyr's `TLS_CA_MAX_ROOTS`, which bounds nothing since 6.6.13 and is
    kept only as a name.
- **Comments made stale by Cyrius 6.6.13–6.6.20 reworded**, behaviour
  unchanged:
  - lib/tls.cyr now installs the parseable roots of a mixed CA file.
  - The libssl backend binds the host name since 6.6.13. abaco still refuses
    it: it drives the native backend only, and libssl is main-thread only.
  - A connection's record buffers are allocated once (the 32-read cap stays).
  - A fatal alert is `TLS_ERR_ALERT`; the `Content-Length` rule stays.
  - `fmt_int_buf` writes `len + 1` bytes since 6.6.18. The LaTeX buffer's
    72-byte high-water now comes from `fmt_float_buf`'s 43-byte touch.
  - `fmt_float_buf` handles |x| ≥ 2^63 since 6.6.20; the LaTeX switch to
    m × 10^e stays.
- **Kept: `parse_number`, not `f64_parse_n`.** The stdlib's parser has been
  correctly rounded since 6.6.13, and 6.7.9 adds the length-bounded
  `f64_parse_n`. Over 200,012 literals it is bit-identical to `parse_number`,
  and as fast on long ones. On the short literals that dominate expressions,
  `parse_number` is ~1.4× faster (63 vs 88 ns). Taking `f64_parse_n` would also
  raise the bundle's floor to 6.7.9. `_nl_parse_f64` keeps using
  `parse_number` too, so a literal means the same in both places.
- **Benchmarks:** the pinned trail's median ratio is 0.98 against 2.4.13. An
  interleaved A/B of the same benches, 4 rounds on one core, gives a median of
  0.995. The trail's ntheory deltas, up to +29% on `factor_small`, are equal in
  the A/B. `tan(1)` through the evaluator reads 718 → 758 ns, while the kernels
  timed alone are equal, so that is layout. The units rows swing ±30% between
  rounds of the same binary. The `ccy_cert_ip_san` row leaves the trail with
  the function.

### Added

- `test_ccy_tls`: `abaco_tls_init` under the libssl backend is refused, and
  touches neither sigil state nor the CA cache (4 asserts).

### Removed

- `_ccy_cert_ip_san`, `_ccy_der_tlv`, `_ccy_ip_host_ok`, `_ccy_nodelay`, the
  `_ccy_wd_*` watchdog and `_eval_tan` / `_eval_k_tan`: all private. The suite
  loses the tests and fuzz section that covered them: `test_der_tlv`,
  `test_cert_ip_san`, the watchdog socketpair cuts, and `fuzz_ai`'s
  generated-certificate SAN check.

## [2.4.13] — 2026-10-31

Toolchain **Cyrius 6.6.12 → 6.6.20**, stdlib re-vendored (bayan 1.5.9 → 1.5.12,
ganita 1.2.9 → 1.2.14; sigil 3.13.5 → 3.13.10 for `-D ABACO_TLS` builds).
abaco's own source changes are small: one null check, two TLS-path lines and
comments. The bump still changes what users see. **Eight transcendentals
return different, far more accurate results.** The sidecar shrinks to 12
leaves and the bundle now includes its own stdlib. Over HTTPS, a
ChangeCipherSpec flood is refused at once instead of being cut at the
deadline.

Suite 2300 → **2325** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; aarch64 (qemu) green. `dist/abaco.cyr` is **not** byte-identical to
2.4.12, so consumers re-vendor.

### Changed

- **Toolchain `6.6.12` → `6.6.20`**, stdlib re-vendored with `cyrius deps`. All
  15 declared modules still exist. `lib/poison.cyr` joins the vendored set:
  `lib/alloc.cyr` includes it only under `CYRIUS_POISON`, so nothing compiled
  changes. `cyrius.lock` now pins 33 files. The re-vendor also retires the
  pre-6.6.13 `lib/math.cyr`, which still defined `f64_le` / `f64_ge` /
  `f64_trunc`. 6.6.13 made those three compiler builtins (reserved names).
  abaco only calls them.
- **Eight functions return different results: ganita 1.2.10–1.2.14.** These are
  `asin`, `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh` and `atan2`, through
  the evaluator. A 97,944-record differential corpus was run on both pins. It
  covered every evaluator function over ~70 special arguments (NaN, ±Inf, ±0,
  2^63 edges, subnormals, the overflow edges), dense random arguments where
  ganita changed bodies, operators, 10,000 literals, number theory, every unit
  pair, NL, DSP and windows. **9,163 records differ, every one in these eight
  functions.** No error code changed and nothing crashed or hung, on either pin.
  Scored against mpmath at 400 bits:

  | Function | Records that differ | Worst error, 6.6.12 | Worst, 6.6.20 | Worst case, 6.6.12 |
  |----------|--------------------:|--------------------:|--------------:|--------------|
  | `asinh` | 1,273 | 99,566,017 ulp | 1.47 ulp | `asinh(1.4722811692840365e-08)` |
  | `sinh` | 2,250 | 39,273,792 ulp | 1.48 ulp | `sinh(2.9061825742632295e-08)` |
  | `atanh` | 1,295 | 31,549,692 ulp | 1.14 ulp | `atanh(2.7810959421352758e-08)` |
  | `tanh` | 1,610 | 22,353,364 ulp | 1.81 ulp | `tanh(2.7144580120743476e-08)` |
  | `acosh` | 660 | 540,576 ulp | 1.28 ulp | `acosh(1.000000312776238)` |
  | `cosh` | 1,102 | 495 ulp | 0.98 ulp | `cosh(-709.0886849252643)` |
  | `asin` | 201 | 40 ulp | 1.26 ulp | `asin(0.9999999)` |
  | `atan2` | 772 | wrong value | 0 ulp | `atan2(-0, -1)` = +π |

  - 8,721 of the differing results moved closer to the true value. The other
    442 moved away, all by under 2 ulp, inside ganita's stated 2.2-ulp bound.
  - The worst of the old errors were cancellation just above each function's
    small-argument cutoff (around 1e-8, a relative error of ~1e-8), plus
    `sinh` / `cosh` between 709 and their overflow at 710.48.
  - `atan2` now follows C99 F.9.1.4 for signed zeros and infinities:
    `atan2(0, -0)` = π (was 0), `atan2(-0, -x)` = −π (was +π) and
    `atan2(-0, 0)` = −0 (was +0). `-0` in an expression is negative zero
    (Cyrius 6.6.8's `f64_neg`).
  - The suite's 1e-9 tolerance saw none of these changes. `test_ganita_accuracy`
    now pins each worst case within 2 ulp, and every row fails on the 6.6.12 pin.
- **`dist/abaco.deps`: 15 → 12 leaves**, now compile-verified.
  - Cyrius 6.6.18 derives a sidecar from what the bundle needs to compile, no
    longer from `[deps].stdlib`.
  - The new list is `math string result alloc ganita fmt bayan vec hashmap str
    io http`. `syscalls`, `tagged`, `fnptr` and `net` are gone, still reached
    through these. `result` is new: it is where `Ok` / `Err` live.
  - Followed transitively, a consumer's `cyrius deps` no longer receives
    `tagged` or `boxed`. A consumer that used those without declaring them must
    now declare `tagged`. dhvani and jalwa already declare it.
- **`dist/abaco.cyr` carries a `# Requires` block** (Cyrius 6.6.18): twelve
  `include "lib/<leaf>.cyr"` lines, the sidecar's leaves, ahead of the first
  module. So `include "dist/abaco.cyr"` compiles alone. A consumer that also
  includes those files is unaffected, because include-once is keyed on the path.
  A bundle from before 6.6.18 reads STALE under `distlib --check`, which
  suggests `cyrius distlib --all`. abaco has no profiles, so a bare
  `cyrius distlib` writes the same two files.

### Changed — HTTPS (`-D ABACO_TLS` builds only)

- **`-D ABACO_TLS` now needs Cyrius ≥ 6.6.13** (sigil ≥ 3.13.6).
  `abaco_tls_init` no longer calls `_xp_init`, which sigil 3.13.6 deleted along
  with the lazy initialisation of X.509 parse scratch. On older toolchains the
  call still exists, but the warm-up would miss that table.
- **A ChangeCipherSpec out of place is now `AI_ERR_TLS` at once.** Through 6.6.12,
  lib/tls.cyr skipped plaintext CCS records without limit, during the handshake
  and after it. Only abaco's per-fetch deadline ended a CCS flood, as
  `AI_ERR_HTTP`. From 6.6.13 (CYRIUS-2026-0017, found by the 2.4.12 review) a
  second CCS in a TLS 1.3 handshake, or any CCS after it, is
  `TLS_ERR_PROTOCOL`. Measured: a flood is refused in 8 ms (was 1.5 s at the
  deadline), and a CCS after the request in 63 ms (was 4 s).
- **A fatal alert after the handshake, and a record longer than TLS allows, are
  now `AI_ERR_TLS`.** Before, lib/tls.cyr read the first as end of stream and
  the second as `TLS_ERR_IO` (`AI_ERR_HTTP`). They are now `TLS_ERR_ALERT` and
  `TLS_ERR_BAD_RECORD`. `_ccy_tls_err` already sent every non-IO code to
  `AI_ERR_TLS`, so only its comment changed.

### Fixed

- **`_ccy_load_body`: a refused allocation took SIGSEGV.** bayan 1.5.10
  (Cyrius 6.6.13) made `bayan_json_parse` return 0 when an allocation is
  refused, where it used to return a partial vec. abaco passed that straight to
  `vec_len`, which loads from address 0. Now `AI_ERR_CURRENCY`.
- **`tests/test_ccy_tls.tcyr` could pass a failing stall case.**
  - `_timed_child` ended with `sys_exit`, which is Linux's thread-only `exit`.
    The fetch's watchdog thread could still be alive, so the status the parent
    read was sometimes that thread's 0.
  - On the 6.6.12 pin, three children that printed a wrong code showed as one
    or two failures, varying run to run.
  - The timed children and the threaded child now end with `sys_exit_group`.
    The same three now fail every time on 6.6.12.

### Tests

- **`test_ccy_tls`, updated for the new pin (85 → 86).**
  - The three CCS stall cases now expect `AI_ERR_TLS` before the deadline. The
    slow case is refused at its *second* CCS, 200 ms in, because TLS 1.3 allows
    one.
  - A new `/drip` case stalls *after the request*: an application-data record
    header, then 1 byte every 250 ms. The deadline must still cut a stalled
    response, and the old CCS case no longer exercises that.
  - The fd-leak loop now takes its "cut by the deadline" fetch from the drip
    server, and adds a CCS refusal (alert + close).
  - The lazy-init snapshot drops `_xp_alloced`, which sigil deleted
    (`SNAP_N` 36 → 35). `_ecs256_inited` / `_ecs384_inited` stay: sigil 3.13.8
    keeps them as mirrors of its constant-time engine's flags.
- **`test_eval` +24:** `test_ganita_accuracy`, above.

## [2.4.12] — 2026-10-01

The roadmap's currency-TLS item: `CurrencyCache_fetch` over `https://`,
opt-in behind `-D ABACO_TLS`. A build without the define compiles no TLS code;
the only change it sees is one error code for `https://` base URLs.

### Added — HTTPS currency fetch (opt-in)

- **Turning it on.** Add `"tls"` to your own `[deps] stdlib`; abaco never
  lists it, and `dist/abaco.deps` stays the same 15 leaves. Then build with
  `-D ABACO_TLS` and call **`abaco_tls_init()`** once on the main thread
  before any thread fetches.
  - Cyrius 6.6.12's TLS stack builds its crypto tables lazily and without
    locks. Two overlapping first handshakes break every later one in the
    process, and a first handshake on a worker crashes the main thread's next
    one.
  - `abaco_tls_init()` builds every lazy table the native client reaches.
    It refuses to run off the main thread.
  - A fetch refuses with `AI_ERR_TLS` until init has run.
  - The suite snapshots the stack's lazy-init flags and checks that no fetch
    after init flips one, over a P-256 ECDSA chain and an RSA-signed chain
    with a P-384 leaf. 24 threaded fetches pass.
- **`CurrencyCache_set_ca_file(c, path)`** trusts only that PEM bundle and
  never falls back to the system store.
  - The path is copied, and the file is read into a buffer the cache keeps
    and reuses.
  - A file that is missing, empty or unreadable, has no certificate block, or
    has more than 300 certificates is refused before any socket.
- **What is verified, fail closed:**
  - **Chain:** it must reach a trusted root.
  - **DNS names:** matched against the certificate's dNSName entries.
  - **IPv4 literals:** matched against iPAddress entries only, as RFC 9525
    §6.3 requires. Cyrius 6.6.12's lib/tls.cyr also accepts a dNSName that
    spells the address, wildcards included (`DNS:127.0.0.1`, `DNS:*.0.0.1`).
    So abaco re-reads the verified leaf itself, with a bounded DER walker
    (`_ccy_cert_ip_san`).
  - **Backend:** the libssl backend is refused at build time, at runtime
    before connecting, and again in the connect hook, because it never checks
    the host name.
  - **TLS 1.3 only:** the native client does not offer 1.2 unless pinned to
    it, and abaco does not pin it.
- **Response framing.**
  - `Content-Length` is required and must match the body exactly, because
    lib/tls.cyr reports a fatal alert as end of stream.
  - Refused: `Transfer-Encoding`, differing or list lengths, obs-fold, and
    bare CR / LF or control bytes in the head.
  - Redirects are not followed.
- **Limits.**
  - Response ≤ 64 KB, request ≤ 2048 B, ≤ 32 reads per fetch.
  - 10 s per socket operation and **30 s for the whole fetch**.
  - Per-operation timeouts cannot bound a peer that sends a byte, or a
    plaintext ChangeCipherSpec record, just often enough; anyone on the path
    can do that without a key. So on Linux a watchdog thread per fetch shuts
    the socket and swaps in `/dev/null` at the deadline. Its state is one heap
    block per fetch, not a global.
  - Every exit path closes the TLS context and the socket. The suite checks
    the fd count across a loop over the error paths, the deadline cut
    included.
- **Error codes.** A network failure (refused, reset, timed out, cut at the
  deadline) is `AI_ERR_HTTP`, which is worth a retry. A TLS refusal (chain,
  name, backend, protocol, alert) is `AI_ERR_TLS`, which is worth reporting.
- **Cost** (x86_64, Cyrius 6.6.12):
  - Listing `tls` grows a DSP-only consumer's DCE binary from 93,656 B to
    ~557 KB even with no fetch, because of sigil's static tables.
  - With the define it is ~607 KB, and a consumer that fetches is ~897 KB.
  - Listing `tls` adds ~0.85 s to every compile.
  - `abaco_tls_init()` takes ~0.5 s and ~2.6 MB, once.
  - Each fetch keeps ~0.5 MB of heap (worst case ~1.5 MB) and takes ~30 ms on
    loopback.

### Changed

- An `https://` base URL in a build **without** `-D ABACO_TLS` is now
  `AI_ERR_TLS` (new, value 5, appended to `AiError`) instead of
  `AI_ERR_HTTP`. That build has no TLS client. A malformed `https://` URL is
  `AI_ERR_HTTP` in every build, under a stricter grammar:
  - the host is 1–253 bytes of letters, digits, `-` and `.`;
  - the port is 1–65535;
  - the path is visible ASCII.
- The size cost to builds without the define is 136 B, from the string data
  the always-compiled parsers leave behind DCE: the smoke binary is
  81,048 → 81,184 B, and a DSP-only consumer is 93,520 → 93,656 B.

### Fixed

- The plaintext fetch dereferenced `http_get`'s response without checking for
  0 (its out-of-memory return); it now answers `AI_ERR_HTTP`.
- CI's independent failure-count gate read the first `N failed` in a suite's
  output. `test_ccy_tls`'s threaded child prints its own count first, so a
  red suite could have been read as `0 failed`. Both Test jobs, x86_64 and
  aarch64, now take the last full `N passed, N failed (N total)` summary.

### Tests

- New `tests/test_ccy_tls.tcyr`, 85 asserts. It is hermetic: forked native
  `tls_accept` servers and raw misbehaving servers on 127.0.0.1, with fixture
  CAs, and every child has a timeout so a regression fails instead of hanging
  CI. It covers:
  - a trusted fetch, a wrong CA, a wrong name, and the IP-literal rules;
  - the CA-file cases, non-200 and 3xx responses, and framing violations;
  - five stall cases cut by the deadline, and the network/TLS error split;
  - fetch-before-init, the runtime libssl switch, and threaded fetches;
  - fd leaks;
  - the watchdog protocol, run against real cuts on a socketpair and
    deterministically.
- New `tests/test_ccy_tls_libssl.tcyr`, 7 asserts: a `-D CYRIUS_TLS_LIBSSL`
  build compiles no transport and refuses every `https://` fetch.
- `test_ai` 289 → 435: the always-compiled URL / request / response parsers,
  the DER walker over hand-built and truncated certificates, the PEM counter,
  and `https://` without the define.
- `fuzz_ai` fuzzes the URL split, the response split, the IP-SAN walker
  (certificates with a known answer, every truncation, mutated bytes) and the
  PEM counter.
- Mutation-checked:
  - dropping either libssl refusal, ignoring an unparseable CA bundle, or
    dropping the watchdog's `/dev/null` swap or its wait-before-close fails
    the suite;
  - dropping the watchdog, the IP check, the init guard or the length rule
    was already caught.
  - One mutant survives: the IP check passing a leaf it cannot read (over
    16 KB). The shipped code refuses it, but no fixture serves such a leaf.
- Fixtures are in `tests/fixtures/tls/` (`.crt` / `.der`, valid to 2126),
  regenerated by `scripts/gen-tls-fixtures.sh`.
- Suite 2062 → **2300** asserts in 9 files, green on x86_64 and on aarch64
  (qemu).

### Benchmarks

- New rows in `bench_eval`: `ccy_http_split` (a typical response's head and
  body) 2.35 µs, and `ccy_cert_ip_san` (the IP-SAN walk over a 460-byte leaf)
  235 ns. Neither runs unless a consumer fetches over HTTPS.
- A/B against 2.4.11, with each tree's own bench files, 7 interleaved runs
  pinned to one core, medians:
  - across the 83 shared rows the median change is 0.0%;
  - every row is within ±3.5%, except `round`, which moved 12 → 11 ns.

  The change touches only the currency code.
- The trail column reads 4–10% above 2.4.11's on rows 2.4.12 never touches
  (`is_prime_small` 2.41 → 2.54 µs, `kaiser_fill_1024` 149 → 157 µs). The
  machine was slower that day, not the code: in the same session 2.4.11 itself
  measured `is_prime_small` at 2.48 µs.

### Docs

- README "HTTPS currency fetch", the guide's 2.4.12 upgrade note (codes,
  steps, what is verified, costs), SECURITY.md's five new HTTPS rows,
  `docs/sources.md` (RFC 8446, 5246, 9525, 5280, 9110, 1945, 6761), and the error
  table in `docs/architecture.md`.
- **Filed upstream** in cyrius's `docs/development/issues/`, each with a
  repro that exits 2 on 6.6.12:
  - `2026-10-01-tls-native-no-deadline.md` (Medium): the native client has no
    deadline and skips plaintext ChangeCipherSpec records without limit;
  - `2026-10-01-tls-ip-literal-dnsname.md` (Low): an IP literal matches
    dNSName entries.


### Fixed

## [2.4.11] — 2026-09-30

### Changed

### Added

### Fixed

## [2.4.11] — 2026-09-30

The roadmap items abaco can close on its own after 2.4.10: literals rounded
correctly at any length, periodic windows, a committed stdlib sidecar, and a
lint-clean test tree. Currency TLS was studied and is ready behind a build
flag, but not shipped here (see Docs).

### Fixed — every literal correctly rounded

- A literal in an expression now parses to the round-half-even double of its
  exact decimal value at any length: normals, subnormals, underflow to +0, and
  +Inf from the IEEE overflow threshold 2^1024 − 2^970 up. 2.4.10 rounded once
  but could still land on the wrong side of a midpoint between two doubles:
  ~25% of an adversarial set of midpoints came out 1 ulp off (7,101 of 28,272),
  as did 4 of 22 edge cases. Now 0 of ~242,000 literals over four seeds, on
  x86_64 and aarch64, and 0 of over 400,000 more from two reviewers' own
  generators. The oracle is CPython's `float()`, checked against exact
  `Fraction` rounding.
- How: Clinger's fast path is unchanged (mantissa below 2^53, |exponent| ≤
  22). Past it, a double-double estimate with a derived error bound (below
  2^-99; worst measured 2^-103.7) is accepted only when it sits more than
  2^-32 ulp from a rounding boundary. Otherwise the literal's digits are
  compared exactly with the one midpoint in question, written out in a
  768-byte base-10^9 integer on the stack (Clinger's AlgorithmR, Gay's
  `bigcomp`). The comparison streams the digits straight from the input, so a
  literal of any length is decided in linear time with no allocation. On
  ordinary literals it fired 4 times in 29,493, all exact ties.
- Results that move, all by 1 ulp toward the correct double: literals on or
  near a midpoint. The edges follow the same rule: the exact midpoint between
  `DBL_MAX` and 2^1024 is now +Inf, and anything above 2^-1075 is now the
  smallest subnormal.
- Removed as dead code: `_mul_pow10_dd`, `_div_pow10_dd`, `_pair_scale_down`,
  `_scale_down_once`, `_dd_scale_pow2`. `_mul_pow10` / `_div_pow10` stay, on the
  same correctly rounded path.

### Added — periodic (DFT-even) windows

- `window_hann_periodic`, `window_hamming_periodic`, `window_blackman_periodic`,
  `window_kaiser_periodic` and `window_kaiser_periodic_fill`: Harris's DFT-even
  form (denominator `size`), for FFT frames and STFT. They use the same
  centred-phase evaluation, so `periodic(n, N)` equals `symmetric(n, N + 1)`
  bit for bit for N ≥ 2, and w(n) == w(N − n) exactly. `size + 1` is never
  formed. A 1-point window is [1], as in scipy (`fftbins=True`) and MATLAB.
- Hann and Hamming overlap-add to a constant at hop N/2 for even N, and
  Blackman at hop N/3 when 3 divides N. The tests check each sum within 2^-50
  for every such N ≤ 256.
- The symmetric windows return the same bits as 2.4.10 (208,560 values
  compared).

### Changed — `dist/abaco.deps` is committed

- The sidecar `cyrius distlib` writes beside the bundle lists the stdlib
  modules the bundle needs, and a consumer's `cyrius deps` reads it. It used to
  be gitignored because it listed every `[deps].stdlib` entry, including the
  test-only `assert`, `bench` and `args`. Those three are now included by the
  test, bench and fuzz files that use them, so the sidecar lists exactly the 15
  library modules. `cyrius.lock` drops 4 entries (36 → 32).
- The 15 are exactly the modules README lists, so a consumer that lists them
  vendors the same set as before. One that lists none now builds from the
  sidecar alone; checked with a probe consumer that declares no stdlib.
- CI and release run `cyrius distlib --check`, which byte-compares both files
  against a fresh regeneration. CI also fails if a test-only module reappears
  in the sidecar. Release no longer regenerates the bundle; a stale one fails
  it.

### Changed — lint

- The 11 lint warnings in the test and fuzz files are gone: all were lines
  over 120 columns, in `tests/test_{ai,dsp,eval}` and `fuzz/fuzz_eval`. They
  predate 2.4.10 and sat outside the gate, which linted `src/` only. The long
  JSON fixtures are now built from parts with a small `cjoin` helper, so their
  bytes are unchanged. CI's `Lint` step now covers `tests/`, `benches/` and
  `fuzz/` as well; a planted 131-column line in a test file fails it.

### Tests

- `test_eval` 706 → 898. `test_literal_midpoints` has 96 rows, each checked
  bit for bit and for no error. The rows cover:
  - classic hard cases;
  - exact midpoints up to 774 characters;
  - ±1 in the last and in a far digit;
  - truncations, with and without a far nonzero tail;
  - the 2^-1022, overflow and 2^-1075 boundaries;
  - literals of ~5,000 digits;
  - leading fractional zeros;
  - the neighbourhood of 1e23, the only power of ten in [1e-400, 1e400] that
    is a midpoint.

  Against 2.4.10's parser, 59 of its asserts fail.
- `test_dsp` 180 → 249. The periodic windows are checked:
  - against an independent reference, within a few ulp;
  - for bit-exact DFT-even symmetry over many sizes;
  - for `periodic(n, N) == symmetric(n, N + 1)`, bit for bit;
  - at the edge sizes;
  - for constant overlap-add.

  The suite's `ulp_dist` helper wrapped at a distance of exactly 2^63, which
  let `near_ulp` accept any value for one bit pattern per reference. It now
  saturates, and `test_ulp_dist` pins that with 16 asserts.
- `fuzz_eval` gains a literal-midpoint invariant with its own oracle:
  - it writes out a random double's midpoint with the harness's own big
    integer, which shares no code with the parser;
  - the midpoint goes into five literals (exact, padded, nudged up, nudged
    down, truncated), each in one of four spellings;
  - every literal must parse to the right neighbour, with ties to even.

  2.4.10 fails it on the first literal. 20,000 iterations take 2.5 s.
  Mutating the leading-zero shift is caught at CI's 1,000 iterations, and
  mutating the 1e23 length test is caught by the suite.
- Suite 1801 → **2062** asserts, green on x86_64 and on aarch64 (qemu).

### Benchmarks

The A/B against 2.4.10 used the same bench file with 7 interleaved runs pinned
to one core, and compared medians in both DCE and non-DCE builds.

- No existing row regressed: every one is within ±5%, with mixed signs.
- Literals off the fast path pay for the certification:

  | row | literal | 2.4.10 | 2.4.11 |
  |---|---|---|---|
  | `lit_sci_const` | `1.602176634e-19` | 473 ns | 523 ns (+10.6%) |
  | `lit_long40` | 40 digits | 762 ns | 785 ns (+3%) |

- The literals that take the exact comparison pay more. 2.4.10 answered the
  last two wrong:

  | row | literal | 2.4.10 | 2.4.11 |
  |---|---|---|---|
  | `lit_tie_1e23` | `1e23` | 367 ns | 579 ns |
  | `lit_near_mid` | the 1 + 2^-53 midpoint, written out | 854 ns | 1.46 µs |
  | `lit_mid_worst` | the 768-digit midpoint | 6.8 µs | 25.7 µs |

- The periodic windows cost the same as their symmetric partners (trail):
  Hann 58 / 59 ns, Blackman 98 / 96 ns, Kaiser 307 / 300 ns per sample; a
  1,024-point Kaiser fill 149 / 152 µs.
- New rows:
  - `window_{hann,hamming,blackman,kaiser}` and their `_periodic` partners;
  - `kaiser_fill_1024` and `kaiser_periodic_fill_1024`;
  - `lit_long40`, `lit_near_mid`, `lit_tie_1e23`, `lit_sci_const` and
    `lit_mid_worst`.
- This release's trail run is pinned to one core (`taskset -c 13`). An
  unpinned run, taken while another process was compiling on the machine, read
  10-19% slow on rows the release does not touch, so it was discarded.

### Docs

- Moving consumers onto a release, and auditing them for math they should take
  from abaco, is off the roadmap: it is the consumers' work. abaco's side is the
  README, the docs and the upgrade notes in `docs/guides/consuming-abaco.md`.
- The guide's 2.4.11 upgrade note covers the literal change, the periodic
  windows and the sidecar. Its DSP row now says correctly which arguments are
  plain integers: `samples_to_ms` takes an f64 sample count.
- **Currency TLS, studied, not shipped.** The stdlib's native TLS verifies the
  chain and the hostname and fails closed, on x86_64 and on aarch64. A
  prototype works behind `-D ABACO_TLS`, with a self-contained test (forked
  native `tls_accept`, fixture CA). It must be opt-in, because listing `tls` in
  `[deps].stdlib` grows the smoke binary 81,936 → 545,680 B. The roadmap item
  lists what must ship with it.
- **Filed upstream:**
  - ganita `2026-09-30-f64-tan-missing.md`: an fdlibm `tan`, so abaco can drop
    its kernel.
  - cyrius `2026-09-30-tls-libssl-backend-no-hostname-verification.md` (High):
    the libssl backend accepts a certificate for any name.
  - cyrius `2026-09-30-tls-first-use-thread-race.md`: first TLS use from two
    threads at once breaks every later handshake, and worker-then-main
    first use takes SIGSEGV.
  - cyrius `2026-09-30-tls-client-memory-and-alert-gaps.md`: about 1 MiB is
    retained per `tls_ctx_load_verify_locations` call, and a fatal alert
    reads as EOF.

## [2.4.10] — 2026-09-30

The abaco-side roadmap items left after the 2.4.9 audit. The items that need
another repo — consumer upgrades, currency TLS, and the fixes filed upstream
with ganita, bayan and cyrius — stay open on the roadmap.

Suite 1704 → **1801** asserts; fuzz 4/4 at 20,000; fmt / lint / vet clean; all
seven suites green on aarch64 under qemu, which CI now runs too. Cyrius 6.6.12
unchanged. `dist/abaco.cyr` is **not** byte-identical to 2.4.9.

### Added — `ABACO_ERR_ARITY`

A known builtin called with the wrong number of arguments — `sin(1, 2)`,
`max(1)`, `mean()` — is `ABACO_ERR_ARITY` (value 7, appended so every other
code keeps its number). It was `ABACO_ERR_UNKNOWN_FN`, the same answer as a
misspelt name. `Evaluator_eval_partial` treats it like an unknown name when it
comes from closing a call still being typed, so `2+max(7` still previews 2.

### Changed — function dispatch

`call_function` looks the name up once (`_fn_id`, bucketed by first byte) and
dispatches on an integer id, instead of comparing the name with up to 48
builtins in turn. In the bench trail `log2(1024)` went 966 → 822 ns, `pow`
1.30 → 1.16 µs, `trig_chain` 1.99 → 1.91 µs, `sin` 828 → 818 ns: the 2.4.9
audit's "~1.1 µs of a 1.7 µs call" estimate was high — most of a call is
tokenising and parsing. No result changes.

### Fixed — accuracy

- **`tan`** is fdlibm's `k_tan` on the stdlib's own `_f64_rem_pio2`, within
  1 ulp and correctly rounded at 97.6% of 30,008 sampled points (sin/cos
  division: up to 2 ulp, 69.7%). Its kernel is plain f64 arithmetic, so it gives
  the same bits on every target.
- **`factorial` / `n!`** is exact in i64 to 20!, then a double-double product
  over exact chunks of factors, rounded once: every n! for n ≤ 170 matches the
  exact value (170! was 4 ulp low).
- **`mean` / `avg`** is a compensated sum of the arguments scaled into [−2, 2],
  divided once with a correction: correctly rounded in 3,000 of 3,000 random
  cases checked against exact rationals (`mean(0.1, 0.2, 0.3)` is 0.2, was
  0.20000000000000004), and `mean(1e308, 1e308)` is 1e308 (was +Inf).
- **`stddev` / `stdev`** works on the same scaled arguments, so it neither
  overflows nor underflows: `stddev(1e200, −1e200)` is 1e200 (was +Inf) and
  `stddev(1e-200, 2e-200)` 5e-201 (was 0). It is the population form (divides
  by n); now documented.
- **Decimal literals** round once. A subnormal result is rounded straight to
  the subnormal grid from the double-double quotient (it was rounded to 53 bits
  and again on scaling down), and digits 19–36 are kept in a second mantissa,
  with a sticky bit beyond. On a 28,000-literal corpus (random 1–25 digit
  mantissas over the whole exponent range, plus shortest reprs) none is wrong
  (2.4.9: 320). On 9,000 adversarial literals at or within 1e-30 of a midpoint
  between doubles, 749 are wrong (2.4.9: 3,788): an exact tie written out past
  its 36th digit needs arbitrary precision, which abaco does not carry.
- **Windows are bit-exact symmetric.** Hann, Hamming, Blackman and Kaiser are
  evaluated on the centred phase π(2n − (N−1))/(N−1), which is exactly negated
  at N−1−n, and `sinc_kernel`'s envelope on |x|: w(n) == w(N−1−n) and
  k(x) == k(−x) bit for bit, so FIR taps built from them are exactly
  linear-phase (2.4.9: up to ~3 ulp apart; 11,998 asymmetric taps in the test).
  Values move by a few ulp at most.

### Changed — units

- **US short ton and UK long ton**, exact (2000 lb = 907.18474 kg and 2240 lb =
  1016.0469088 kg), as `short_ton` / `long_ton` with the aliases `short ton`,
  `us ton`, `long ton`, `imperial ton`. Bare `ton` stays the metric tonne. 112
  units.
- **A temperature below absolute zero is `UERR_CONVERT`** (−300 C converted to
  −26.85 K through 2.4.9). The check runs before the same-unit shortcut, and a
  1e-9 K margin keeps rounding at the boundary (−459.67 F) from refusing
  absolute zero itself.

### Changed — CI

A new `aarch64 (qemu)` job cross-builds and runs every suite and a fuzz smoke
under `qemu-aarch64`. Nothing tested aarch64 before (the 2.4.9 audit found a
row red there since 2.4.3). It runs in the release gate too, since the release
calls `ci.yml`. The full suite takes ~32 s under qemu.

### Tests

1704 → 1801 asserts: `test_arity_error`, `test_tan_kernel`, `test_stats_robust`,
`test_literal_rounding`, `test_window_symmetry`, `test_tons_and_absolute_zero`,
and `170!` pinned bit-exact. `fuzz_eval`'s call shape asserts
`ABACO_ERR_ARITY` on every wrong-count call. Against the 2.4.9 code the window
symmetry test reports 11,998 asymmetric taps and the tan rows fail on four of
ten inputs; the literal corpus and the 3,000-case mean check are the evidence
for those two.

### Benchmarks

Against 2.4.9 on the same machine:

- `tan(1)` 896 → 743 ns (one kernel instead of sin and cos).
- `mean(1..8)` 2.22 → 2.47 µs (+11%: the scaling, compensation and the
  corrected division).
- `170!` 662 ns → 1.68 µs. The first cut, a double-double multiply per factor,
  was 7.2 µs; grouping factors into exact chunks below 2^53 and running the
  product in i64 up to 20! brought it back. Exact for every n ≤ 170 either way.
- The function-dispatch rows above. `eval_sqrt` went the other way, 743 →
  808 ns (768-822 ns over three more runs): the old chain reached `sqrt` on its
  sixth `streq` and the new lookup on its fifth, so it saves nothing and pays
  for the arity check. Everything else is within run-to-run noise.
- New rows: `tan`, `mean8`, `factorial170` (bench_eval).

## [2.4.9] — 2026-09-30

The two items 2.4.8 filed — the `sqrt` bench-row collision and `binomial`
refusing results ganita cannot hold — and a project-wide audit: 15 areas plus
three gap probes (aarch64, the bundle inside dhvani and jalwa, error-code
precedence), every finding adversarially verified. 170 findings, 166 confirmed;
131 fixed in code, 22 in the docs, 11 deferred to the roadmap with a reason.
A final four-agent review of the finished diff found 14 more — two of them
defects the fixes had introduced — and all 14 are fixed here.
Report: [`docs/audit/2026-09-30-audit.md`](docs/audit/2026-09-30-audit.md).

**Re-vendor, and read the upgrade note** in
[`docs/guides/consuming-abaco.md`](docs/guides/consuming-abaco.md): several
answers change (all toward correct), unit lookup is stricter, and dhvani must
fix two `time_constant` call sites first.

Suite 938 → **1704** asserts, green on x86_64 and on aarch64 (qemu); fuzz 4/4
at 20,000 iterations; fmt / lint / vet clean; Cyrius 6.6.12 unchanged.
`dist/abaco.cyr` is **not** byte-identical to 2.4.8.

### Fixed — ⛔ every `batch_*` op corrupted the heap when `n` was odd

The ops passed `n` straight to the two-lane `f64v_*` intrinsics, which work in
pairs, so an odd `n` read one f64 past `src` and **wrote one past `dst`**, with
no error. Each op now runs the intrinsic on `n & ~1` and does the last element
in scalar code, and returns at once for `n <= 0`. `batch_scale` and `batch_mac`
also called `alloc(n * 8)` on every call (never freed, never checked): they now
use `f64v_scale` and `batch_fmadd`, which multiplies through a 64-element stack
chunk and then adds, so it is unfused on every target (aarch64 fused it, x86 did
not, so the two disagreed). `batch_sum` is compensated (Neumaier); plain
summation was ~92,000 ulp off on 10⁶ × 0.1. Neither live consumer calls a
`batch_` function.

### Fixed — ⛔ units resolved the wrong unit, silently

- Every symbol was also stored lowercased in the case-insensitive map, so keys
  collided: `mw` held milliwatt (registered after megawatt) and `kn`
  kilonewton. `nl_parse` lowercased its whole input, so every natural-language
  conversion took that path — "convert 5 MW to kW" answered 0.000005, and
  "10 kN to N" was incompatible units. Unregistered symbols landed on
  registered neighbours (`mHz` → MHz, `Mm` → mm, `Mb` and `b` → bytes, `Cal` →
  cal), and the plural strip made `ms` a metre, `ns` a newton, `Ws` a watt.
  **Symbols now match only as written; names and aliases match in any case**;
  non-SI abbreviations (`mi`, `lb`, `gal`, `MPH`) are aliases; a fixed list of
  lowercase SI spellings (`hz`, `ml`, `kw`, `c`, …) matches exactly as written
  (`reg_spelling`); a key two units claim is stored as ambiguous and refused;
  the plural strip applies to names only and needs a 3-byte singular. The
  `st` → semitone alias is gone (`st` is the stone). `metre`, `kilometre`,
  `centimetre`, `millimetre` and `tonne` resolve. A `NULL` query is
  `UERR_UNKNOWN` (was a SIGSEGV). Policy and rationale:
  [`docs/architecture/003`](docs/architecture/003-unit-registry-hashing.md).
- **Factors are exact.** The US/imperial factors were 6-digit truncations
  (lb = 0.453592, so 1 cup = 15.999946 tbsp, 1 gal = 3.999998 qt, and torr equal
  to mmHg). Every factor is now one ratio of two f64-exact integers, i.e. the
  correctly rounded value of its definition (1959 yard and pound, the 231 in³
  gallon, g₀, IT BTU, mechanical hp — cited in `docs/sources.md`), and a test
  checks all 88 non-base units bit-for-bit.
- Reciprocal units (`L/100km`) refuse a zero, negative, NaN, infinite or
  overflowing amount or result with `UERR_CONVERT` (a subnormal amount was +Inf
  with no error). `category_from_str` takes `category_name`'s own spellings
  ("Data Size") in any case; it took none of the 19.

### Fixed — ⛔ `factor`, `totient` and `next_prime` never returned near 2⁶³

`d * d <= n` wraps once d passes 3037000499, so for a prime in the top ~5.9e9
i64 values the loop ran ~2⁶² steps; `next_prime` past 2⁶³ − 25, the last i64
prime, walked into negative candidates forever. The trial-division bound is now
an exact `_isqrt(n)`, recomputed only when n shrinks (as fast as before on
`factor_large` and `totient`; +20 ns on `factor(360)`), and `next_prime`
returns 0 when no i64 prime lies above n. Also: `is_prime` allocated its
96-byte witness table on every call (now none); `mod_pow` returned 1 for a
negative exponent (now the u64 bit pattern, as bayan reads it); `totient(n)`
of a negative n answered n (now 0). The documented Miller–Rabin bound was ψ₁₃
(3.317e24) where the twelve witnesses give ψ₁₂ = 3.187e23 — still far above
i64, now stated right everywhere.

### Fixed — `binomial` past ganita's limit (filed at 2.4.8)

`binomial` / `choose` use the new `abaco_binomial`, which divides before it
multiplies — with g = gcd(C(n, i), i + 1) both quotients are exact — so every
C(n, k) that fits in i64 is exact (C(62, 31) and C(66, 33) are values; 2.4.8
refused them) and only a result past i64 is `ABACO_ERR_MATH`.

### Fixed — the evaluator

- **Bytes outside the grammar are a parse error.** They were skipped, so a
  pasted U+2212 minus made `−5+3` read as 8, `[2+3]*2` was 8 and `3²` was 3.
  `?` too — `nl_parse` drops a trailing one.
- **Malformed literals are refused**: a second `.` ends the literal (`1.2.3`
  was 1.23), an exponent needs a digit (`1e` was 1; `2e` is now 2 times e,
  like `2pi`), and a literal with no digit is an error, not 0.
- **Integer functions refuse fractions**, NaN and ±Inf: `3.9!` was 6,
  `factorial(2.5)` 2, `gcd(7.5, 5)` 1, `isprime(2.9)` 1. Now `ABACO_ERR_MATH`
  (`isprime` answers 0).
- **`%` with a subnormal divisor** terminates and is exact: the first 2.4.9
  cut scaled |b|·2^k in two steps that overflowed the exponent field, so
  `1e300 % 5e-324` looped forever and `1.4e293 % 5e-324` was -Inf.
- **Integer powers are double-double.** Plain f64 square-and-multiply lost up
  to 2.7e9 ulp (`1.0000000001^(2^40)`), `10^k` disagreed with the literal `1ek`,
  and a negative power that is a representable subnormal came back 0. Over
  2990 cases every normal result is now correctly rounded (one subnormal is
  1 ulp off). ADR-0002 updated.
- **`log(1000)` is 3** (was 2.9999999999999996, typed FLOAT): an exact power of
  ten answers its exponent. **`%` is exact** for every finite pair (`2^60 % 10`
  was 0) and `a % ±Inf` is the floored limit (was NaN).
- NaN propagates through `sign` / `sgn` (was 0), `min` / `max` / `atan2` (kept
  or dropped by argument order) and `median` (sorted wherever it landed).
  `round` is right at 0.49999999999999994 and for odd integers ≥ 2⁵² (it
  computed `floor(x + 0.5)`).
- **Error codes survive parentheses and arguments**: `2*(1/0+1)` is
  `DIV_ZERO`, `(171!+1)` `MATH`, `(x+1)*2` `UNKNOWN_VAR` — all were `PARSE`,
  and the argument loop no longer runs on after the first error.
- **`Evaluator_eval_partial`** re-evaluated the whole prefix once per stripped
  token — O(T²), 88 s on a 1000-token input — and reported success with a value
  for complete expressions that failed. It now re-parses at most a fixed few
  times — a back-off out of a call still being typed (`2+max(7` previews 2) —
  and returns a semantic error as is.
- **Memory.** Every evaluation took 16-33 KB from the never-freeing allocator
  (827 MB after 30,000 keystroke previews); each evaluator now owns a growable
  arena rewound per evaluation and passed down explicitly, so evaluation stops
  growing the heap — and simple expressions run 25-55% faster — and one
  Evaluator per thread stays safe (a first cut kept the arena in a global, and
  two Evaluators on two threads crashed). An identifier longer than 4096 bytes
  is a parse error, so no request outgrows an arena chunk.
  `Evaluator_set_variable` copies the name on first binding and updates in
  place after that. The exact-power-of-ten table is static (it was a heap pointer that
  dangled after `alloc_reset`).

### Fixed — natural language, history, currency

- `nl_parse` matches keywords on a lowercased copy but hands on unit words and
  expressions as typed; strips one leading verb before every form (so
  "convert 100 usd to eur" is a currency query and "what is 5 km in mi" a
  conversion); drops one trailing `?` or `.`; maps U+2212 to `-`. A currency
  query is exactly four words (`100 usd to eur * 2` converted 100).
  `_nl_parse_f64` is strict (one `.`, exponent digits, finite) and takes its
  value from the evaluator's correctly rounded `parse_number` (the stdlib
  `f64_parse` it used misread ~23% of two-decimal literals).
- `CalcHistory` is a real ring buffer (each push at capacity copied the whole
  history: 18.3 µs → 32 ns at 1000 entries); `get` out of range is 0; capacity
  ≤ 0 stores nothing. `from_json` requires a whole, well-formed JSON array
  (checked against RFC 8259 throughout, object interiors included) and stores
  nothing on error (it answered success for `hello world` and kept a
  prefix on failure); every JSON escape decodes, `\uXXXX` pairs included, and
  `to_json` escapes every control byte. `save_to_file` is atomic, and save and
  load share a 16 MiB bound (a history over 64 KiB saved and then never loaded).
- `CurrencyCache_convert` refuses a non-finite rate or result, or a rate that
  is not > 0 (a 0 rate from `set_rates`, or a tiny source rate, came back as
  +Inf with `AI_OK`). The loader requires the body to be one well-formed JSON
  document (a missing `:` made the next pair's value this key's rate), trims
  JSON whitespace from values (CRLF bodies lost their last rate), requires a
  flat `rates` object, and reads `base` / `rates` from the top level only (a
  `"base"` inside `"rates"` won). `CurrencyCache_new` copies the URL.

### Fixed — DSP and core

- `_bessel_i0` summed a fixed 29 terms, so I₀ and every Kaiser window were
  wrong for β above ~20; it now runs to convergence. Windows answer 0 outside
  `[0, size)` (they wrapped onto the cosine) and 1 for `size == 1`.
- The dB constants were each an ulp off despite their comment saying
  correctly rounded: `amplitude_to_db(1000)` is 60, not 59.999999999999986.
  `amplitude_to_db(NaN)` / `freq_to_midi(NaN)` are NaN (were -Inf, which in
  dhvani reported a NaN-poisoned buffer as silence). `amplitude_to_dbfs` takes
  `|x|`. `f64_rms2` uses `hypot` (overflowed above 1.3e154).
- **`time_constant` answers NaN for a sample rate that is not a finite value
  ≥ 1**, or a negative / non-finite time. dhvani passes the integer 48000,
  which reads as a subnormal f64, so every attack and release was `exp(-1)`;
  this makes that visible instead of plausible.
- `sinc_kernel` validates `half_width`; `f64_sinc` is 0 for |x| ≥ 2⁵² and ±Inf.
- `Value_to_latex` escapes LaTeX specials in TEXT (and truncates without
  splitting a UTF-8 sequence), renders FLOAT -0.0 as `-0.0`, and prints the
  right digits for subnormals.

### Changed — CI, release and scripts

- Lint gates on `cyrius lint --exit-with-count`'s status (an unreadable file
  passed); bench files are built fatally before the non-fatal timing run
  (2.4.7's `_bench_round` breakage passed CI), and duplicate bench names fail.
- `cyrius.lock` must exist, verify and not change on resolve; the installer
  comes from the pinned tag into a file (it was `main` through a pipe).
- Workflows default to `contents: read`; only the release job gets `write`;
  checkouts drop persisted credentials; the release action is pinned by SHA;
  the tag filter is plain semver (it accepted suffixes).
- The security scan names the real process wrappers and raw syscall numbers
  (its `sys_system` pattern named nothing).
- `bench-history.sh` runs every `benches/*.bcyr`, names a bench that fails to
  build or run (it exited 1 in silence), refuses duplicate row names — the
  `sqrt` collision filed at 2.4.8: the evaluator's row is now `eval_sqrt` — and
  stamps rows from an uncommitted tree `<hash>-dirty`. The `binomial` row is
  now `abaco_binomial`, so the trail does not splice ganita's series onto it.
- `fuzz/run.sh` and every harness reject a malformed iteration count (a typo
  ran 0 iterations and passed); run.sh caps each harness with `timeout`.

### Added

- `abaco_binomial`, `reg_spelling`, `ABACO_I64_MAX`, `ABACO_LAST_I64_PRIME`,
  `AI_HISTORY_MAX_BYTES`. Bench rows `abaco_binomial`, `eval_sqrt`,
  `nl_parse_convert`, `history_push_full`.

### Tests

938 → **1704** asserts. The audit's sharpest finding was gates that could not
fail: DSP helpers that accepted NaN as "near 0", a units fuzz identity check
that never read a factor, a rate oracle that called the function under test,
a percent-of injection test that never reached the needle, a depth test passed
by the token cap. Each was rewritten, and each new gate was run against the
2.4.8 code it guards: `test_dsp` 31 rows fail, `test_simd` 12, `test_eval` 58
(plus an 88 s run), `test_units` 70, `test_ai` 67 plus two crashes, and
`test_ntheory` hangs; `fuzz_eval`, `fuzz_ntheory`, `fuzz_units` and `fuzz_ai`
each catch the 2.4.8 code or a targeted mutant. New fuzz shapes: every named
function with 1-40 adversarial arguments against i64 oracles; the top of i64;
percent-of and literal strictness against a grammar written in the harness.

All seven suites also pass on aarch64 under qemu — after two `exp(1)` rows were
made ulp-tolerant and a truncating `2^0.5*2^0.5` row became `ev_near` (the
aarch64 stdlib polyfills are within 1 ulp, not bit-identical to x86; that row
had kept the aarch64 suite red since 2.4.3).

### Docs

`SECURITY.md`'s attack-surface table listed mitigations the code never had
(NaN/Inf "detected and returned as error", division by zero as `MATH`,
constant-time `mod_pow`) — rewritten. `docs/sources.md` cites every new
algorithm and unit definition. Corrected claims: the Miller–Rabin bound
(above); "subnormal literals are bit-exact" (2.4.0 — a few are double-rounded,
within 1 ulp); "`lcm` took SIGFPE on aarch64" (2.4.7 — aarch64 does not trap; it
returned a wrong value); "`tan` within 1 ulp" (~2 ulp); "dhvani should
re-vendor for `DSP_C0_FREQ`" (2.4.8 — dhvani does not call it); "no live
consumer" (dhvani and jalwa ship the 2.4.6 bundle). README, development guide,
architecture docs and ROADMAP.md swept for stale numbers and commands.

### Benchmarks

Interleaved A/B against 2.4.8 (DCE builds), three rounds of every file (nine
of `bench_units`): geomean **×0.94** over 78 common rows. Only what the
`bench-history.sh` trail (non-DCE builds) confirms is listed as a change.

- **Evaluator ×0.69** (geomean of `bench_eval`): no 16-33 KB allocation per
  evaluation any more — `addition` 826 → 379 ns, `division` ×0.44, `sin`
  ×0.66, `choose` ×0.76.
- `simd_mac_4096` ×0.82 (no scratch allocation); `category_from_str` ×0.68.
  (`is_prime` / `next_prime` read ×0.8 in the DCE A/B but are flat in the
  trail — a code-layout effect, not a win; the witness table no longer
  allocates, which shows in memory, not time.)
- Costs of correctness, all small: `round` 8 → 11 ns (it was `floor(x + 0.5)`,
  wrong at the edges); `amplitude_to_db` 37 → 46 ns and `time_constant`
  41 → 46 ns (NaN and domain checks); `factor_small` 109 → 131 ns (the exact
  `isqrt` bound — `factor_large` and `totient` unchanged); the tokenizer +4-5%
  (`tok_simple`, `tok_complex`: the stricter literal grammar). The first cut of the
  overflow fix, `d <= n / d`, doubled `factor_large`; and the stdlib
  `f64_le` / `f64_ge` / `f64_trunc` are calls, not builtins, which doubled
  `round` until the hot paths moved to the builtin comparisons.
- `bench_units`: lookup rows sit inside the per-process hash-seeding spread
  (minimums within ±15% both ways); `registry_creation` +16% (138 → 159 µs,
  once per registry) for the larger alias table and the collision check.
- New rows: `history_push_full` 32 ns (18.3 µs on 2.4.8's code);
  `nl_parse_convert` 1.76 µs (1.14 µs on 2.4.8 — it now splits the text twice
  to keep case); `abaco_binomial` 128 ns where ganita's `binomial` was 120 ns.

## [2.4.8] — 2026-09-30

The two correctness bugs 2.4.7 found in passing and filed, now fixed. Neither
is new: the pitch reference has been wrong since the Cyrius port, and the two
evaluator functions have answered out-of-range results as ordinary values for as
long as they have existed. Both change what consumers get, so **dhvani and
Abacus should re-vendor**.

Suite 909 → **938** asserts; fuzz 4/4 at 20,000 iterations; fmt / lint / vet
clean; Cyrius 6.6.12 unchanged. `dist/abaco.cyr` is **not** byte-identical to
2.4.7.

### Fixed — ⛔ the pitch reference was 2% sharp, so every pitch class ran flat

`DSP_C0_FREQ` was `0x4030_B400_0000_0000`, which is **16.703125 Hz** — not the
16.3516 Hz its comment and `docs/sources.md` give. `freq_to_pitch_class` and
`freq_to_octave` compute `round(12 · log2(freq / C0))`, so every result was
0.368 semitone flat, and any tone more than ~0.13 semitone flat of a note read
as the note below it: 435 Hz (a slightly flat A4) was G#, 257 Hz was B3 rather
than C4, 60 Hz was A# rather than B, and 16 Hz fell "below C0" (-1) instead of
rounding to C0. Now `0x4030_5A02_50C2_B956`, the correctly rounded
440 / 2^(57/12) = 16.351597831287414 Hz (0.2 ulp from the true value), which is
also the module's own `midi_to_freq(12)`. Same failure class as the 2.3.2 dB
constants: a hex bit pattern nobody decoded. A decode of every other hex-encoded
f64 constant in `src/` finds no other mismatch.

In the differential corpus every one of the 70 pitch-class and octave rows now
matches true 12-TET; the six that changed were all wrong before (e.g. 44,100 Hz
was E, not F).

### Fixed — `binomial` and `lcm` answered out-of-range results as values

- **`binomial` / `choose` passed ganita's -1 error sentinel through** as the
  answer, with no error: `binomial(-1, 2)`, `binomial(2, -1)`, and anything too
  large to hold, such as `binomial(100, 50)`, all evaluated to -1. Every valid
  C(n, k) is ≥ 0 (k > n is 0), so a negative result now sets `ABACO_ERR_MATH`.
  ⚠ ganita multiplies before it divides — its last step holds C(n, k) · k — so it
  also refuses results above `i64_MAX / k` that would fit: C(62, 31) ≈ 4.65e17 is
  the first central case, and ganita is exact through C(61, 30). Those are now
  an error rather than -1; the limit is ganita's to lift, and a test pins it so
  the day it lifts cannot go unnoticed.
- **`lcm` wrapped silently past i64** — the stdlib computes `(a / gcd) · b` with
  no overflow check, so `lcm(2^62, 3)` answered 2^62. The evaluator now refuses
  the product first: for positive a and b it fits exactly when
  `a / g ≤ i64_MAX / b` in integer division. `lcm(3037000498, 3037000499)`, just
  under the limit, still comes back.

In the corpus 256 `binomial` / `choose` rows change — every one from a negative
value with no error to `ABACO_ERR_MATH` — and no other evaluator row does.

### Added

- Benchmark rows `pitch_class` (bench), `lcm` and `choose` (bench_eval). The
  evaluator's binomial row is `choose`, its alias, because the trail keys rows by
  name alone and `bench.bcyr` already has a direct `binomial` row. (`sqrt`
  already collides that way — `bench-latest.md` shows `f64_sqrt`'s row twice and
  never the evaluator's; filed.)

### Tests

`test_chromagram` +11 and `test_binomial_lcm_overflow` (18). Discrimination,
measured: with the old constant 6 `test_dsp` rows fail (the C0 ↔
`midi_to_freq(12)` check and five off-centre tones); with 2.4.7's `eval.cyr` the
7 "was" rows in `test_eval` fail. The guards — in-tune notes, whole octaves,
`binomial(61, 30)`, the largest `lcm` that fits — pass both ways.

### Benchmarks

Interleaved A/B against 2.4.7, five rounds: geomean ×0.99 across 63 rows. The new
checks cost nothing measurable — evaluator `lcm` ×1.015 and `choose` ×1.006,
both inside the run-to-run spread; `pitch_class` is unchanged (only a constant
moved).

## [2.4.7] — 2026-09-30

Toolchain **Cyrius 6.6.2 → 6.6.12**, stdlib re-vendored (bayan 1.5.5 → 1.5.9,
ganita 1.2.4 → 1.2.9), and `cyrius.cyml` reduced to data.
The bump was **not** source-neutral. Cyrius 6.6.8 changed what `f64_to` returns
out of range — NaN → 0, x ≥ 2^63 → `i64_MAX`, x < -2^63 → `i64_MIN`, where x86
had answered `i64_MIN` for all of them — and the evaluator had been using that
`i64_MIN` as its integer-domain check. Against the 2.4.6 source on the new pin,
`nextprime(1e300)` never returned, `lcm(-1e300, 1e300)` died with SIGFPE,
`(-1)^(2^63)` answered -1, `2^63` came back as the integer 9223372036854775807,
and NaN reached `factorial` / `nextprime` / `totient` / `fib` as 0 and was
answered. One checked conversion closes all of it, under either convention —
which matters, because consumers compile `dist/abaco.cyr` with their own pin.

Suite 827 → **909** asserts; fuzz 4/4 at 20,000 iterations (one new invariant);
fmt / lint / vet clean. `dist/abaco.cyr` is **not** byte-identical to 2.4.6.

### Changed

- **Toolchain `6.6.2` → `6.6.12`**, stdlib re-vendored. All 18 declared modules
  still exist and none lost a public symbol; `chrono` and `alloc_cx` join the
  vendored set transitively (through `hashmap`'s hash seeding, and `alloc`). bayan 1.5.9 and
  ganita 1.2.9 are the newest releases with source changes (ganita 1.2.10 is a
  toolchain/coverage bump with none), and abaco has no git deps to update.
- **`cyrius.lock` is new — commit it.** `cyrius deps` now writes one for a
  stdlib-only project (Cyrius 6.6.9): the 36 vendored files' hashes plus a
  `cyrius 6.6.12` trailer (6.6.4), so a stdlib snapshot that changes under an
  unchanged pin is refused instead of silently re-vendored.
- **`cyrius.cyml` is data only.** Its comments had become a ledger: the history
  of the 6.2.x stdlib re-batch, a `[lib.abaco]` rationale that stopped being true
  at 2.4.6 ("the flat `[lib]` form is gone" — it is what the file declares), and a
  claim that abaco reaches bayan through back-compat aliases, false since 2.3.0.
  The two durable rules they carried — `[lib].modules` keeps `src/main.cyr`'s
  include order, and never moves to `[build].modules`, which Cyrius inlines ahead
  of the entry (re-verified on 6.6.12: 212 duplicate-fn warnings) — now live in
  `CLAUDE.md`, beside a rule that the manifest stays data.
- **Stale procedure removed.** `CLAUDE.md`, `README.md`, `.gitignore`,
  `scripts/version-bump.sh` and ADR 0001 still taught
  `cyrius distlib abaco && mv dist/abaco-abaco.cyr dist/abaco.cyr`, which the
  2.4.6 `[lib]` switch retired; all now say `cyrius distlib`. The "fmt / lint /
  doc take ONE path" warnings in `CLAUDE.md`, `CONTRIBUTING.md` and `ci.yml` are
  gone too: Cyrius 6.6.5 made them take several (checked here — an indentation
  fault in the second of two files fails `fmt --check` in either order).
- `benches/bench.bcyr`: `_bench_round` → `_bench_round_half_away`. `lib/bench.cyr`
  took that name at 6.6.5 for its own `_bench_round(ps)`, and a same-name fn of a
  different arity is a compile error, so the bench stopped building on the new
  pin. The row is still labelled `round`, so the CSV trail continues.

### Fixed — ⛔ out-of-range `f64_to` became a wrong answer (Cyrius 6.6.8)

`abaco_f64_to_i64` (`src/core.cyr`) returns `Ok(trunc(x))` for -2^63 ≤ x < 2^63
and `Err(0)` otherwise, deciding the range with two ordered comparisons (which a
NaN fails) instead of trusting the builtin's out-of-range answer. Every
conversion of a user-controlled f64 now goes through it — `eval_pow`, postfix
`!`, `factorial` / `isprime` / `nextprime` / `prevprime` / `totient` / `fib`,
`gcd` / `lcm` / `binomial`, `Evaluator_eval_value`, and the chromagram helpers.

| Input | 2.4.6 on 6.6.2 | 2.4.6 on 6.6.12 | 2.4.7 |
|-------|----------------|-----------------|-------|
| `(-1)^(2^63)` | 1 | **-1** | 1 |
| `(-2)^(2^63)` | +Inf | **-Inf** | +Inf |
| `(-0.5)^(2^63)`, `(-0)^(2^63)` | +0 | **-0** | +0 |
| `2^63` as a `Value` | FLOAT 2^63 | **INTEGER 9223372036854775807** | FLOAT 2^63 |
| `(sqrt(-1))!`, `factorial(sqrt(-1))` | `ABACO_ERR_MATH` | **1** | `ABACO_ERR_MATH` |
| `nextprime(sqrt(-1))` | `ABACO_ERR_MATH` | **2** | `ABACO_ERR_MATH` |
| `totient` / `fib` of NaN | `ABACO_ERR_MATH` | **0** | `ABACO_ERR_MATH` |
| `prevprime(1e300)` | `ABACO_ERR_MATH` | **2^63** | `ABACO_ERR_MATH` |
| `nextprime(1e300)` | `ABACO_ERR_MATH` | **never returns** | `ABACO_ERR_MATH` |
| `freq_to_pitch_class(+Inf)` / `freq_to_octave(+Inf)` | -1 / -1 | **7 / 768614336404564650** | -1 / -1 |

The exponent row is the subtle one: 2^63 saturates to `i64_MAX`, and `f64_from`
rounds `i64_MAX` straight back up to 2^63, so the round-trip that classifies an
exponent as integral *passed* — with an odd integer. `nextprime` overflowed
`n + 1` and walked the negative numbers. On aarch64, where `f64_to` has always
saturated, every row in the middle column was live at every pin.

**Behaviour-preserving, measured.** A 17,597-record differential corpus — every
evaluator function over ~60 special and ordinary arguments, 3,000 random literals,
1,200 random powers, and the DSP / units / NL / LaTeX / number-theory surface — is
byte-identical between 2.4.6 and 2.4.7 on the **6.6.2** pin except for the
`gcd` / `lcm` / `binomial` rows below. The fix changes nothing that worked, under
the old convention too.

Also corrected: comments in `src/eval.cyr`, `src/core.cyr` and the tests that
stated x86's pre-6.6.8 answer as a universal fact, and one in `eval_pow` that
still said `f64_exp2` is NaN for every non-finite argument — false since 6.6.1.

### Fixed — `gcd` / `lcm` / `binomial` had no domain check at all

NaN, ±Inf and |x| ≥ 2^63 went straight into i64 arithmetic, answering garbage
that moved with the toolchain (`gcd(1e300, 6)` was -2 on x86 through 6.6.7 and is
1 from 6.6.8, with no error either way) and, from 6.6.8, SIGFPE:
`lcm(-1e300, 1e300)` saturates to `i64_MIN` and `i64_MAX`, the stdlib `gcd` of
those is -1, and `i64_MIN / -1` traps. They now set `ABACO_ERR_MATH`.

`lcm` now converts magnitudes, as `gcd` always has, so both have the domain
|x| < 2^63. That also closes a SIGFPE that pre-dates this release and fired on
**every** toolchain: the stdlib pair negates negative operands, `0 - i64_MIN` is
`i64_MIN` again, the stdlib `gcd(i64_MIN, 5)` is -1, and
`lcm(0-9223372036854775808, 5)` divided `i64_MIN` by it. Every other `lcm` result
is unchanged — the stdlib returns |lcm| whatever the operand signs. In the corpus,
1,078 rows change, every one of them to `ABACO_ERR_MATH` and every one with an
out-of-domain argument; the 1,226 in-domain rows are identical.

### Fixed — the currency cache's loopback exception was a prefix match

`_ccy_validate_url` accepted plaintext `http://` only for local development, but
tested for it with a bare prefix, so remote names that merely *start* with a
loopback one passed: `http://localhost.<any domain>`, `http://127.0.0.1.<any
domain>` — names DNS can point anywhere. That was inert while `lib/http.cyr`
could reach no host at all; Cyrius 6.6.9's `http_get` resolves names and
connects, which made them a plaintext rate fetch from a remote server — the
poisoning the HTTPS rule exists to stop (audit §4.3). The loopback name must now
be the whole host: end of URL, a port, or a path. `https://` URLs were never
exposed — `http_get` has no TLS and refuses them before any lookup. `fuzz_ai`
gains the invariant, mirrored so rejecting all loopback cannot pass.

### Inherited from the toolchain — no abaco change

- **`sin` / `cos` / `tan` are within 1 ulp for every argument** (6.6.9 took x86
  off bare x87 `fsin` / `fcos`). On the 6.6.2 pin `sin(1e300)` answered **1e300**
  and `tan(1e300)` answered 1 — x87 leaves an operand with |x| ≥ 2^63 untouched —
  `sin(pi)` was 1.6e11 ulp off, and `sin(1e12)` about 9e6. Every trig row that
  changed in the corpus is now within 1 ulp of glibc, most bit-exact; a few
  mid-range arguments where x87 happened to round correctly moved by 1 ulp
  (`sin(±2.5)`, `tan(±2.5)`, `cos(1000)`, `tan(1000)`). DSP rows built on them moved too:
  `f64_sinc`, `sinc_kernel`, and the pan / crossfade endpoints, where `cos(π/2)`
  is now the correctly rounded 6.123233995736766e-17.
- **Unary minus on zero gives -0** (6.6.8 made x86 `f64_neg` a sign-bit flip; it
  computed `0 - x`). `-0` in an expression is negative zero now, so `(-0)^(-1)`
  is -Inf as C99 F.10.4.4 requires (was +Inf).
- `http_get` connects since 6.6.9 (see above); `f64_parse` is unchanged.

### Tests

Suite 827 → 909: `test_checked_int_conversion` (30), `test_gcd_lcm_binomial_domain`
(17), `test_trig_large_arguments` (14), `test_unary_minus_zero` (7) in `test_eval`;
`test_security_loopback_must_be_whole_host` (11) in `test_ai`; three non-finite
rows in `test_chromagram`. Discrimination, measured: with the call sites
reverted (the helper kept so the file compiles) 18 `test_eval` and 2 `test_dsp`
assertions fail, `nextprime(1e300)` and `nextprime(2^63)` hang, and both `lcm`
rows die with SIGFPE; with the old validator the six loopback lookalikes fail
and `fuzz_ai` trips on its first. The same fixed suite on the 6.6.2 pin fails
only the 10 toolchain pins (7 trig, 3 unary minus) — the conversion rows pass
there too.

### Benchmarks

Interleaved A/B on one machine, 2.4.6 on 6.6.2 against 2.4.7 on 6.6.12, median of
three rounds: geomean ×0.97 across 77 benchmarks. `pan_center` and
`crossfade_mid` 101 → 64 ns — `sin` / `cos` through the fdlibm port rather than
x87. Nothing else moved outside noise. The `bench_units` rows swing up to 5× from
one process to the next (per-process hash seeding), so they were re-run for ten
rounds: geomean ×0.94, and no row's range separated from the other side's.
Miller–Rabin is flat — `bayan_u64_mulmod` is byte-identical. ⚠ 6.6.x also
reworked `lib/bench.cyr`'s statistics (picosecond means, a new min / max), so
`bench-history.csv` rows either side of this bump are not strictly comparable.

### Not fixed — found in passing, filed in `docs/development/roadmap.md`

- ⛔ `DSP_C0_FREQ` encodes **16.703125 Hz**, not the 16.3516 Hz its comment and
  `docs/sources.md` give: every pitch class and octave is computed 0.368 semitone
  flat, so a tone ~0.13 semitone flat of a note — 435 Hz for A4 — lands on the note
  below. Present since the Cyrius port; the same failure class as the 2.3.2 dB
  constants.
- `binomial` passes ganita's -1 error sentinel through as a value:
  `binomial(-1, 2)` answers -1 with no error.
- `lcm` of in-range operands whose product overflows wraps silently
  (`lcm(2^62, 3)`).
- Whether to commit the `dist/abaco.deps` sidecar, now that its name matches what
  a consumer's `cyrius deps` looks for.

## [2.4.6] — 2026-09-11

### Changed

- **Toolchain `6.5.35` → `6.6.2`.** Migrated to the `Result` value form:
  4 first-party file(s) changed. Every surface re-verified — build, tests, and any
  bench/fuzz/distlib target the repo ships.
- **`cyrius.cyml` declares a flat `[lib]` again** (was `[lib.abaco]`), so a bare
  `cyrius distlib` writes the consumer path `dist/abaco.cyr` directly — no profile
  argument, no rename. CI and release regenerate the bundle that way.
- `prevprime`, the evaluator's only `Result`-consuming builtin, gained eval-level
  coverage for both arms (`test_prevprime_err_arm`), and `prev_prime`'s pair form
  is pinned in `test_ntheory`. Suite 813 → 827.

(First appended below the link references; moved into order at 2.4.7.)

## [2.4.5] — 2026-08-22

**2.4.4 broke CI on the clean path.** The security-scan hardening shipped in
2.4.4 made every run of that step exit 1 with no output — including runs where
nothing was wrong. One line, and the irony is exact: the release whose theme was
"gates that were checking nothing" replaced an inert gate with a broken one.
Fixed here, along with the same latent hazard on the Test step, which is
pre-existing and would have swallowed 2.4.4's new failure-count reporting the
first time a suite went red.

CI-only. No source change: `dist/abaco.cyr` is byte-identical to 2.4.4 apart
from its version header. Suite **813 asserts**; fuzz 4/4 at 20,000 iterations;
fmt/lint/vet clean; zero warnings across all 15 build targets.

### Fixed — ⛔ the 2.4.4 security scan failed on every clean run

2.4.4 split the scan's `grep | awk` pipeline in two so it could inspect grep's
exit status and reject a malformed pattern:

```bash
hits=$(grep -rnE "$pat" src/ 2>/dev/null); rc=$?
```

**`grep` exits 1 when it finds nothing — which is the passing case.** GitHub
runs every step under `bash -e`, so the assignment took that failing status as
its own and the shell exited *at the first `scan` call*, before `rc=$?` was ever
evaluated. The step produced no `FAIL:` line, no `::error::`, not even its
closing `security scan complete` — just `Process completed with exit code 1`.
The previous form was accidentally safe: the pipeline ended in `awk`, which
exits 0 whether or not grep matched.

Fixed by putting the assignment in a `||` list, which `bash -e` exempts (it
only exits on the *last* command of such a list), so "no match" is observed
rather than fatal while a genuine rc=2 still reports:

```bash
rc=0
hits=$(grep -rnE "$pat" src/ 2>/dev/null) || rc=$?
```

⛔ **This is a regression I introduced in 2.4.4 and did not catch**, because the
2.4.4 verification ran the scan's *logic* — patterns against fixtures, in an
ordinary shell — rather than the *step* under the interpreter GitHub actually
uses. `bash -e` is the whole defect. Every runnable step in `ci.yml` is now
verified by extracting its `run:` block from the YAML and executing it under
`/usr/bin/bash -e` against the real tree; all 12 pass. The scan itself is
re-verified end to end: clean against `src/`, exit 1 with `src/main.cyr:12` when
a `syscall(59, 0)` is planted, and `::error::` on a deliberately malformed
pattern.

### Fixed — the same hazard on the Test step, on the failure path

`out=$(cyrius test "$t" 2>&1); rc=$?` has the same shape and pre-dates 2.4.4,
but fires in the mirror case: `cyrius test` exits non-zero for a **red** suite,
so under `bash -e` the step died at the assignment — before `rc` was captured,
before the per-suite `FAIL:` line printed, and before the failure-count gate
2.4.4 added ran at all. The job still went red, so nothing shipped broken, but
it went red *silently*, without naming the suite or the count — which is most of
what that gate exists to tell you.

Now uses the same `|| rc=$?` form. Verified on both paths: all-green exits 0 and
reports `asserts passed: 813`; one injected failing assertion exits 1 and prints
**both** gates firing — `FAIL: test_simd (exit 1)` and
`FAIL: test_simd (1 assertions failed)`.

### Changed

- **`/bench-results.txt` is gitignored.** The `Bench (non-fatal)` step tees its
  output there in the repo root — ephemeral on a runner, but it dirties a local
  tree whenever that step is run by hand, and would ride along on a
  `git add -A`. Same class as the `dist/*.deps` sidecar ignored at 2.4.3. The
  tracked benchmark trail remains `bench-history.csv`.

## [2.4.4] — 2026-08-22

**The gate that could not fail, and the nine findings behind it.** 2.4.3's audit
opened ten follow-ups; this release closes nine of them. The headline is that
**abaco's CI could not fail on a failing assertion** — every `.tcyr` discarded
the failure count and returned 0, so a red suite exited 0 and shipped green.
Everything else here was found by the same audit: two more silent wrong answers
in `eval_pow`, a `Value_to_latex` that printed the integer part of every float,
a security comment whose stated mechanism does not exist, and three release-
process gates that were checking nothing.

A deliberate cleanup batch rather than the usual one-change-at-a-time release.
Each fix is independently discrimination-proven — reverting it fails a named,
counted set of assertions and nothing else.

Suite **813 asserts** (was 729); fuzz 4/4 at 20,000 iterations; fmt clean under
a **widened** gate; lint/vet clean; zero warnings across all 15 build targets.
`dist/abaco.cyr` is **not** byte-identical to 2.4.3 — consumers must re-vendor.

### Fixed — ⛔ CI could not fail on a failing assertion

`lib/assert.cyr`'s `assert_summary()` **returns** `_assert_fail`. All seven
`.tcyr` files called it and then `return 0;`, throwing that value away, and
`main`'s result is what reaches `syscall(SYS_EXIT, r)`. `.github/workflows/ci.yml`
gates on the exit code and otherwise greps only for `'[0-9]+ passed'` — never
for `failed`. So a suite with failing assertions exited **0** and CI reported
success, with the failure text sitting inside a collapsed `::group::`.

Measured on the committed 2.4.3 tree with one deliberately failing assertion
injected: `10 passed, 1 failed` → **exit 0**. The same probe on 2.4.4 →
**exit 1**.

Fixed at the source in all seven files, and the gate now carries an
**independent second mechanism**: CI also parses the `N failed` count, and
treats a missing or unparseable summary line as a failure rather than a pass.
Either alone would have caught this; a single stray `return 0;` creeping back
cannot silently disarm both.

⭐ **The exit code is collapsed to 1, not returned raw.** Returning the failure
count directly — the obvious fix, and this release's first cut — reintroduces
the same silent-green bug in a narrower window: a Linux exit code is 8 bits, so
EXACTLY 256 failures (or 512, …) exits 0. Verified directly: a program returning
256 exits 0. `test_eval` alone carries 379 assertions, so that window is
reachable by a bad enough regression. The count stays visible on the summary
line, which CI now parses anyway.

⚠ Compile errors, SIGSEGVs and timeouts *did* still gate throughout — this was
never a hole for those, only for assertion failures.

### Fixed — `0^(0-1)` returned `+0` instead of `+Inf`

`eval_pow` tested the base for zero **before** any sign test on the exponent and
returned `+0` for every `y`, so all of `0^(0-1)`, `0^(0-2)`, `0^(0-0.5)` and
both `pow(...)` spellings answered `+0` with `eval_err = NONE`. C99 F.10.4.4 and
IEEE 754-2019 §9.2 both split these rows on the **sign** of `y`, and abaco was
already internally inconsistent: an overflowing `2^10000` returns `+Inf` here.

The zero-base rows now follow the standard table in full, including the
odd-integer rows that carry a negative zero's sign — `(-0)^(0-3)` is `-Inf`,
`(-0)^3` is `-0`, while the even cases stay unsigned. `-0` is not reachable
through the tokenizer (a literal `-0` parses as `0 - 0` = `+0`), so those four
rows drive `eval_pow` directly with the bit pattern.

**Not `ABACO_ERR_DIV_ZERO`, though `1/0` does raise it.** `eval_pow` takes no
evaluator handle to set an error on, and the 2.4.3 precedent for this function
is to answer the IEEE value. The asymmetry is deliberate and is itself pinned by
an assertion.

### Fixed — an exponent at or above 2^63 answered NaN

`f64_to` saturates for `|y| >= 2^63`, so the `f64_from(f64_to(y))` round-trip
that classifies the exponent failed and these fell into the non-integer branch,
where 2.4.3's negative-base guard claimed them: `(0-2)^1e300` answered NaN where
C99 wants `+Inf`. But they are not non-integers — every f64 at or above 2^53 has
an ulp of 2 or more and is therefore an **even integer**.

They now take the same magnitude table as the `y = ±Inf` rows, which is exact
here because for `|x| != 1` the nearest f64 to `|x|^(2^63)` is already 0 or
`+Inf`; the sign is always positive, the exponent being even. `(0-1)^1e300` is
`1`. Threshold `ABACO_POW_INT_HUGE` (2^63) sits with the other numeric limits.

### Fixed — `Value_to_latex` printed the integer part of every float

Exported in `dist/abaco.cyr`, advertised as working, and with **zero tests and
zero call sites**. Through 2.4.3 the general-float path was
`fmt_int_buf(f64_to(d1))` — the integer part only:

| input | 2.4.3 | 2.4.4 |
|-------|-------|-------|
| `0.25` | `0` | `0.250000` |
| `-0.25` | `0` (sign lost too) | `-0.250000` |
| `3.75` | `3` | `3.750000` |
| `+Inf` | `-9223372036854775808` | `{\infty}` |
| `-Inf` | `-9223372036854775808` | `{-\infty}` |
| `NaN` | `-9223372036854775808` | `\mathrm{NaN}` |
| `1e300` | `-9223372036854775808` | `1.000000 \times 10^{300}` |
| `1e-7` | `0` | `1.000000 \times 10^{-7}` |
| `1.5 + 2.5i` | `1 + 2i` | `1.500000 + 2.500000i` |
| `0 - 0.25i` | `0 + 0i` (wrong sign) | `0.000000 - 0.250000i` |

Finite floats delegate to `lib/fmt.cyr`'s `fmt_float_buf`, which is sign-correct
and — since Cyrius 6.5.30 — carry-correct when the rounded fraction reaches a
full unit. Non-finite values get real LaTeX symbols. Magnitudes fixed notation
cannot show go to `m \times 10^{e}`: `fmt_float_buf` guards Inf/NaN but still
does `f64_to(f64_floor(val))` for finite input, so it saturates too once
`|x| >= 2^63`, and at the other end six decimals turn every `|x| < 1e-6` into
`0.000000`.

The COMPLEX branch carried the identical defect and is fixed with it — including
its sign test, which read a **truncated i64**, so any imaginary part in `(-1, 0)`
took the `+` arm and printed `0 + 0i`.

⛔ **This release's first cut fixed only the FLOAT branch**, so a complex part of
`1e300` still printed `i64_MIN` and one of `1e-9` still printed `0.000000` —
the very defect being closed, left in half the function. Caught in self-review
before tagging. Both branches now go through one shared renderer, and the
complex cases are pinned by their own assertions.

**The TEXT branch's `memcpy` was unbounded** — it copied a caller-controlled
string into the same 128-byte buffer with no length check, so any TEXT value
over 120 bytes ran off the allocation. It pre-dates this release; found while
rewriting the numeric branches and fixed here rather than left behind in a
function this release rewrites. It now truncates to the buffer, and the buffer
size is a named constant (`ABACO_LATEX_BUF`) carrying the worst-case arithmetic:
the widest output is COMPLEX with both parts in **scientific** notation and a
4-digit exponent, measured at 55 bytes (56 with the NUL) — the fixed-notation
pair is shorter at 51, because the 1e16 cutoff caps that path at 16 integer
digits. The write high-water is higher again, ~72 bytes, since `fmt_int_buf`
renders backward from a 23-byte scratch base; that is the figure to size
against, and it is still comfortably inside 128.

⭐ **The mantissa renormalisation is the subtle part.** `v / 10^e` comes back a
hair under 10 for `1e300` (`f64_pow(10, 299)` is inexact), which *rounds* to
`10.000000` at six decimals. The obvious `[1, 10)` fix cancels itself: dividing
gives `0.9999999999999998`, and an independent `< 1` test multiplies it straight
back, leaving `10.000000 \times 10^{299}`. Both bounds are therefore
display-aware (half an ulp of the last shown digit) and the two arms are
mutually exclusive.

### Fixed — a security comment whose mechanism does not exist

`src/ai.cyr`'s MED-4 depth guard justified itself with *"`bayan_json_parse` …
recurses once per nesting level with no depth cap"*, and called itself a
stack-exhaustion guard. It is not one, and never was: `bayan_json_parse` is a
**flat single-pass scanner** — five `while` loops, no self-call, no call into
the recursive parser — in both the 6.5.27 and 6.5.35 stdlib. The recursive JSON
parser there is `_jp_parse_value_a`, which abaco never calls and which has
carried `_JP_MAX_DEPTH = 128` since before 6.5.27.

**The guard stays; only the rationale was wrong.** What it actually buys is
real: a legitimate fiat-rate map is flat (depth 1), so a payload nested past 8
is not a rates object whatever else it is, and rejecting it up front is O(n)
input validation on the only data in this crate that arrives off the network.
The same false claim appeared at the call site and in `tests/test_ai.tcyr`; all
three are corrected, with the assertion itself unchanged.

This is the failure mode abaco's own history keeps recording — a load-bearing
comment reasoning from a premise nobody re-checked. The 2.4.1 note calls out the
same shape.

### Fixed — release-process gates that checked nothing

- **CI's format gate covered `src/*.cyr` only.** Three files sat `fmt --check`
  DIRTY across releases while the gate reported clean: `tests/test_ai.tcyr`,
  `tests/test_eval.tcyr`, `fuzz/fuzz_ai.fcyr` (6.5.x made continuation indent 2
  spaces per open paren; these used 4). The loop now covers `tests/`, `benches/`
  and `fuzz/` as well, and all three files are formatted — verified
  whitespace-only by comparing with all whitespace stripped.
- **`release.yml`'s empty-body guard could not see an unfilled stub.**
  `scripts/version-bump.sh` emits three bare `### Changed/Added/Fixed` headings,
  which are 36 non-empty bytes, so `[ -s /tmp/body.md ]` passed and a release
  could ship with empty headings as its notes. The guard now strips blank and
  heading-only lines before deciding, and **fails the release** rather than
  substituting a placeholder.
- **`scripts/version-bump.sh` warned about `SECURITY.md` only on a MAJOR bump**,
  though that table's rows are minor-granularity (`2.4.x`, `2.3.x`) — which is
  why it still read `2.3.x` four releases after 2.4.0. Now compares minors. It
  also self-healed the consumer-snippet tag in `README.md` alone, so
  `docs/guides/consuming-abaco.md` silently drifted a release behind and had to
  be fixed by hand at 2.4.3; it now heals both. Both changes verified by running
  the script end-to-end on a throwaway tree.

### Fixed — four more, found by adversarially reviewing this release

A multi-agent review of the 2.4.4 diff confirmed 16 findings. Four were real
defects and are fixed here; the rest were documentation claims, corrected above
and below.

- **`pow(±0, NaN)` returned `+0` instead of NaN.** The rewritten zero-base block
  returns before `eval_pow`'s general NaN rows, and a NaN exponent passed every
  test inside it — `f64_to` saturates so the round-trip fails and the odd-parity
  flag stays 0, and `f64_lt(NaN, 0)` is 0 because the comparison is unordered —
  landing on `return zero`. C99 exempts exactly two rows from NaN propagation
  (`pow(x, ±0)` and `pow(+1, y)`) and this is neither. Reachable from ordinary
  text: `0^(sqrt(0-1))` answered `0` with `eval_err = NONE`. Pre-dates this
  release — 2.4.3's one-line zero-base return did the same — but 2.4.4 rewrote
  that block and claims the C99 table, so it is closed here.
- **An exponent of exactly `-(2^63)` flipped the sign for every negative base.**
  `-(2^63)` is the one magnitude ≥ 2^63 that still round-trips through i64, so
  it takes the integer path rather than the new huge-exponent block — and the
  `i64_MIN` peel that avoids `(0 - i64_MIN)` overflow subtracted **one**,
  turning an even exponent odd. Square-and-multiply then carried the wrong
  parity into the sign: `(0-0.5)^(0-2^63)` answered **-Inf** where C99 and glibc
  answer `+Inf`, and `(0-2)^(0-2^63)` answered `-0` for `+0`. The peel is now
  two — still even, still negatable, and the magnitude argument that justified
  peeling one covers `base^2` exactly as it covers `base^1`. Also pre-existing;
  the comment claiming "the peeled factor cannot change the result" was true of
  the magnitude and false of the sign.
- **An infinite complex part emitted `\inftyi`, which is not valid LaTeX.** TeX
  scans a control word greedily over letters, so a bare `\infty` followed by the
  imaginary unit is one undefined macro and the document fails to typeset. Both
  infinity rows are now braced (`{\infty}`, `{-\infty}`); the `\mathrm{NaN}` row
  was already safe, its closing brace terminating the control word. Introduced
  by this release's own non-finite rendering — 2.4.3 printed a wrong number
  here, but a typesettable one.
- **A negative-zero imaginary part printed `+ -0.000000i`.** The sign test used
  `f64_lt(d2, 0)`, which is false for `-0`, so the `" + "` arm ran while the
  value kept its sign bit and `fmt_float_buf` emitted its own `-`. Now tests the
  sign bit — the same idiom the zero-base `pow` rows in `src/eval.cyr` use, and
  for the same reason.
- **The two smallest subnormals rendered as `inf \times 10^{-323}`** — a finite
  number printed as infinity, in the function this release rewrote to stop
  printing garbage for finite floats. `f64_pow(10, e)` itself underflows to `+0`
  for `e ≤ -324`, so the division gave Inf. The mantissa is now computed against
  a pre-scaled value when that happens. 2.4.3 printed `0` for these and for
  every `|x| < 1e-6`, so this shrinks the wrong-render class rather than
  creating it.
- **Three of the six CI security-scan patterns had never matched anything.**
  `syscall\(\s*59`, `syscall\(\s*57` and `\bsys_system\s*\(` were run through
  `grep` in its default BRE mode, where `\(` opens a **group** rather than
  matching a literal paren — so all three died with `Unmatched ( or \(` and
  rc=2, which `2>/dev/null` swallowed, leaving `hits` empty and the step green.
  Confirmed against GNU grep 3.12. The scan now uses `-E`, under which the same
  pattern strings work unchanged, and treats rc > 1 as a failure so a malformed
  pattern cannot go quiet again. Verified both ways: clean against the real
  `src/`, and it now catches a planted `syscall(59, 0)` / `sys_system("rm")`
  that it previously could not. Nothing was ever missed — `src/` contains only
  `sys_exit`.

### Added

- **`test_pow_zero_base`** (15 asserts) and **`test_pow_huge_integer_exponent`**
  (14) in `tests/test_eval.tcyr`. Reverting the zero-base fix alone fails
  exactly **8**; reverting the huge-exponent block alone fails exactly **5**;
  neither revert disturbs the other's assertions or the integer-path controls.
- **`test_transcendental_coverage`** (23 asserts) — the nine ganita
  transcendentals abaco exposes with no coverage at all through 2.4.3: `sinh`,
  `cosh`, `tanh`, `asinh`, `acosh`, `atanh`, `asin`, `acos`, `atan2`. Anchored
  values **and** identities, because neither alone is sufficient: a round-trip
  like `asinh(sinh(x))` still passes if `asinh` is the true inverse of a wrong
  `sinh`, and an anchor alone cannot show the functions agree with each other.
  `atan2` is checked in all four quadrants — the whole reason it exists over
  `atan(y/x)`. Tolerance is 1e-9, not `near_f`'s thousandths, so a stdlib fold
  that moves these cannot sleep through the gate.
- **`test_value_to_latex`** (19 asserts) in `tests/test_integration.tcyr`, for a
  function that had none — including the large/tiny/non-finite complex parts and
  a 400-byte TEXT value against the buffer bound. Reverting `src/core.cyr` fails exactly **16** — the 3
  that stay green are the unchanged controls (`3.0`, `-3.0`, `42`).
- **`SECURITY.md`** gains a note that 2.4.3's `mod_pow` SIGFPE fix arrives
  through the **stdlib**, so pinning abaco 2.4.x does not by itself close it —
  the consumer's own `cyrius.cyml` must pin ≥ 6.5.35.

### Changed

- `docs/sources.md`'s modular-arithmetic entry named the pre-6.2.x
  `u64_powmod` / `u64_mulmod`; the canonical symbols are `bayan_`-prefixed and
  abaco has called them directly since 2.3.0. The old spellings survive only as
  back-compat aliases.
- `dist/abaco.cyr` 141,990 → 156,430 B / 3,759 → 4,027 lines. DCE smoke binary
  619,480 → 619,576 B. `pow` benchmark 2.07 us, flat — every new guard sits on a
  branch the benchmark's `pow(2, 10)` returns before reaching.

- **13 further asserts** pin the six fixes above (suite 800 → 813). Each was
  reverted alone to prove it discriminates: removing the NaN row fails 3,
  putting the `i64_MIN` peel back to `+1` fails 2, unbracing the infinity rows
  fails 5, reverting the sign-bit test fails 1, and dropping the subnormal guard
  fails 2 — with no cross-contamination and every control assert staying green.

### Corrections to earlier entries

- ⚠ **2.4.3 said consumers must pin ≥ 6.5.35 to get the `mod_pow` SIGFPE fix.
  The true floor is 6.5.34.** `lib/bayan.cyr` is byte-identical between 6.5.34
  and 6.5.35 (`md5` `17bb46bf…` for both, versus `619d0833…` at 6.5.32/6.5.33),
  and the `wide` guards that constitute the fix appear at 6.5.34. abaco itself
  pins 6.5.35, but requiring it of consumers was one release too strict.
  `SECURITY.md` carries the corrected floor; 2.4.3's entry is left as written,
  as history.
- ⚠ **2.4.3's `Value_to_latex` did not render `1e300` as
  `-9223372036854775808.-9223372036854775808`.** Its general-float path was a
  bare `fmt_int_buf`, so the output was the single token
  `-9223372036854775808` — the same string it gave for ±Inf and NaN. The
  doubled form is what `fmt_float_buf` produces, i.e. what delegating to it
  *unguarded* would have produced. The before/after table above is corrected;
  the fix and its value are unaffected.

### Still open

- **`bayan_u64_mulmod_reduced` has not been filed upstream.** It is the one
  2.4.3 follow-up not closed here: a fast path for callers that can guarantee
  reduced operands, which would recover the 1.53× Miller-Rabin regression 2.4.3
  documented. Filing it is an outward-facing action and is left to the
  maintainer.

## [2.4.3] — 2026-08-22

**Cyrius 6.5.35 — and two silent wrong answers the bump surfaced.** The pin half
is maintenance: the typed-pointer warnings abaco filed at 2.4.2 are gone, and a
SIGFPE leaves `mod_pow`'s public surface. What is not maintenance is `eval_pow`,
which had been answering `(-2)^0.5` with `+√2` since 2.2.x and every non-finite
`pow` row with NaN, all with `eval_err = NONE`. Both are fixed, cited and
pinned. The bump also costs real performance on the primality path, measured
below and accepted.

Suite **729 asserts** (was 657); fuzz 4/4 at 20,000 iterations; fmt/lint/vet
clean; **zero warnings** across all 15 build targets. `dist/abaco.cyr` is **not**
byte-identical to 2.4.2 — consumers must re-vendor.

### Fixed — `(-2)^0.5` returned `+√2`, not NaN

`eval_pow`'s non-integer branch computes `exp2(exp · log2(|base|))`. `log2`
requires a positive argument, so the magnitude is taken — and the sign was never
restored. Through 2.4.2, `(-2)^0.5` came back as `+1.4142135623730951` and
`(-8)^(1/3)` as `+2`, both with `eval_err = NONE`. The comment sitting on that
very line had named the problem since 2.2.x — *"a negative base with a fractional
exponent has no real result"* — and pointed at a "sign correction below" that was
never written; `fn parse_power` starts on the next line.

Real `x < 0` with non-integer `y` has no real value at all: the principal complex
root `|x|^y · e^(iπy)` is off the real line for every non-integer `y`, so the
magnitude's root is a *wrong* answer, not an approximate one. The branch now
returns a quiet NaN, per IEEE 754-2019 §9.2 and C99 F.10.4.4.

**NaN and not `ABACO_ERR_MATH`:** `sqrt(-1)` already returns NaN here and
`pow(x, 0.5)` is the same operation — the evaluator must not contradict itself
within one session. `ABACO_ERR_MATH` in this file guards *integer* domains
(`factorial` n<0, the totient cap, `fib` > 92), checks on `f64_to()` values and
never an f64 domain, and `eval_pow` takes no evaluator handle to set an error on.
The integer path returns above the guard with its sign parity intact: `(0-2)^2`
is still `4`, `(0-2)^3` still `-8`, `(0-2)^-2` still `0.25`.

### Fixed — every non-finite `pow` row returned NaN

The same branch also swallowed the whole C99 special-value table. `f64_to`
saturates to `i64_MIN` for `+∞`, `-∞` and NaN alike, so the
`f64_from(f64_to(y))` round-trip that classifies the exponent never succeeds for
a non-finite operand — every one of them fell through to the `exp2`/`log2` line,
which answers NaN for all of them (`f64_exp2` is NaN for every non-finite
argument in this toolchain, and `log2(+∞) = +∞` hands it one). That is the same
fact behind the 2.3.4 `(±Inf)^n` regression, which binary exponentiation closed
for *integer* exponents only.

Through 2.4.2, all of `(-∞)^±2.5`, `(±∞)^±2.5`, `(-2)^±∞`, `(-0.5)^±∞`,
`2^±∞`, `0.5^±∞`, `(-1)^±∞`, `1^±∞` and `1^NaN` returned NaN with
`eval_err = NONE`. The table is now answered explicitly ahead of the `exp2`
line, in C99's own row order — `pow(+1, y) = 1` for every `y` including NaN,
then NaN propagation, then the `y = ±∞` rows splitting on `|x|` against 1, then
the `x = ±∞` rows splitting on the sign of `y`.

The `pow(-∞, y)` odd-integer rows (`-∞` for odd `y > 0`, `-0` for odd `y < 0`)
need no code here: an odd integer has magnitude below 2⁵³, because every f64 at
or above 2⁵³ has an ulp of 2 or more and is therefore even, and 2⁵³ is far
inside i64 — so an odd-integer exponent always survives the round-trip and takes
the integer path, where the sign follows from the multiplication chain.

⚠ **Known gap, deliberately out of scope:** an exponent at or above 2⁶³ misses
the `is_int` round-trip even though every such f64 is an even integer, so
`(-2)^1e300` answers NaN where C99 wants `+∞`. Only the `±∞` *base* is corrected
for it. Closing it means widening the round-trip itself, which is the integer
path's business and a separate change.

### Fixed — inherited: `mod_pow` no longer traps

`src/ntheory.cyr` exposes `mod_pow` as a bare passthrough to
`bayan_u64_powmod`, and ships it at `dist/abaco.cyr`. bayan 1.5.2 fixes
`bayan_u64_mulmod` taking **SIGFPE on ordinary inputs** — x86 `DIV` raises `#DE`
when the *quotient* overflows 64 bits, not only on a zero divisor, and the
aarch64 path disagreed. The new body guards `m == 0`, routes wide operands to
`_u64_mulmod_wide`, and reduces `a` and `b` before the divide; the 6.5.27 body
went straight to `mul`/`div` with neither guard nor reduction.

Measured with the compiler held fixed and only the vendored stdlib swapped:
`mod_pow(5, 3, 0)` and `mod_pow(0-1, 3, 5)` both exit **136 (SIGFPE)** against
the 6.5.27 stdlib and return `0` against 6.5.35. `mod_pow(0-7, 5, 1000003)`
returns `791664`, exact against `pow(2**64-7, 5, 1000003)`. The new
`test_mod_pow_boundaries` is a discriminating witness in the strongest sense:
the identical test file **dies with SIGFPE before printing a single assertion**
against the old stdlib, and passes 112/112 against the new one.

⚠ **This fix does not travel with abaco's tag.** `dist/abaco.cyr` bundles no
bayan — consumers supply it from their own `[deps].stdlib` — so exposure is a
function of the *consumer's* pin, not abaco's version. A consumer on 6.5.27 is
still exposed even against the 2.4.3 bundle; one already on 6.5.35 was never
exposed at 2.4.2. **Consumers must pin ≥ 6.5.34**, where bayan 1.5.2 lands (abaco pins 6.5.35; the module is byte-identical between the two). `is_prime` itself was never
at risk: it passes small witnesses and a positive, pre-reduced `n`, which is why
107 ntheory asserts and 20,000 fuzz iterations stayed green over a primitive
that could trap.

### Changed

- **Toolchain pin 6.5.27 → 6.5.35.** Stdlib re-vendored with
  `rm -rf lib && cyrius deps`: `bayan` **+10,046 lines** (1.4.1 → 1.5.2 — 1.5.0's
  PDF writer/reader is most of it), `ganita` +56 (1.1.0 → 1.1.4), `fmt` +24 (the
  6.5.30 `fmt_float_buf` carry fix), `syscalls_windows` +34 (a Windows-only
  `enum Stat`). The other **28 of 32** vendored modules are byte-identical. No
  re-batch, no symbol moves, **zero removals** — the `[deps].stdlib` list is
  unchanged and every back-compat alias survives.
- **DCE smoke binary 403,968 → 619,480 B (+211 KB).** Almost all of it is dead
  weight the linker NOPs out: unreachable fns 1,239 → 1,609, NOPed 323,339 →
  475,575 B, and all 367 functions bayan gained land in the dead list. Isolated
  with a 2×2 of compiler × stdlib on one box: the **stdlib** contributes
  +219,608 B and the 6.5.35 **compiler −8,192 B**, so the codegen is a net size
  win; the `eval_pow` fix accounts for the remaining 4,096 B. `dist/abaco.cyr`
  is unaffected by any of it — the bundle is source, and the binary is the smoke
  entry only.
- **`dist/abaco.cyr` 137,343 → 141,990 B / 3,674 → 3,759 lines.** Carries the
  `eval_pow` domain and non-finite fixes, so consumers must re-vendor for
  *behaviour*, not just for a version header.
- **`dist/*.deps` is now gitignored.** 6.5.30 fixed `cyrius distlib` writing no
  sidecar when a manifest mentions "stdlib" in prose — abaco's `cyrius.cyml`
  does, so the sidecar started appearing at this pin. It is not committed under
  either name: `cyrius deps` derives the sidecar path from the declared module
  path, so a consumer using the documented `modules = ["dist/abaco.cyr"]` looks
  for `dist/abaco.deps` while distlib emits `dist/abaco-abaco.deps` — the names
  can never match, and the miss is silent. Renaming it would be worse: its
  12-leaf list prunes `net`, which `lib/http.cyr` needs for `tcp_socket`, so a
  consumer trusting it and calling `CurrencyCache_fetch` fails to link.
  README.md's hand-written 15-leaf list remains the contract.

### Fixed upstream — abaco's 2.4.2 typed-pointer filing is closed

`assigning non-pointer to typed pointer` fired inside vendored `lib/bayan.cyr`,
where assignment did not consult the callee's declared return type. abaco could
not fix it — vendored stdlib — and filed it with a repro. The 6.5.35 build emits
**zero** warnings across all 15 build targets.

⚠ **2.4.2's recorded count was wrong.** state.md said 7; a controlled rebuild
against the 6.5.27 compiler *and* 6.5.27 stdlib produces exactly **3**, at
`lib/bayan.cyr:1447:77`, `:1451:77` and `:1456:65` — the `value = _toml_parse_*`
assignments. (Earlier counts of "55" here were the same 3 sites re-emitted once
per build target, plus a pin-drift warning from the measurement rig.)

⚠ **And the compiler fix is not what closed them.** 6.5.28 fixed the case where
the callee's *declared* return type is a pointer; abaco's three callees were
declared `: i64`. What closed them is the **stdlib**: bayan 1.5.x re-declared
`_toml_parse_str` and `_toml_parse_multiline_q` as `: Str` while keeping the same
three assignment sites.

### Benchmarks — ⛔ a real regression on the primality path

| measurement | 6.5.27 | 6.5.35 | ratio |
|-------------|--------|--------|-------|
| 100,000 `is_prime` calls, wall clock, 5 interleaved rounds | 264.6 ms | 405.8 ms | **1.53×** |
| `is_prime_small` (harness, median of 5) | 1.600 us | 2.454 us | 1.53× |
| `is_prime_large` | 4.089 us | 5.967 us | 1.46× |
| `next_prime` | 1.947 us | 2.911 us | 1.49× |
| the other 74 benchmarks | — | — | flat within noise |

**This is the price of the SIGFPE fix above.** `bayan_u64_mulmod` gained an
`m == 0` test, a wide-operand test and two `%` reductions — two extra hardware
`div`s — on every call, and `bayan_u64_powmod` drives it roughly twice per
exponent bit.

This is the **opposite signature** from 2.4.2's machine-state swing, which moved
everything uniformly including `registry_creation`. Here it is exactly and only
the three benchmarks that reach `bayan_u64_powmod`; `factor_*` is untouched
because `factor` is plain trial division and never calls `mod_pow`.

⚠ **The wall-clock row is the one to trust.** `benches/bench.bcyr` measures a
per-run timer floor (~1.35 us per clock read) and subtracts it from every
sample, which on benchmarks this short is a large fraction of the reading — a
first interleaved A/B, taken against a loaded box, produced swings of the same
size as the effect in both directions and had to be discarded. The wall-clock
figure times 100,000 calls in one process with no per-sample instrumentation at
all, and its two arms do not overlap across five interleaved rounds.

**No action taken.** Hand-rolling a reduced-operand `mulmod` in `ntheory` would
re-introduce, in abaco, exactly the hazard upstream just removed, and CLAUDE.md's
"own the stack" rule says lean on `bayan` for wide-integer modular arithmetic
rather than hand-rolling it. If it ever needs recovering, the *reduction* — not
the guards — is the part to look at: `bayan_u64_powmod` already reduces its
operands before calling `mulmod`, so `a % m; b % m` is redundant work on this
call path specifically. A `bayan_u64_mulmod_reduced` fast path belongs upstream.

### Added

- **`test_pow_negative_base_fractional_exponent`** and
  **`test_pow_c99_nonfinite_table`** in `tests/test_eval.tcyr` — 67 asserts
  between them (`test_eval` 252 → 319) covering both spellings (`^` and
  `pow(...)`), the finite negative base, agreement with `sqrt(-1)`, the full C99
  non-finite table, and the untouched integer path.

  Discrimination proven the way the 2.3.5 fix-audit demands — that pass found six
  decorative assertions that stayed green with the code they guarded deleted.
  Reverting the negative-base guard alone fails **exactly 9** assertions;
  neutralising the non-finite table alone fails **exactly 17**, each with a
  concrete got/expected pair. The NaN checks additionally bit-compare against the
  same power of the *positive* base — precisely the wrong answer the old code
  produced — so nothing is hardcoded, and the integer-path and positive-base
  asserts correctly stay green on either revert.
- **`test_mod_pow_boundaries`** in `tests/test_ntheory.tcyr` — 5 asserts pinning
  `mod_pow(x, y, 0)` and a base ≥ 2⁶³ (read as a negative i64), which trapped at
  2.4.2. `mod_pow` had **no coverage at all** before this: it appeared in no
  test, fuzz harness or benchmark.

### Verified unchanged

- **74 evaluator results, bit-for-bit identical across pin 6.5.27 and 6.5.35**,
  measured before either `pow` fix was applied: `pow`/`^` across zero, negative,
  fractional and huge exponents; every transcendental abaco exposes; literal
  parsing including `DBL_MAX`, `1e22`/`1e23` and 18-digit mantissas; rounding;
  `gcd`, `lcm`, `fact`; `is_prime`, `next_prime`, `totient`, `fibonacci`,
  `binomial`, `mod_pow`; and the dB / MIDI conversions. The stdlib fold moves no
  value abaco computes — which is what makes the two `pow` fixes above
  attributable to abaco's own logic rather than to the toolchain.
- **bayan's +10,046 lines break nothing.** All four symbols abaco calls —
  `bayan_json_parse` / `_key` / `_value` and `bayan_u64_powmod` — keep identical
  signatures. Zero functions, vars, enums or constants present at 6.5.27 are
  absent at 6.5.35. Zero name collisions against abaco's 207 top-level fns, 44
  globals and 55 enum members, validated with a positive control that *does*
  produce `warning: duplicate fn`.
- **No reserved-name collision this window** — no repeat of the `f64_round` or
  call-arity class that broke 2.3.4 twice.
- **6.5.28's decimal-literal corruption cannot reach abaco.** Its executable code
  contains **zero** bare decimal float literals: every f64 constant is a hex bit
  pattern with the decimal in a trailing comment (`DB_SCALE`, `DB_EXP`,
  `DB_GAIN_EXP`, `DSP_A4_FREQ`, `DSP_C0_FREQ`, …), a habit the 2.3.2 dB-constant
  fix established. Checked by stripping comments from all seven `src/*.cyr`: one
  hit, inside the string `"http://127.0.0.1"`.
- **`ganita` 1.1.4 and `fmt`'s carry fix are off abaco's call graph.**
  `ganita_f64_pow` gained a C-pow domain block, but `eval_pow` is deliberately
  not `f64_pow`; the eleven ganita symbols abaco does route to user-facing names
  are byte-identical. abaco calls `fmt_int_buf` only.

## [2.4.2] — 2026-08-14

**Cyrius 6.5.27 — both issues abaco filed at 2.4.1 are fixed, and the workaround
one of them forced is reverted.** A maintenance patch: no abaco behaviour
changes, no API changes, parse accuracy byte-identical.

Suite **657 asserts**; fuzz 4/4 at 20,000 iterations; fmt/lint/vet clean;
abaco's own sources now build with **zero warnings**.

### Changed

- **Toolchain pin 6.5.21 → 6.5.27.** Stdlib re-vendored: `ganita` +146 lines,
  `syscalls_windows` +58, `syscalls_macos` +25, `syscalls_aarch64_linux` +19,
  `net` +8; every other declared module byte-identical. No re-batch, no symbol
  moves — the `[deps].stdlib` list is unchanged.
- **Reverted the fresh-local workaround in `src/eval.cyr`.** 2.4.1 wrote
  `var p, e0 = _two_product(…); var e = f64_add(e0, …);` to dodge a spurious
  `assigning non-pointer to typed pointer` warning on the destructured binding.
  6.5.27 fixed that warning, so the natural form is back:

  ```cyr
  var p, e = _two_product(hi, d);
  e = f64_add(e, f64_mul(lo, d));
  ```

  Three sites in `_dd_mul_d`, `_mul_pow10` and `_div_pow10`. Behaviour-neutral —
  the corpus below is the check, not the assumption.

### Fixed upstream (both abaco filings, both resolved at 6.5.27)

- **`assigning non-pointer to typed pointer` fired on every float-annotated
  local.** The check gated on `lt > 0`, but a positive local type is a *width*
  or a *float tag*; the pointer-like case is stored **negative**. It was
  inverted in both directions at once — firing where it should not and never
  firing where it should — while the global arm of the same warning had always
  used the correct sign. abaco saw 5 of these; it now sees 0.
  ⭐ Upstream notes the float half "gated a consumer feature": the same warning
  would have fired in every f32 loop of the incoming math tier.
- **`<source>` diagnostic lines shifted by one per prepended line.** Fixed with
  a `#@srcline` marker that carries no count (cycc derives the bias from the
  marker's own position). Confirmed here: a warning on line 11 of a test file now
  reports `:11`, where at 6.5.21 abaco's 18-module `[deps].stdlib` shifted it by
  **+17**, past EOF on short files.
  ⚠ Not the remedy abaco proposed — re-emitting `#@file` was foreclosed by the
  6.5.21 hardening against forged `#@file` markers bypassing `private`.

### Known — 7 stdlib warnings, not abaco's

With the sign corrected, the warning now reaches real typed-pointer locals and
fires **7 times inside `lib/bayan.cyr`** (`bayan_toml_parse`), on lines like
`cur_name = str_new(…)` where `str_new` is declared `: Str`. Assignment does not
consult the callee's declared return type; declaration does, which is why
`var t = str_new(…)` is clean and `t = str_new(…)` is not.

These are in vendored stdlib source, so abaco cannot fix them and they will
appear on any consumer build touching `bayan`. Filed as
`cyrius/docs/development/issues/2026-08-14-typed-ptr-warn-ignores-declared-return-type.md`
with a minimal repro. **Diagnostic only — values verified correct.**

### Benchmarks — and a correction to 2.4.1's

The 2.4.2 run came out ~30% faster than 2.4.1's across **every** benchmark,
including `registry_creation`, which touches no code this release changed. A
uniform delta across unrelated benchmarks is a machine-state signature, not a
speedup, so it was isolated with a three-way A/B — all three built and measured
back-to-back on the same idle box:

| benchmark | 2.4.1 src + 6.5.21 | 2.4.1 src + 6.5.27 | 2.4.2 + 6.5.27 | 2.4.1 *as recorded* |
|---|---|---|---|---|
| `addition` | 1.412 µs | 1.422 | 1.44 | 2.16 |
| `sci_add` | 1.500 | 1.559 | 1.52 | 2.21 |
| `tok_simple` | 1.285 | 1.297 | 1.30 | 1.89 |
| `tok_complex` | 2.104 | 2.109 | 2.11 | 2.96 |
| `long_addition` | 2.874 | 2.878 | 2.89 | 3.71 |

All three configurations are identical within noise. **The toolchain contributes
nothing and this release's code contributes nothing** — the entire ~30% is the
machine, which had sat at load 3–4.5 for an extended stretch before the earlier
runs and was cool for this one. Nominal load was already < 1.2 when the 2.4.1
numbers were taken, so load alone was not a sufficient guard.

⛔ **This retroactively corrects 2.4.1's benchmark note**, which reported
`tok_simple` 1.96 → 1.89 µs and `tok_complex` 3.06 → 2.96 µs as "the direction
the removed per-literal `alloc(8)` predicts". Those deltas were ~70–100 ns,
right at the noise floor that entry itself flagged, and the A/B above shows the
allocation removal is not measurable at this granularity. The change is still
correct and still removes the allocation; the *performance claim* was reading
noise as signal and should not have been made.

**Consequence for the CSV:** `bench-history.csv` rows for 2.4.0 / 2.4.1 and for
2.4.2 were taken in different machine states, so the 3-point trend spans that
boundary and cross-version deltas there are not meaningful. Same caveat class as
the 6.5.19 timer-floor note.

### Verified unchanged

- Parse accuracy over the same 5000-literal corpus, same seed: **13 not
  bit-exact (0.260%), worst 1 ulp** — identical to 2.4.1, so `ganita`'s +146
  lines did not move any f64 result abaco depends on.
- Suite 657 asserts, fuzz 4/4 at 20,000 iters, dist freshness byte-identical.
- Binary 403,968 B (was 399,872 — the growth is the re-vendored stdlib);
  `dist/abaco.cyr` 137,343 B / 3,674 lines, **not** byte-identical to 2.4.1
  (the reverted workaround), so consumers must re-vendor.

## [2.4.1] — 2026-08-13

**Cyrius 6.5.21 — and abaco adopts the tuples it asked for.** The proposal abaco
filed at 2.4.0 (`2026-08-13-tuple-multi-value-returns`) shipped in 6.5.21 as
declared multi-value returns with arity 2 and 3, typed element signatures, and a
destructure contract. Every error-compensated primitive here is now written as
the two- or three-valued function it actually is, rather than an out-parameter.

⛔ **Correction: that proposal's premise was partly FALSE, and the error was
abaco's.** Two-value multi-value return with destructuring had shipped at
Cyrius **v3.7.2** — four majors before the filing. The proposal's capability
table tested `return a, b;` and `var (x, y) = f();` and recorded both as parse
errors; the working forms are `return (a, b);` and `var q, r = f();`, differing
only in where the parens go. So the 2.4.0 out-parameter workarounds in this
crate were never necessary — `_two_product` could have been a real two-valued
function all along. (Upstream notes their own vidya entry documented the
paren-less form under a heading reading "NATIVE MULTI-RETURN", so the
authoritative source pointed the wrong way; that mitigates the miss but does not
undo it.) What was genuinely missing and did ship at 6.5.21: **arity 3** — the
one real capability gap, and `_dd_pow10` is the motivating case — a declared
return type making arity checkable at a forward call, and a destructure contract
(there was none: `var q, r = 42;` compiled).

⭐ **Implementing it surfaced three silent miscompiles in Cyrius's own
multi-value return** — shipped since v3.7.2 with three lines of integer-only
coverage and nothing cross-platform. One of them corrupted **precisely this
crate's shape**: a `: f64` fn returning a tuple lost its FIRST value on x86/PE,
so `two_product(3.0, 4.0)` returned 7 for both slots instead of 12 and 7. Their
`crossos/multi_return.tcyr` now covers it and names `_dd_pow10` as the
motivating arity-3 primitive.

Suite **657 asserts** (was 643); fuzz 4/4 at 20,000 iterations; fmt/lint/vet
clean; parse accuracy **unchanged** (13/5000 corpus literals at 1 ulp, identical
before and after the refactor).

Benchmarks, measured on a quiet box (load 0.87, no competing compiles — a first
reading at load 3.4 was discarded rather than recorded): nothing regressed.

⛔ **Corrected at 2.4.2.** This entry originally read `tok_simple` 1.96 → 1.89 µs
and `tok_complex` 3.06 → 2.96 µs as "the direction the removed per-literal
`alloc(8)` predicts". A controlled A/B at 2.4.2 — 2.4.1 source on both 6.5.21 and
6.5.27, against 2.4.2, all measured back-to-back on one idle box — showed those
deltas were **machine state**, not the change. The allocation removal is real and
still worth having; it is simply not measurable at this granularity. See the
2.4.2 benchmark section.

### Changed

- **Toolchain pin 6.5.20 → 6.5.21.** Stdlib re-vendored; only `sandhi` changed
  upstream and abaco does not declare it, so no source impact.
- **`_two_product(a, b): (f64, f64)`** replaces `_dd_prod_err(a, b, p)` — Dekker's
  error-compensated product returns the product *and* the exact residual, which
  is what it always was.
- **`_dd_pow10(k): (f64, f64, i64)`** replaces the 3-word out-buffer. Mixed
  element types, arity 3 — the case 6.5.21 added.
- **`_dd_mul_d`, `_dd_renorm`, `_dd_split_mant`** likewise return their pairs
  directly; `_dd_renorm` in particular is now a pure function instead of a
  buffer mutator.
- **`parse_number(input, start, len): (f64, i64)`** returns the value and the
  index after it. This **removes an `alloc(8)` per numeric literal** — the
  tokenizer was allocating a scratch cell for every number, from a bump
  allocator with no free, so a 500-literal expression leaked a few hundred bytes
  of scratch per parse.
- **`tokenize` / `implicit_mul` return `(count, ok)`** instead of smuggling
  overflow back as a **negative count**. `ABACO_TOK_OVERFLOW = -1` is deleted.
  That sentinel existed only because there was no way to return "count **and**
  did-it-overflow", and a caller that skipped the check would have used −1 as a
  length — the specific hazard the proposal cited.

### Added

- **`test_two_product_exact`** — covers the shape 6.5.21 fixed, deliberately
  order-sensitive: the two slots must be distinguishable or first-value-twice
  passes unnoticed. Asserts the exact product/residual pair, a genuinely inexact
  product whose residual is sub-ulp, the arity-3 `_dd_pow10` including a case
  where the binary-exponent slot is nonzero (the slot an arity-2 return could
  not have carried), and the mantissa split past 2⁵³.

### Notes

- **Ergonomic wrinkle worth recording:** a destructured binding carries its
  declared element type, and re-assigning it from an untyped expression warns
  (`assigning non-pointer to typed pointer`). Accumulating into a fresh local
  is the workaround used throughout. Destructuring also cannot re-bind — only
  `var a, b = f();` is accepted, not `a, b = f();` — so loops that carry a pair
  across iterations destructure into fresh names and assign across.
- Parse accuracy is byte-identical to 2.4.0: the same 13 of 5000 corpus literals
  land 1 ulp low. The refactor is a shape change, not a numeric one, and was
  verified as such rather than assumed.

## [2.4.0] — 2026-08-13

**Closes both residuals the 2.3.5 fix audit left open.** Minor rather than patch
because one of them is closed by raising the expression token cap, which is
user-visible: expressions up to **1024 tokens** now parse where the limit was 512.

Suite **643 asserts** (was 631); fuzz 4/4 at 20,000 iterations; fmt/lint/vet
clean; DCE build passes; parsing benchmarks **faster** than 2.3.5 despite the
added precision.

### Changed

- **Decimal literals are now correctly rounded.** `parse_number` scales through
  an **error-compensated (double-double) factor** — Dekker's two-product carries
  the ~53 bits a single f64 drops, so the final rounding sees them. The mantissa
  is split the same way: it holds up to 18 digits, past f64's exact-integer
  limit of 2⁵³, so `f64_from(mant)` alone was already spending the last ulp.

  Measured over a 5000-literal random corpus spanning the whole exponent range:

  | | mean abs. error | top of range |
  |---|---|---|
  | 2.3.3 | ~72932 ulp | finite, 287 ulp low |
  | 2.3.5 | 1–3 ulp | **+Inf** (saturated) |
  | 2.4.0 | **99.74% bit-exact, worst 1 ulp** | bit-exact |

  `1.7976931348623157e308` — the canonical shortest round-trip decimal for
  DBL_MAX — now parses to DBL_MAX exactly. Subnormals (`1e-320`, `1e-323`,
  `5e-324`) and the exact-power boundary (`1e22`/`1e23`) are bit-exact too.

  A **Clinger fast path** keeps this free: when the mantissa is below 2⁵³ and
  |exponent| ≤ 22 both operands are exact, so one multiplication is provably
  correctly rounded and the compensated path is skipped entirely. That covers
  essentially every literal a human writes, and because the exact powers of ten
  are now built **once** into a table rather than rebuilt per literal, parsing is
  faster than 2.3.5: `sci_add` 2.31 → 2.20 µs, `sci_mul` 2.21 → 2.11 µs.

- **`ABACO_MAX_TOKENS` 512 → 1024.** Expressions up to 1024 tokens now parse.
  This also closes the second residual: at 512, reaching `ABACO_MAX_DEPTH`
  through a right-associative `^` chain needed ≥256 operators at 2 tokens each =
  ≥513 tokens, so the token cap always fired first and **`parse_power`'s depth
  guard was structurally unreachable** — retained but untestable. At 1024 the
  window exists (257 operators = 515 tokens), and
  `test_unary_and_power_depth` now pins it: 256 operators evaluate, 257 are
  rejected on depth with `eval_ntoks != 0` asserted so a token-cap rejection
  cannot masquerade as a depth one. **Verified discriminating** — reverting the
  `parse_power` guard fails 2 assertions where before it failed none.

  Costs 16 KB per `tok_alloc` (was 8 KB). Test boundaries move with it:
  512-term sums accept / 513 reject, 256 `2pi` terms accept / 257 reject.

### Fixed

- The `_pow10` accuracy residual (fix-audit P-4) — see above.
- `parse_power`'s unreachable depth guard (fix-audit T-1 structural note) — see
  above.

### Notes

- The double-double pair travels in a 3-word buffer and every error-compensated
  primitive returns through an out-parameter, because this crate believed Cyrius
  had no multi-value return. **That was wrong** — see the 2.4.1 correction: the
  2-value form had shipped at v3.7.2 and abaco tested the wrong syntax. Filed
  upstream as
  `cyrius/docs/development/proposals/2026-08-13-tuple-multi-value-returns.md`;
  arity 3 (which `_dd_pow10` needs) was the one genuine gap.
- 13 of 5000 corpus literals remain 1 ulp low. Reaching 100% correctly-rounded
  needs a bignum fallback (Clinger/Eisel-Lemire); not pursued — the remaining
  error is at the rounding boundary and bounded at 1 ulp.

## [2.3.5] — 2026-08-13

**A second audit, run against 2.3.4's fixes rather than the bugs they replaced.**
It found that two of those fixes introduced **new silent wrong answers**, that
the H-4 JSON fix was incomplete, and — the part worth dwelling on — that six of
2.3.4's regression assertions were **decorative**: green whether or not the code
they guarded was present. Full report:
[`docs/audit/2026-08-13-fix-audit.md`](docs/audit/2026-08-13-fix-audit.md)
(74 findings raised, 39 confirmed).

Suite **631 asserts** (was 547); fuzz 4/4 at 20,000 iterations; fmt/lint/vet
clean; DCE build passes; benchmarks flat.

### Fixed — regressions introduced by 2.3.4

- **`(±Inf)^n` returned NaN for integer n > 1024.** The `ABACO_POW_EXACT_MAX`
  cap sent every exponent above it to `exp2(exp · log2|base|)`, and
  `exp2(+Inf)` is NaN. 2.3.3 returned ±Inf, the IEEE-754 answer. The boundary
  sat exactly at the cap; `eval_err` stayed `ABACO_ERR_NONE`, so it was silent.
  `test_pow_exponent_cap` used only finite bases, which is why it passed.
- **`0e400` parsed as NaN.** An all-zero significand made the scale multiply
  `0.0 * +Inf`. Affected `0e309`..`0e400`, `0.0e400`, `.e400`,
  `0e9999999999`; a differential fuzz found 70 NaNs under 2.3.4 and none under
  2.3.3. `parse_number` now short-circuits a zero mantissa.

- **`eval_pow` rewritten to binary exponentiation**, replacing the cap
  entirely. Square-and-multiply is O(log|exp|) — at most 63 multiplications for
  any i64 exponent — so it removes the DoS *without* a cap, propagates Inf and 0
  as IEEE requires, and keeps the exact path across the whole range. The cap's
  "behaviour-preserving" claim was measurably false: `0.5^1024` is 2⁻¹⁰²⁴ (a
  normal value, zero only at 1075), the band `0.5004 < |base| < 1.998` is still
  changing past 1024, and handing that tail to exp2/log2 cost up to ~493 ulps in
  a function whose stated purpose is exactness.

### Fixed — parse_number

- **The two exponents were still clamped separately.** The 2.3.4 comment
  promised "combine, THEN clamp", but the written exponent was saturated at 400
  per digit *before* the combination, so the cancellation bug it described
  survived verbatim. Per-digit saturation is now `ABACO_DEC_EXP_MAX` (10⁹), far
  above the f64 range, leaving `total = dec_exp + sci` as the only clamp.
- **The lower clamp broke genuine subnormals.** `ABACO_POW10_MAX = 340` was
  justified as "nothing representable survives past this" — true only for
  `mant == 1`. With a mantissa up to ~10¹⁸ the product lands near 10⁻³²², inside
  the subnormal range; 296 of 710 probed literals were wrong, 293 of them
  returning nonzero where the answer is exactly 0.0. The bound now carries
  `ABACO_MANT_DIGITS` of headroom.
- **`_pow10` accuracy** — the scale factor is now built through the exact 10²²
  block, cutting roundings from k to ceil(k/22) and holding the parse to 1–3 ulp
  across the range. **Known residual:** literals within ~2 ulp of DBL_MAX still
  saturate to +Inf, because 1 ulp of upward error at the top of the range *is*
  +Inf. Closing it needs a double-double scale; pinned by
  `test_top_of_range_literals` and tracked in the roadmap. For proportion: mean
  absolute error over a 1510-literal corpus is 1.6 ulp here versus 72932 at 2.3.3.

### Fixed — src/ai.cyr (the H-4 fix was incomplete)

- **`_jf_get_object` was never made string-aware.** The 2.3.4 fix rewrote the
  other scans and its comment claimed "every structural scan in this module goes
  through this" — but this one still counted raw braces. A `}` inside a rates
  **key** truncated the object, and since `_ccy_load_body`'s only completeness
  check is `kept == 0`, a truncated object that still yielded one valid pair was
  reported as **success** with a silently incomplete rate table.
- **`_ccy_json_depth_ok` could FALSE ACCEPT.** It counted braces and brackets
  with no floor, so unbalanced closers drove the counter negative and masked
  genuine nesting: N `]` bytes bought N free levels. That is the one direction a
  DoS guard must never fail in, and it contradicted the function's own "only
  ever rejects more aggressively" comment. Fixed with a clamp at zero.
- **1-byte out-of-bounds write in `CalcHistory_load_from_file`.** It allocated
  65536, read up to 65536, then wrote the NUL at `buf + n` — one past the end for
  any file at or above the cap, landing exactly where the header-less bump
  allocator would hand out next, and on unmapped memory when the block ended on a
  chunk boundary. Now allocates `cap + 1` and rejects an over-cap file rather
  than silently truncating it.

### Fixed — tests and fuzz harnesses that did not test

- **`test_unary_and_power_depth` was decorative.** Its inputs (5000 minuses,
  a 300-operator `^` chain) both exceed `ABACO_MAX_TOKENS`, so the tokenizer
  rejected them before the parser ran — the assertions passed on H-1's token cap,
  not H-3's depth accounting, and stayed green with the depth fix reverted.
  Rewritten to sit inside the token budget (256 accepted, 257 and 300 rejected),
  with `eval_ntoks != 0` asserted on every rejection so a token-cap rejection
  cannot masquerade as a depth-cap one. Also records that `parse_power`'s guard
  is **unreachable** through `^` chains at the current cap (256 operators need
  513 tokens) and is retained as defence-in-depth.
- **`test_history_json_key_confusion` could not fail** — its payload escaped the
  lookalike, so the pre-fix matcher never matched it either. Replaced with an
  unescaped lookalike; the 2.3.3 parser returns `HIJACK`, this one returns `REAL`.
- **`fuzz_eval` did not detect H-1**: it crossed the token boundary but discarded
  every result, so with all bounds removed it passed 50,000 iterations. Each
  pathological shape now asserts its contract — the sum shape checks the value is
  exactly n, which is what the out-of-bounds write corrupted.
- **`fuzz_ai`'s CRLF invariant was vacuous.** The assertion required a URL to be
  both control-byte-bearing and *accepted*, but the generated URLs were random
  bytes that the scheme check always rejects, so it could never fire. URLs are
  now built from a real accepted prefix plus fuzz bytes, with a mirrored
  assertion so the guard cannot be satisfied by rejecting everything.
- **The MED-7 rate probe inspected 1 key in 26** — it hard-coded the third letter
  of its probe keys while the generator randomised all three (194 of 4028
  accepted rates actually checked). It now walks exactly the keys planted.
- **The deep-nesting block asserted nothing.** It cannot be made discriminating
  end-to-end (a nested payload is rejected by `kept == 0` regardless), so the
  guard's contract is asserted directly, alongside a probe for the `]`-padding
  false accept.
- **No harness could reach the `totient` domain cap** — the generators emit no
  function-call syntax. A fifth pathological shape composes calls from a fixed
  vocabulary of function names.
- **`implicit_mul`'s own overflow bound had no test** (every `test_token_cap`
  input is a plain `1+1+…`); `2pi` terms are the only shape that reaches it —
  128 fit, 129 do not.
- **No test evaluated the expression `round(…)`**, so the evaluator binding the
  2.3.4 rename exists to protect could have been switched back to the
  ties-to-even builtin with the suite green.

### Fixed — other

- **Token cap rejected a valid expression followed by whitespace.** The check ran
  before the byte was classified, so a pass that emitted no token still counted.
- **Docs**: the 2.3.4 CHANGELOG claimed the README fix wrote "486 asserts" when
  it wrote 547; `SECURITY.md` said "Three harnesses" two sections after listing
  four; `docs/development.md` carried stale expected output; the quoted DCE
  statistics did not reproduce; `docs/architecture/002` repeated the mistaken
  claim about what the depth tests pin.

## [2.3.4] — 2026-08-13

**Cyrius 6.5.20 toolchain bump — first bump that is _not_ source-neutral — plus
six pre-existing defects fixed.** The 6.5.x toolchain broke the build in two ways:

1. **`f64_round` became a reserved builtin.** abaco had hand-rolled
   `fn f64_round` in `src/dsp.cyr` since the port, and 6.5.x rejects that
   outright. Investigating it turned up something worse than a rename: the
   compiler had been *silently shadowing* that function since at least 6.2.11,
   so the shipped `round()` was ties-to-**even** while the source, tests and
   citations all described ties-**away-from-zero**. See below — **`round()`
   changes for exact-`.5` inputs in this release.**
2. **Call arity is now enforced.** A bare `print(cstr)` compiled at 6.4.66 even
   though `lib/io.cyr` declares `print(msg, len)`; 6.5.20 rejects it. All three
   fuzz harnesses used the 1-arg form.

Auditing the bump then surfaced six pre-existing defects, none related to the
toolchain. In `src/eval.cyr`: an **out-of-bounds heap write** in the tokenizer
that produced silently wrong answers, an **unbounded exponent loop** (~81 years
of work from 20 bytes of input), **unbounded parser recursion** past
`ABACO_MAX_DEPTH`, an **uncapped `totient()` domain**, and **i64 accumulators
that wrapped** on long numeric literals. In `src/ai.cyr`, a new `fuzz_ai`
harness immediately found that **`CalcHistory_from_json` silently discarded the
entire history** if any field contained a `{` or `}`. All are fixed here with
regression tests — see *Fixed* and
[`docs/audit/2026-08-13-audit.md`](docs/audit/2026-08-13-audit.md).

**No stdlib re-batch** — the `[deps].stdlib` module list is unchanged and all 18
declared modules still exist at 6.5.20. Suite green at **547 asserts, 0
failures** (was 479); fuzz **4/4** at 20,000 iterations each; fmt/lint/vet clean
(per-file — see below); DCE build passes.

### Changed

- **Toolchain pin 6.4.66 → 6.5.20** (`cyrius.cyml [package].cyrius`).
- **`f64_round` → `f64_round_half_away`** (`src/dsp.cyr`), which **changes
  `round()` results for exact-`.5` inputs.** Call sites updated in
  `src/eval.cyr` (the evaluator's `round`), `src/dsp.cyr`
  (`_freq_semis_from_c0`), `tests/test_dsp.tcyr`, and `benches/bench.bcyr`.

  | input | 2.3.3 shipped | 2.3.4 |
  |-------|---------------|-------|
  | `round(0.5)` | 0 | **1** |
  | `round(2.5)` | 2 | **3** |
  | `round(-2.5)` | −2 | **−3** |
  | `round(3.5)` | 4 | 4 |

  The reason is worth recording, because it is not what it looks like. abaco's
  hand-rolled `f64_round` was **dead code**: `f64_round` has been a compiler
  intrinsic since at least 6.2.11, and the intrinsic shadowed the local
  definition without a diagnostic. Verified by building the 2.3.3 tree against
  the 6.2.11, 6.3.10 and 6.4.66 toolchains — all three answer `round(2.5) = 2`,
  i.e. ties-to-even, while the function 20 lines away in `src/dsp.cyr` said
  ties-away-from-zero and `docs/sources.md` cited it as such. So for four
  releases the documented behaviour and the shipped behaviour disagreed, and
  nothing could have caught it: the existing tests only checked `3.7`, `3.2` and
  `-3.7`, which both rounding modes answer identically.

  6.5.x promoting `f64_round` to a reserved word forced the name apart and made
  the divergence visible. Renaming restores the documented, tested, cited
  behaviour — ties away from zero, as the evaluator's `round()` was always
  specified to do and as a desk calculator is expected to behave.
  `test_round_ties_away` now pins **both** modes so they can never silently
  swap again.

  Two consequences worth noting. First, abaco no longer *supplies* `f64_round`
  to the vendored stdlib — at 6.4.66, `lib/math.cyr` called `f64_round` without
  defining it and resolved to abaco's copy (which the intrinsic had already
  displaced); at 6.5.20 it resolves to the intrinsic explicitly. Second, the
  `round_4096` benchmark went 7.86 µs → 26.7 µs. That is not a regression: the
  old figure timed a single `roundsd` instruction because the intrinsic had
  replaced the call, and the new figure is the first honest measurement of the
  hand-rolled function actually running.
- **Fuzz harnesses fixed for arity enforcement** — added a local `_fz_puts(s)`
  helper (`print(s, strlen(s))`) to `fuzz/fuzz_{eval,ntheory,units}.fcyr` and
  routed the 1-arg `print(...)` diagnostics through it. Diagnostic-only change;
  no invariant altered.
- **Deferral comments cross-referenced** — `cyrlint` has an untracked-deferral
  gate: a comment carrying a deferral marker (`TODO`, `FIXME`, `follow-up`,
  `deferred`, `for now`, `not yet`, `out of scope`, …) must carry a `CHANGELOG` /
  `roadmap` / `docs/` / `issue` / `See ` reference **on the same line**, or
  `#skip-lint`. The two hoosh live-fetch follow-ups in `src/ai.cyr` now point at
  `docs/development/roadmap.md`; the roadmap gained a matching "Still open"
  entry so the reference is real.
  **This gate is not new in 6.5.x** — verified by running the 6.3.10 and 6.4.66
  `cyrlint` binaries against the 2.3.3 tree, where it reports the same two
  deferrals. 2.3.1 and 2.3.3 both claimed "lint clean" because nothing was
  looking: CI matched only `^\s*warn ` lines (fixed below), and the advisory
  prints under a separate `deferral line N:` heading above a `0 warnings`
  summary that reads as success.
- **Stdlib re-vendored at 6.5.20** (`cyrius deps`). Module list unchanged; the
  bundles grew internally (`bayan` +774 lines, `syscalls_x86_64_agnos` +442,
  `alloc` +241, `io` +203, `vec` +187, `bench` +185, `syscalls_aarch64_linux`
  +138, `syscalls_linux_common` +92, `fmt` +61, `syscalls_macos` +65,
  `syscalls` +51, `syscalls_windows` +43, `atomic` +21, `ganita` +20,
  `syscalls_x86_64_linux` +18, `math` +8, `assert` +6, `string` +4;
  `alloc_*`, `args_*`, `hashmap`, `http`, `net`, `str` byte-identical).
- **Smoke binary `build/abaco`** ≈ 395,712 B — up ~42 KB from 353,408 B at
  2.3.3/6.4.66 (1203 unreachable fns, 312,537 B NOPed by DCE).
- **`dist/abaco.cyr` regenerated** — 123,434 B / 3,380 lines (was 112,517 B /
  3,167). Carries the `f64_round_half_away` rename, the evaluator bound checks
  and the JSON string-aware scanning, so it is **not**
  byte-identical to 2.3.3 and consumers must re-vendor. Any consumer that was
  calling the bundle's `f64_round` now silently gets the ties-to-even builtin
  instead — call `f64_round_half_away` to keep the old behaviour.

### Added

- **`test_round_ties_away`** (`tests/test_dsp.tcyr`) — pins the tie behaviour of
  both `f64_round_half_away` (0.5→1, 1.5→2, 2.5→3, −0.5→−1, −2.5→−3) *and* the
  6.5.x builtin `f64_round` (0.5→0, 2.5→2), so a future toolchain bump cannot
  silently swap one rounding mode for the other — the pre-existing tests used
  only `3.7`/`3.2`/`-3.7`, which both modes answer identically, which is exactly
  why the four-release divergence went unnoticed.
- **`test_token_cap`, `test_pow_exponent_cap`, `test_unary_and_power_depth`,
  `test_totient_cap`** (`tests/test_eval.tcyr`) — regression coverage for the
  four defects in *Fixed* below, each pinned either side of its boundary.
- **`test_long_literals`** (`tests/test_eval.tcyr`) — 19/20/21-digit integers
  stay positive and keep their magnitude, 19- and 65-digit fractions stay 1.0,
  leading zeros do not consume mantissa room, `1e-320` stays a nonzero
  subnormal, and whole numbers stay bit-exact.
- **`test_history_json_braces`, `test_history_json_key_confusion`**
  (`tests/test_ai.tcyr`) — brace/bracket payloads round-trip, and a genuine key
  wins over a lookalike inside a value.
- **`fuzz/fuzz_ai.fcyr`** — the crate's fourth fuzz harness, covering the
  previously unfuzzed `src/ai.cyr`: `nl_parse` on both random bytes and
  grammar-shaped phrases, `CalcHistory` ring-buffer bounds and JSON round-trip,
  `_ccy_load_body` on adversarial rate payloads and deep nesting, and
  `_ccy_validate_url`. It asserts the audit's stated safety invariants directly
  — every rate surviving the loader is finite/positive/< 10⁶ (MED-7), and no URL
  containing a control byte is ever accepted (CRLF injection, §4.1). Confirmed
  to discriminate: it fails on the 2.3.3 `src/ai.cyr` and passes 50,000
  iterations against this one.

  Suite total 479 → **547 asserts**.

### Fixed

Six defects found by the 2026-08-13 audit
([`docs/audit/2026-08-13-audit.md`](docs/audit/2026-08-13-audit.md)) — five in
`src/eval.cyr`, one in `src/ai.cyr`. All predate this release and are unrelated
to the toolchain bump; all were reproduced before being fixed and have
regression tests.

- **`tokenize()` wrote past the end of the token array — heap corruption.**
  `ABACO_MAX_TOKENS` (512) was declared and allocated against, but the token
  counter was never checked, so any input needing more than 512 tokens wrote
  outside `tok_alloc()`'s 8192 bytes. The bump allocator hands out the
  per-number `nend` scratch cells from the region immediately after the token
  array, so the overflow interleaved with them and **produced silently wrong
  answers long before it crashed** — a 343-term sum of ones returned 342, and
  every larger input also returned 342, with no error set. `TOK_IDENT` payloads
  are pointers, so a corrupted one was passed to `streq()` as a wild read.
  Around 16M tokens it SIGSEGVs. `tokenize` and `implicit_mul` now both bound
  every write and return `ABACO_TOK_OVERFLOW`, which `Evaluator_eval` and
  `Evaluator_eval_partial` surface as `ABACO_ERR_PARSE`. `implicit_mul` needs
  its own check: it inserts up to one `*` per token, so its output can exceed
  the cap even when its input did not.
- **`eval_pow` had an unbounded O(exponent) loop — DoS.** The integer-exponent
  fast path multiplied `exp` times with the count taken straight from user text
  and no cap, so `2^1000000000000000000` (20 bytes) was ~10¹⁸ multiplications,
  about **81 years** at the measured 2.57 ns/iteration. `2**N` and `pow(2,N)`
  reach the same path. Now capped at `ABACO_POW_EXACT_MAX` (1024), above which
  the existing O(1) `exp2`/`log2` path returns the identical value — f64 has
  already saturated to ±∞ or 0 by 2¹⁰²⁴, so every skipped iteration was
  provably a no-op. Same class of fix, and the same argument, as the Cyrius
  stdlib's own 6.4.69 clamp in `lib/math.cyr`. The three pathological inputs now
  return in **2 ms** total.
- **`ABACO_MAX_DEPTH` did not bound unary or power recursion — stack overflow.**
  Only the paren and function-argument sites charged depth. `parse_unary` and
  `parse_power` recursed into themselves without touching the counter, so
  `----…--1` and `2^2^2^…^1` were limited by nothing but the native stack.
  Both now charge depth and early-out with `ABACO_ERR_PARSE`, matching
  `parse_expr`. `docs/architecture/002-expression-depth-bound.md` claimed the
  bound already covered all recursion; corrected there too.
- **`totient(n)` had no domain cap.** The evaluator exposed it directly over an
  O(√n) trial-division loop while `factorial` (170) and `fibonacci` (92) were
  both bounded. Capped at `ABACO_TOTIENT_MAX` (10¹²), keeping the loop under
  ~10⁶ iterations.
- **`parse_number`'s i64 accumulators wrapped on long literals.** `int_part`,
  `frac_part` and `frac_div` were each multiplied by 10 per digit with no
  guard, so a ~19-digit integer literal wrapped i64 **negative** and a ~19-digit
  fraction wrapped `frac_div` into a nonsense divisor — both returning silent
  garbage. Replaced with an exact 18-digit mantissa plus a decimal exponent
  (`ABACO_MANT_DIGITS`, `ABACO_POW10_MAX`): the mantissa stops at the largest
  count that cannot overflow, and every further digit only moves the exponent,
  so there is no wrap point left. This is also *more* accurate for fractions —
  `3.14` is now one correctly-rounded 314/100 rather than an accumulation of
  inexact tenths — and it keeps whole numbers bit-exact, which `eval_pow`'s
  integer fast path depends on.
  Two follow-on effects: the literal's own decimal exponent and the scientific
  exponent are now combined *before* clamping (clamping them separately let a
  long fraction and a large exponent cancel into the wrong magnitude), and
  negative exponents divide in steps so representable subnormals like `1e-320`
  no longer collapse to 0. `1e400` now yields `+Inf` rather than the old finite
  `1e308` — the correct IEEE-754 overflow result, where the old clamp turned an
  overflow into a plausible-looking finite number.
- **`CalcHistory_from_json` lost the entire history if any field contained a
  brace.** Object boundaries were found by counting raw `{`/`}` without skipping
  string contents. Braces inside a JSON string are legal and need no escaping —
  and `CalcHistory_to_json` emits them verbatim — so one `{` or `}` in any
  input, result or timestamp shifted the boundary and made the rest of the array
  unparseable. A two-entry history containing `a}b` round-tripped to **zero**
  entries, silently, meaning `save_to_file` → `load_from_file` discarded
  everything. A `]` inside a field ended the array early by the same mechanism.
  All structural scanning now goes through a `_jf_skip_string` helper that
  honours backslash escapes. **Found by the new `fuzz_ai` harness on its first
  run.**
- **`_jf_find_value` matched key names inside values.** It searched for
  `"key"` anywhere in the object slice, so a value whose text looked like a key
  could be picked up as that field. It stayed benign only because
  `CalcHistory_to_json` always writes the real key first; a hand-written or
  attacker-supplied file carries no such ordering guarantee, and
  `load_from_file` reads untrusted data. The scan is now string-aware and only
  matches a string that is actually in key position (followed by `:`).

- **Parser limit globals namespaced** — `MAX_TOKENS` / `MAX_DEPTH` →
  `ABACO_MAX_TOKENS` / `ABACO_MAX_DEPTH`, joining `ABACO_ERR_*`. `MAX_TOKENS`
  collided with `enum TokLim { MAX_TOKENS = 128; }` in the stdlib's
  `lib/patra.cyr`, and duplicate globals are a **warning, not an error**, so a
  consumer bundling `dist/abaco.cyr` alongside `patra` could silently get 128 —
  a 4× undersized token array — with only a build warning to show for it.
- **Fuzz harness could not reach any of the above.** `fuzz_eval` capped inputs
  at 48 bytes, so against a 512-token limit it had a 10× margin it could never
  close, and it emitted `^` only through the ~0.04%/byte wild-byte path. The
  cap is now 1200 bytes, `^` and `!` are first-class biased bytes, and every
  4th iteration runs a targeted adversarial shape (long exponent runs, deep
  sign chains, deep `^` chains, token-array overruns). Confirmed to
  discriminate: the extended harness **hangs** against the 2.3.3 evaluator and
  passes 20,000 iterations against this one.
- **CI lint gate was blind to a whole advisory class.** `.github/workflows/ci.yml`
  matched only `^\s*warn ` lines, but `cyrlint` prints untracked deferrals as
  `deferral line N: …` followed by a `0 warnings` summary — so the gate went
  green while `src/ai.cyr` carried two untracked deferrals through **2.3.1,
  2.3.2 and 2.3.3**, each of which recorded "lint clean". The gate now matches
  both forms.
- **`cyrius lint`/`fmt` glob invocations silently checked one file.** `cyrlint`
  and `cyrfmt` accept a *single* path; the extra arguments from
  `cyrius lint src/*.cyr` are ignored without a diagnostic, so that command —
  as documented in `CLAUDE.md`'s Quick Start and used for prior releases —
  checked only `src/ai.cyr` and reported clean for the whole crate. `CLAUDE.md`
  now documents the per-file loop that CI already used. (Re-checked per file at
  2.3.4: all 7 modules are genuinely clean.)
- **Consumer stdlib list in `README.md` and `docs/guides/consuming-abaco.md` was
  broken.** Both still told consumers to declare `"json"` and `"u128"` — modules
  that stopped existing when 6.2.x folded them into `bayan` (abaco's own
  `[deps].stdlib` was updated at 2.2.5; the consumer-facing copies were not).
  `cyrius deps` cannot resolve those names, so anyone following the README would
  have failed at step one. Both lists now read `…, "math", "ganita", "io",
  "net", "http", "bayan"` — `ganita` was also missing, which would have left
  abaco's extended transcendentals undefined at link time. Pre-existing since
  2.2.5, surfaced while re-checking the dependency story for this bump.
- **`README.md` distlib command** was the pre-6.2.x bare `cyrius distlib`;
  distlib is profile-based now and writes `dist/abaco-abaco.cyr`, so the
  documented step needs the profile argument and the rename.
- **`README.md` status counts** — "381 tests" / "56 benchmarks" were several
  releases stale; now 547 asserts / 77 benchmarks. Consumer-snippet `tag` in
  `README.md` and the guide bumped 2.2.1 → 2.3.4.
- **`README.md` called hisab a consumer.** It is a *sibling* higher-math library
  with a distinct domain, as `CLAUDE.md` and `docs/development/state.md` both
  state; the ecosystem list now agrees with them.

## [2.3.3] — 2026-07-17

**Cyrius 6.4.66 toolchain bump + error-enum namespacing.** A maintenance patch
tracking the toolchain update, plus one hygiene fix surfaced by the 6.4.x lint.
**No stdlib re-batch** — unlike 2.2.5, the 6.4.x stdlib keeps the same module
layout, so abaco's `[deps].stdlib` list is unchanged and no source symbols
moved; the 6.4.x bundles only grew internally. The 6.4.x `cyrlint` adds an
error-enum-namespace advisory (proposal `2026-07-11-error-enum-namespace-lint-gate`):
a leaf library must prefix its error enum (`<LIB>_ERR_*`) so flat enum constants
don't collide across libraries. abaco's `EvalErr` members were bare `ERR_*`; they
are now `ABACO_ERR_*`. Suite green at **479 asserts, 0 failures**; fuzz 3/3 (5000
iterations each); fmt/lint/vet clean; clean-from-scratch DCE build passes;
benchmarks flat-to-faster (no regression).

### Changed

- **Toolchain pin 6.3.10 → 6.4.66** (`cyrius.cyml [package].cyrius`).
- **Stdlib re-vendored at 6.4.66** (`cyrius deps`). The module list in
  `[deps].stdlib` is unchanged — all 18 modules abaco depends on still exist and
  expose the same API. The 6.4.x bundles grew internally (e.g. `bayan`
  +1106 lines, `math` +246, `io` +157, `syscalls` +53, `alloc` +39, `net` +22,
  `fnptr` +17, `ganita` +7); the 10 unchanged declared deps (`string`, `fmt`,
  `vec`, `str`, `tagged`, `hashmap`, `assert`, `bench`, `args`, `http`) are
  byte-identical. The symbols abaco calls (`bayan_u64_powmod`,
  `bayan_json_{parse,key,value}`, the `ganita` extended transcendentals /
  combinatorics) resolve unchanged.
- **`EvalErr` error enum namespaced `ERR_*` → `ABACO_ERR_*`** — `ERR_NONE`,
  `ERR_DIV_ZERO`, `ERR_UNKNOWN_FN`, `ERR_UNKNOWN_VAR`, `ERR_PARSE`, `ERR_MATH`,
  `ERR_INVALID` are now `ABACO_ERR_*`. Clears the new 6.4.x `cyrlint`
  error-enum-namespace advisory (a leaf lib must prefix its error enum so the
  flat enum constant doesn't collide with the sakshi base logger's reserved
  `ERR_*` or another library's). Behaviour-neutral: the underlying integer
  values (0–6) and all control flow are identical; only the identifiers change.
  Callers comparing `eval_err(e)` against these constants must use the new
  names (safe: no live bundle consumer is wired yet).
- **Smoke binary `build/abaco`** ≈ 353,408 B — down ~4.3 KB from 357,736 B at
  2.3.1/6.3.10. The 6.4.x stdlib carries more code that DCE NOPs (1134
  unreachable fns, 286,827 B NOPed vs 1072/271,671 B at 6.3.10) but the resident
  binary is marginally smaller.
- **`dist/abaco.cyr` regenerated** — **no longer byte-identical to 2.3.2**; the
  bundle now carries the `ABACO_ERR_*` names (and the 2.3.3 version header).
  Consumers must re-vendor the bundle.

## [2.3.2] — 2026-07-05

**dB conversion constant fix.** The DSP decibel constants `DB_SCALE` (20/ln10),
`DB_EXP` (ln10/20), and `DB_GAIN_EXP` (ln10/40) were encoded from slightly-wrong
f64 bit patterns — all three shared a corrupted mantissa (`…764D5B4BCDB5`).
`DB_SCALE * DB_EXP` came to **0.99919** instead of ~1.0, so
`amplitude_to_db(db_to_amplitude(db))` was no longer an identity: the round trip
drifted **~0.081% of |db|**, exceeding a 0.01 dB tolerance for |db| ≥ 20. Small
levels looked fine (which is why the pre-existing tests missed it), but at
mixing/mastering levels the error was real — −0.049 dB at |db|=60. This is a
Cyrius-port encoding regression, **not** an f32→f64 precision issue: the Rust
`abaco-1.1.0` f32 originals round-trip tightly. Suite green at **479 asserts, 0
failures** (+7 from the new round-trip guard); fmt/lint/vet clean.

### Fixed

- **`DB_SCALE` `0x40215D38B4E225BA` → `0x40215F2CED384F28`** (8.682073… →
  8.685889638065035 — the correctly-rounded 20/ln(10)).
- **`DB_EXP` `0x3FBD764D5B4BCDB5` → `0x3FBD791C5F888823`** (0.115086… →
  0.11512925464970229 — ln(10)/20).
- **`DB_GAIN_EXP` `0x3FAD764D5B4BCDB5` → `0x3FAD791C5F888823`** (0.057543… →
  0.057564627324851146 — ln(10)/40, used in filter gain/shelf coefficient design).

### Added

- **`test_db_roundtrip`** in `tests/test_dsp.tcyr` — asserts
  `amplitude_to_db(db_to_amplitude(db)) == db` within 0.01 dB across
  ±{0, 6, 20, 60}. Anchored at |db|=60 it fails on the old constants, guarding
  the encoding going forward.

### Changed

- **`dist/abaco.cyr` regenerated** — **no longer byte-identical to 2.3.0/2.3.1**;
  it now carries the corrected constants (and an expanded rationale comment).
  Consumers must re-vendor the bundle.

## [2.3.1] — 2026-06-30

**Cyrius 6.3.10 toolchain bump.** A maintenance patch tracking the toolchain
update. **No stdlib re-batch this time** — unlike 2.2.5, the 6.3.x stdlib keeps
the same module layout, so abaco's `[deps].stdlib` list is unchanged and no
source symbols moved. No functional change to abaco's surface; the `dist/abaco.cyr`
bundle is byte-identical to 2.3.0 except for its version header. Suite green at
**472 asserts, 0 failures**; fuzz 3/3 (5000 iterations each); fmt/lint/vet clean;
clean-from-scratch DCE build passes; benchmarks flat (no regression).

### Changed

- **Toolchain pin 6.2.11 → 6.3.10** (`cyrius.cyml [package].cyrius`).
- **Stdlib re-vendored at 6.3.10** (`cyrius deps`). The module list in
  `[deps].stdlib` is unchanged — all 18 modules abaco depends on still exist and
  expose the same API. The 6.3.x bundles grew internally (e.g. `bayan`
  +144 lines, `net` +38, `math` +5) but the symbols abaco calls
  (`bayan_u64_powmod`, `bayan_json_{parse,key,value}`, the `ganita` extended
  transcendentals / combinatorics) resolve unchanged.
- **Smoke binary `build/abaco`** ≈ 357,736 B (~358 KB) — essentially unchanged
  from 2.3.0; the marginal growth tracks the larger 6.3.x `bayan`/`net` bundles
  that DCE NOPs but leaves resident (1072 unreachable fns, 271,671 B NOPed).

## [2.3.0] — 2026-06-15

**Opens the 2.3.x ecosystem-rollout minor with the deferred API cleanups.** The
two source/API changes held back from patch releases (an API change fits a
minor, not a patch) land here. Suite green at **472 asserts, 0 failures**; fuzz
3/3; fmt/lint/vet clean; clean-from-scratch DCE build passes; benchmarks hold
no regression.

### Changed

- **Migrated off the deprecated `bayan` back-compat aliases** to the canonical
  `bayan_*` API (deferred from 2.2.5). `mod_pow` now calls `bayan_u64_powmod`;
  the currency-cache JSON path calls `bayan_json_parse` / `bayan_json_key` /
  `bayan_json_value`. abaco no longer routes through bayan's deprecated shim
  layer, so it is unaffected when those aliases are eventually removed upstream.

### Removed

- **Trimmed three semi-public uncalled helpers** flagged in the 2.2.4 dead-code
  audit (deferred to the 2.3.0 boundary where an API change is appropriate):
  - `mod_mul` (`src/ntheory.cyr`) — superseded; `is_prime` uses `mod_pow` only.
    Removing it drops abaco's last use of `bayan_u64_mulmod`.
  - `reg_alias_exact` (`src/units.cyr`) — the live alias path is `reg_alias`.
  - `eval_has_more` (`src/eval.cyr`) — the parser uses `eval_at` / `eval_not_at`.

  These were never exercised by abaco's tests and were DCE-stripped from
  binaries already; the removal is a source-surface cleanup. Technically a
  public-symbol removal, hence the minor bump.

## [2.2.5] — 2026-06-15

**Cyrius 6.2.11 toolchain bump + stdlib re-batch.** A maintenance patch tracking
the toolchain's stdlib reorganization. No functional change to abaco's surface —
suite green at **472 asserts, 0 failures**; fuzz 3/3; fmt/lint/vet clean.

### Changed

- **Toolchain pin 6.0.1 → 6.2.11** (`cyrius.cyml [package].cyrius`).
- **Stdlib re-batch in `[deps].stdlib`.** The 6.2.x stdlib merged several
  modules; abaco's dependency list follows. Source symbols are unchanged —
  they resolve through the new bundles:
  - `json` + `u128` → **`bayan`** (batched bundle: base64/csv/u128/bigint/toml/
    cyml/json). `json_{parse,key,value}` and `u64_mulmod/powmod` resolve via
    bayan's back-compat aliases.
  - Extended math (`f64_{a,}sinh/cosh/tanh`, `f64_asin/acos`, `f64_atan2`,
    `fibonacci`, `binomial`) moved out of `math` into **`ganita`** — added to
    the deps list. The slim `math` retains the basics (`f64_sin/cos/sqrt/log`,
    `f64_pow`, constants).
- **`distlib` is profile-based.** 6.2.x dropped the flat `[lib]` form; the
  manifest now uses `[lib.abaco]` and `cyrius distlib abaco` writes
  `dist/abaco-abaco.cyr`, renamed to the consumer path `dist/abaco.cyr`. CI and
  release workflows updated to match.
- **Test includes.** `tests/test_{ai,integration}.tcyr` pointed their dead
  `include "lib/json.cyr"` at `lib/bayan.cyr`.
- **Smoke binary `build/abaco`** grew ~247 KB → ~356 KB: the batched
  `bayan`/`ganita` bundles carry more code that DCE NOPs but leaves resident
  (expected for a library smoke entry; consumers DCE per their own surface).

### Deferred (2.3.0)

- Migrate off the deprecated `bayan` back-compat aliases to the canonical
  `bayan_*` API. The shims exist only for the downstream migration window and
  will be removed once consumers re-pin — appropriate at the 2.3.0 boundary,
  not a patch.

## [2.2.4] — 2026-05-26

**Closeout of the 2.2.x modernization arc** (last patch before 2.3.0). A
full closeout pass — clean build, full suite, dead-code audit, downstream
consumability check, security re-scan, doc sync, version verify. Suite green at
**472 asserts, 0 failures**; clean-from-scratch DCE build passes.

### Verified

- **Downstream consumability** — built a synthetic consumer that depends on
  abaco purely via `[deps.abaco] modules = ["dist/abaco.cyr"]` + the stdlib list
  (no manual includes), exercising `Evaluator_eval`, `UnitRegistry_convert`, and
  `is_prime`. Confirms the bundle contract ([ADR 0001](docs/adr/0001-dist-bundle-distribution.md))
  is genuinely consumable end-to-end.
- **Clean build** — `rm -rf build && cyrius deps && CYRIUS_DCE=1 cyrius build`
  passes; smoke binary 246,968 B.
- **Security re-scan** — no `exec`/`fork`/`sys_system`, no hardcoded system
  paths, no large stack buffers (CI parity).

### Changed

- **Dead-code audit.** Removed the unused private helper `_nl_split` in
  `src/ai.cyr` (superseded by `_nl_split_ws`). Floor: the smoke `main()`
  exercises no library surface, so DCE NOPs the whole library (709 fns /
  ~185 KB) — this is expected for a library and not a source-cleanliness
  signal. Of the public surface, ~40 functions (`Value_*`, `ConversionResult_*`,
  `batch_*`, `CalcHistory_save/load_from_file`, …) are exercised by consumers
  rather than abaco's own tests — retained as product surface. A small set of
  semi-public-but-uncalled helpers (`mod_mul`, `reg_alias_exact`,
  `eval_has_more`) is flagged for a possible trim at the **2.3.0** boundary,
  where an API change is appropriate; kept here to avoid a breaking change in a
  patch (DCE strips them from binaries regardless).
- **Consumer docs corrected.** abaco has **no live bundle consumer today**.
  hisab is a *sibling* higher-math library (linear algebra / geometry /
  calculus) with a distinct domain — it does not depend on abaco. The intended
  consumers (the Abacus desktop app; dhvani, from which abaco's DSP was ported)
  are an ecosystem-rollout item tracked for 2.3.x. `state.md` / `CLAUDE.md`
  updated to say *planned* rather than current.

### Notes

- No functional source change beyond the `_nl_split` removal; `dist/abaco.cyr`
  differs from 2.2.3 only by that removal + the version stamp.

## [2.2.3] — 2026-05-26

Third slot of the 2.2.x arc: **P(-1) hardening + convention alignment**. A fresh
security audit under 6.0.1 closes the two deferred items from the 2026-04-14
audit. Suite green at **472 asserts, 0 failures** (was 470).

### Security

- **MED-4 — `json_parse` stack-exhaustion guard (fixed).** `lib/json.cyr`'s
  `json_parse` recurses once per nesting level with no depth cap, and abaco
  feeds it the `rates` object from a currency endpoint. A deeply-nested payload
  from a compromised / MITM'd server could exhaust the native stack before any
  value is read. Added `_ccy_json_depth_ok` — bounds nesting at
  `CCY_MAX_JSON_DEPTH = 8` before `json_parse` runs (legitimate fiat-rate maps
  are depth-1). Regression: `test_ccy_deep_nesting_rejected`. Defense-in-depth
  over the existing HTTPS guard. (+2 asserts.)
- **LOW-8 — hashmap HashDoS (documented; upstream).** `lib/hashmap.cyr` uses an
  unseeded content hash (CWE-407). abaco's residual risk is **LOW** — registry
  keys are fixed/trusted, currency keys arrive only over validated HTTPS, and
  expression variable names are consumer-supplied. No abaco-side change; a
  seeded/SipHash-class hash is recommended for the cyrius stdlib.
- Full report: [`docs/audit/2026-05-26-audit.md`](docs/audit/2026-05-26-audit.md).
  The 2026-04-14 mitigations (HIGH-1/2/3, MED-5/6/7, LOW-9a/10) were re-verified
  under 6.0.1. No new HIGH/CRITICAL findings; `src/` has no fixed-size stack
  buffers and no raw syscalls.

### Changed

- **Fuzz harnesses renamed `fuzz/fuzz_*.cyr` → `fuzz/fuzz_*.fcyr`** (the
  patra/sigil `.fcyr` extension); `fuzz/run.sh` simplified to a `*.fcyr` loop and
  CI updated to glob `fuzz/*.fcyr`.
- `src/ai.cyr` — added the MED-4 depth guard (the bundle grows accordingly).

### Added

- `docs/audit/2026-05-26-audit.md` — the P(-1) hardening audit report.
- `docs/benchmarks.md` — 3-point trend (baseline → 4.8.5-optimized → 6.0.1)
  proving no regression held across the arc; `is_prime_small` 17µs → 2µs → 1µs.
- [ADR 0004](docs/adr/0004-error-handling-defer-sakshi.md) — error handling stays
  enums-by-value; **sakshi adoption deferred on heft-vs-need** (user-ratified): a
  transitive dep every consumer must vendor, with no concrete need in abaco
  today. Recorded as an explicit, non-conforming exception with concrete
  re-examine triggers — a consumer surfacing a specific need, or sakshi being
  folded into the stdlib. Same evaluation: flat `tests/*.tcyr` layout kept.

## [2.2.2] — 2026-05-26

Second slot of the 2.2.x modernization arc: **documentation depth + light
hardening**. No source changes — `src/` is byte-identical to 2.2.1 (the bundle
differs only by version stamp); this slot adds tests, docs, and a fresh
benchmark baseline. Suite green at **470 asserts, 0 failures** (was 452).

### Added

- **`docs/architecture/`** — non-obvious invariants that can't be derived from a
  single function: token storage layout, expression depth bound (`MAX_DEPTH`),
  unit-registry two-map hashing + lookup order, Miller–Rabin witness validity
  bound. (README + 4 numbered notes.)
- **`docs/adr/`** — architecture decision records (+ template): dist-bundle
  distribution (0001), `eval_pow` vs stdlib `f64_pow` precision fast path
  (0002), deterministic Miller–Rabin over a fixed witness set (0003).
- **`docs/guides/consuming-abaco.md`** — how hisab/dhvani/Abacus wire
  `dist/abaco.cyr` as a dependency, with an API surface map.
- **LOW-9b regression tests** (closes the open 2026-04-14 audit item):
  - `test_ai::test_ccy_truncated_body` — a truncated body / lying
    Content-Length is rejected cleanly (`AI_ERR_CURRENCY`), and `_jf_get_string`
    is shown len-bounded (no over-read past the declared length). +5 asserts.
  - `test_units::test_hashmap_collisions` — a 200-entry round-trip exercises the
    cstr-keyed registry map well past its 16-slot cap (guaranteed collisions +
    grows); every key must read back. +13 asserts (with integrity check).
  - `test_units::test_registry_integrity` — per-category lookup + conversion
    integrity across the registry surface.

### Changed

- **`docs/sources.md` completeness audit** — every algorithm, formula, and
  constant cross-checked against a citation; added PolyBLEP (Välimäki &
  Huovilainen 2007), the constant-power pan/crossfade law, and the exponential
  envelope time constant.
- **`docs/README.md`** index refreshed (architecture/, adr/, guides/, sources,
  doc-health, development/); **`docs/mcp-tools.md`** read-through vs `src/ai.cyr`
  — the 5 tools mapped to their backing functions, implementation status (engine
  vs consumer-side server) clarified.
- **Benchmark baseline refreshed under 6.0.1** (`bench-latest.md` +
  `bench-history.csv`) as the early arc baseline; `is_prime_small` 2µs → 1µs.
  The full 3-point trend lands in 2.2.3.
- `docs/doc-health.md` refreshed: 30 docs, 0 stale, 0 read-through outstanding.

## [2.2.1] — 2026-05-26

Cyrius 5.7.23 → 6.0.1 upgrade and first slot of the 2.2.x modernization
arc — aligning abaco with the patra/sigil first-party reference shape.
Full suite green at **452 asserts, 0 failures** (up from 442 with SIMD
quarantined). No public API changes. Forward plan:
[`docs/development/roadmap.md`](docs/development/roadmap.md).

### Changed

- **Cyrius pin 5.7.23 → 6.0.1.** 6.0.x is internal to the toolchain
  (the `cc5→cycc` / `cyrc→cybs` rename ceremony plus two stdlib-path
  fixes) — abaco's `src/` builds clean against it with no language
  changes required.
- **`lib/` is no longer committed.** It's a build artifact regenerated
  by `cyrius deps` from `[deps].stdlib`, gitignored to match patra/sigil.
  Eliminates the "cwd ./lib/ shadows version-pinned snapshot" note and
  keeps the vendored stdlib version-matched to the pin automatically.
- **CI/release modernized to the patra/sigil shape:**
  - Toolchain installs via the upstream `scripts/install.sh`, reading the
    version straight from the `cyrius.cyml` pin (single source of truth).
  - CI now gates on `cyrius fmt --check` and `cyrius lint` (src is
    warning-clean), verifies `dist/abaco.cyr` is current, and runs the
    full `.tcyr` suite (SIMD included).
  - Release regenerates the bundle with `cyrius distlib` and ships
    `dist/abaco.cyr` alongside the source tarball + smoke binary.
  - Release tag filter narrowed to plain semver (`X.Y.Z`); the old
    `v`-prefixed style is dropped to match `git tag $(cat VERSION)`.
- Local `f64_pow` in `src/eval.cyr` renamed to **`eval_pow`** — it shadowed
  stdlib `lib/math.cyr`'s `f64_pow` (duplicate-fn warning). The evaluator
  keeps its integer-exponent fast path (exact whole powers); the rename
  just disambiguates it from the stdlib transcendental form.

### Added

- **`dist/abaco.cyr` — self-contained library bundle** generated by
  `cyrius distlib` from the new `[lib] modules` list in `cyrius.cyml`.
  This is the consumer-facing artifact: hisab, dhvani, and the Abacus
  desktop app import abaco via `[deps.abaco] modules = ["dist/abaco.cyr"]`.
- `docs/development/roadmap.md` (forward 2.2.x arc) and
  `docs/development/state.md` (volatile state snapshot), per first-party
  standards.
- `docs/sources.md` — academic/domain citations for every algorithm,
  formula, and constant (required for a math crate).

### Fixed

- **`tests/test_ntheory.tcyr` compile failure** under 6.0.1 — it compared
  `tag(r) == ERR` / `tag(r) == OK` against bare constants the stdlib
  dropped in the v5.8.x `Result` migration. `prev_prime` returns
  `Ok`/`Err`, so the asserts now use `is_ok(r)` / `is_err_result(r)` from
  `lib/result.cyr`. (107 asserts.)
- `src/core.cyr` consecutive blank lines and `src/dsp.cyr` 120-column
  overflow (cubic-interpolation coefficient split into an intermediate) —
  both cleared so the lint gate can be blocking.

### Removed

- **`tests/test_simd.tcyr` quarantine.** The `f64v_*` SIMD intrinsics
  that SIGSEGV'd under Cyrius 5.7.23 are fixed in 6.0.1 — the test passes
  (10 asserts) and `src/dsp.cyr`'s `batch_*` wrappers are sound again.
  CI no longer skips it.
- 25 committed `lib/*.cyr` stdlib files (now regenerated via `cyrius deps`).

### Migration

- Run `cyrius deps` after pulling to vendor the 6.0.1 stdlib into `lib/`.
- Consumers: `dist/abaco.cyr` is the import surface — no source-API change,
  but the bundle is new this release.

## [2.2.0] — 2026-04-28

Cyrius 4.10.2 → 5.7.23 upgrade and project modernization. No source
changes — abaco's `src/` builds clean against 5.7.23. 442 test asserts
pass; `tests/test_simd.tcyr` is quarantined (see Known issues).

### Changed

- **Cyrius bumped 4.10.2 → 5.7.23.** All `lib/` stdlib files refreshed
  via `cyrius deps`.
- **Manifest renamed `cyrius.toml` → `cyrius.cyml`** and modernized:
  - `version` now interpolates from the `VERSION` file via
    `${file:VERSION}` (single source of truth).
  - Added `repository = "https://github.com/MacCracken/abaco"`.
  - `output` is now `build/abaco` to match the standard layout.
  - `[deps].stdlib` is now multi-line for diff-friendliness.
- **CI/release workflows modernized** to match the yukti/daimon shape:
  - Toolchain version is read directly from `cyrius.cyml` — no more
    parallel `.cyrius-toolchain` pin to keep in sync.
  - New steps: `cyrius deps`, `cyrius vet`, advisory `cyrius lint`,
    DCE-enabled build, ELF verification, best-effort aarch64
    cross-build, security pattern scan, doc-presence check.
  - Release workflow accepts both `1.2.3` and `v1.2.3` tag styles,
    archives source + per-arch binaries with `SHA256SUMS`, and pulls
    the per-version body straight from `CHANGELOG.md`.

### Removed

- `.cyrius-toolchain` — superseded by reading the version from
  `cyrius.cyml` (`grep -oP '(?<=^cyrius = ")[^"]+' cyrius.cyml`).
- 40 stale `lib/*.cyr` files that were never referenced from `src/`
  (leftovers from earlier dep experiments: `audio`, `chrono`,
  `linalg`, `mabda`, `patra`, `regex`, `sakshi`, `sigil`, `thread`,
  `toml`, `ws`, `yukti`, etc.). `cyrius deps` now produces a `lib/`
  that exactly matches `[deps].stdlib`.

### Known issues

- **`tests/test_simd.tcyr` quarantined.** The `f64v_*` SIMD
  intrinsics (`f64v_add` / `f64v_sub` / `f64v_mul` / `f64v_div` /
  `f64v_sqrt` / `f64v_abs` / `f64v_fmadd`) SIGSEGV at runtime under
  Cyrius 5.7.23. This is a pre-existing compiler regression — the
  test last passed on 4.8.5; the prior CI loop only checked for
  the literal string `failed` in test output, so the crash went
  unnoticed across the 4.8.5 → 4.10.2 bump. The new CI's strict
  exit-code check exposes it. `src/dsp.cyr`'s `batch_*` thin
  wrappers (`batch_add` / `batch_sub` / `batch_mul` / `batch_div`
  / `batch_sqrt` / `batch_abs` / `batch_mac` / `batch_fmadd`) are
  affected at runtime too — DCE strips them in release builds
  today, but any caller that lands will hit the same crash. CI
  and release workflows skip `test_simd` until the intrinsics are
  fixed upstream.

## [2.1.0] — 2026-04-15

Cyrius 4.10.2 upgrade — stdlib now provides primitives that were
previously hand-rolled in abaco. Net effect: less code to maintain,
identical behaviour, and abaco gains stdlib improvements for free
(e.g. `f64_parse` handles scientific notation and NaN/Inf).

### Changed

- **Cyrius bumped 4.8.5 → 4.10.2.** All `lib/` stdlib files synced.
- **`src/dsp.cyr`** — removed 8 hand-rolled functions now in stdlib
  `math.cyr`: `f64_clamp`, `f64_max`, `f64_min`, `f64_lerp`,
  `f64_hypot`, `f64_trunc`, `f64_fract`, `f64_sign`. Call sites
  resolve to the stdlib versions transparently.
- **`src/eval.cyr`** — `CONST_PI`/`CONST_E`/`CONST_TAU` now alias
  `F64_PI`/`F64_E`/`F64_TAU` from stdlib. `gcd_int` delegates to
  stdlib `gcd()`. `lcm()` dispatch delegates to stdlib `lcm()`.
- **`src/ntheory.cyr`** — `fibonacci` and `binomial` removed; callers
  resolve to identical stdlib implementations in `math.cyr`.
- **`src/ai.cyr`** — `_nl_parse_f64` now uses stdlib `f64_parse` for
  the heavy lifting while preserving strict "entire string consumed"
  semantics (CWE-917 guard intact).

### Added (stdlib)

- **`lib/math.cyr`** gains: `f64_lerp`, `f64_hypot`, `f64_sign`,
  `f64_trunc`, `f64_fract`, `gcd`, `lcm`, `fibonacci`, `binomial`,
  `f64_parse`, `f64_parse_ok`.
- **`lib/fmt.cyr`** — `fmt_sprintf` now takes a `bufsz` parameter for
  bounds-checked formatting (breaking change in stdlib; no abaco call
  sites affected).
- **`lib/linalg.cyr`** — new stdlib module (LU, Cholesky, QR,
  determinant, inverse, least-squares). Not yet dep'd by abaco.
- **`lib/cyml.cyr`** — new stdlib module (CYML document parser).

## [2.0.0] — 2026-04-14

Major version bump: abaco is no longer a Rust crate. The entire library
has been ported to [Cyrius][cyrius] and the Rust implementation removed.
This is a breaking change for anyone who was depending on `abaco` via
`crates.io` or Cargo.

[cyrius]: https://github.com/MacCracken/cyrius

### Breaking

- **Implementation language changed from Rust to Cyrius.** `Cargo.toml`,
  `crates/*`, and all `.rs` sources are gone.
- **Distribution format changed.** abaco is now a Cyrius module set
  consumed via `[deps.abaco]` in a downstream `cyrius.toml`, not a
  crates.io dependency.
- **API shape changed.** Method-style `Evaluator::new()`/`.eval()` is now
  prefix-style `Evaluator_new()` / `Evaluator_eval(e, ...)`. See
  `docs/architecture.md` for naming conventions.
- **f64 values are bit patterns** through the public API (Cyrius convention).
- **`#[non_exhaustive]`, `Serialize`/`Deserialize`, `Display`, async
  futures** — no Rust-specific annotations apply anymore. Structured
  output goes through explicit `*_to_latex`, `*_to_json`, etc.
- **No Cargo features.** The `ai` feature is now an included module
  (`src/ai.cyr`), not feature-gated at link time. Cyrius's cross-unit
  DCE strips unused modules at build.

### Added — Cyrius port

- **`src/ai.cyr`** (520 lines) — NL parsing, `CalcHistory`,
  `CurrencyCache` with live `http_get` fetch and nested JSON extractor.
- **DSP expansions** — Hann / Hamming / Blackman / Kaiser windows,
  `window_kaiser_fill` (hoists I0(β) denom), `_bessel_i0`, `f64_cubic`
  (Catmull–Rom), `f64_sinc`, `sinc_kernel`, `freq_to_pitch_class`,
  `freq_to_octave`, `pitch_class_name`, `samples_to_ms` /
  `ms_to_samples`, `bpm_to_hz` / `hz_to_bpm`.
- **`CAT_PITCH` category** — semitone / cent / octave unit conversions.
- **BPM in `CAT_FREQUENCY`** — `registry.convert(120, "bpm", "Hz")`
  works naturally.
- **Multi-word aliases** — `"square kilometers"`, `"meters per second"`,
  `"kilometers per hour"`, `"miles per hour"`, `"miles per gallon"`.
- **`programs/basic.cyr`** — runnable end-to-end demo.
- **`fuzz/` harnesses** — `fuzz_eval`, `fuzz_ntheory`, `fuzz_units`
  with a `run.sh` runner. Clean at 50k iters each.
- **`cyrius capacity`** + `cyrius doc --check` wired into the dev loop.

### Changed

- Test count: 283 → **381 assertions** across 6 `.tcyr` files.
- Benchmarks: 56 tracked in `bench-history.csv`, last-3-runs table in
  `bench-latest.md`.
- Hyperbolic trig (`sinh`/`cosh`/`tanh`) now uses stdlib
  `lib/math.cyr::f64_sinh/cosh/tanh` instead of inlined formulas.
- Numeric constants in `src/dsp.cyr` use `_` digit separators
  (Cyrius 4.8.0): `0x4009_21FB_5444_2D18`.
- Docs rewritten for Cyrius — `README.md`, `docs/architecture.md`,
  `docs/development.md`, `CONTRIBUTING.md`, `SECURITY.md`.

### Known gaps

- **u128 is_prime perf** — Cyrius 4.8.0 `u128_mod` software long-division
  is ~40× slower than the current binary double-and-add; reverted.
  Waiting on hardware 128-bit div-mod emission.
- **`asin` / `acos` / `atan` / `atan2`** — still identity-formula stopgaps;
  filed as P1-2 in `cyrius/docs/issues/stdlib-math-recommendations-from-abaco.md`.
- **dBFS** — log-scale unit, requires special handling beyond the
  linear `to_base` factor; deferred.

## [1.1.0] - 2026-03-27

### Added

- **`ntheory` module** — number theory primitives, zero dependencies:
  - `is_prime(n)` — deterministic Miller-Rabin, correct for all u64 (Sorenson & Webster 2015 witnesses)
  - `next_prime(n)`, `prev_prime(n)` — nearest prime search
  - `factor(n)` — prime factorization via trial division, returns sorted `Vec<u64>`
  - `totient(n)` — Euler's totient function
  - `fibonacci(n)` — fast doubling algorithm, exact for n <= 93
  - `binomial(n, k)` — overflow-safe multiplicative formula
- **Evaluator functions** from ntheory: `isprime`, `nextprime`, `prevprime`, `totient`, `fibonacci`/`fib`, `binomial`/`choose`
- 8 ntheory criterion benchmarks (is_prime, factor, totient, fibonacci, binomial)
- 28 new tests (348 total + 10 doctests)
- 8 doc-tested examples in ntheory module

### Changed

- Evaluator now supports 43+ functions (was 35+)
- Roadmap updated with hisab integration plan (solver bridge, symbolic algebra, verified evaluation)

## [1.0.0] - 2026-03-27

**Abaco's first stable release.** Public API is now frozen — no breaking changes without a major version bump.

### Added

- **Implicit multiplication** — `2(3+4)`, `2pi`, `(2)(3)`, `(3)4` all work naturally
- **Factorial** — `factorial(n)` function and `n!` postfix operator (0..170)
- **GCD / LCM** — `gcd(a, b)` and `lcm(a, b)` functions
- **Statistical functions** — `mean(...)`, `avg(...)`, `median(...)`, `stddev(...)`, `stdev(...)` with variable arity
- **LaTeX output** — `Value::to_latex()` renders fractions as `\frac{n}{d}`, complex as `a + bi`, large floats in scientific notation
- **Conversion history persistence** — `CalculationHistory::to_json()`, `from_json()`, `save_to_file()`, `load_from_file()`
- **Partial parse / live evaluation** — `Evaluator::eval_partial()` for live-as-you-type feedback with error recovery
- **`Token::Bang`** variant for `!` postfix factorial
- 37 new tests (320 total + 2 doctests)

### Changed

- `lib.rs` crate docs updated to reflect full 1.0 feature set
- Expression evaluator now supports 35+ functions (was 28+)

## [0.23.0] - 2026-03-27

### Added

- **4 new unit categories** (18 total, was 14):
  - **Fuel Economy**: km/L, mpg, L/100km with reciprocal conversion support
  - **Density**: kg/m³, g/cm³, g/mL, kg/L, lb/ft³
  - **Luminosity** (Illuminance): lux, foot-candle, lm/m², phot
  - **Viscosity** (Dynamic): Pa·s, mPa·s, poise, centipoise
- **Reciprocal unit conversion** — `Unit::new_inverse()` for units where `base = factor / value` (e.g., L/100km)
- **Unit aliases and abbreviation normalization** — 80+ aliases:
  - Temperature: °C, °F, degC, degF, centigrade
  - British spellings: metres, kilometres, litres, gramme
  - Common abbreviations: kph, kmh, sec, hrs, lbs, yrs
  - Area phrases: "sq m", "sq km", "square feet"
  - Speed phrases: "meters per second", "kilometers per hour"
- **Live currency exchange rates** via hoosh service (feature-gated: `ai`)
  - `CurrencyConverter` with configurable base URL and cache TTL
  - In-memory rate caching with TTL (default: 1 hour)
  - Offline fallback: uses stale cache when service is unreachable
  - `set_rates()` for manual/test rate injection
  - Cross-rate conversion (EUR→JPY goes through base currency)
- 30 new tests (283 total, was 253), 6 new benchmarks (56 total)

### Changed

- `Unit` struct gains `to_base_inverse: bool` field for reciprocal conversions
- `UnitCategory` enum: 4 new variants (FuelEconomy, Density, Luminosity, Viscosity)
- `AiError` enum: 2 new variants (CurrencyError, HttpError)
- Registry HashMap capacities increased for 120+ units + aliases
- `serde_json` and `uuid` dependencies removed (unused)
- `chrono` moved behind `ai` feature gate (was always-on)
- Default dependency count: 3 (serde, thiserror, tracing)

### Hardened (P-1 audit, pre-0.23)

- `#[non_exhaustive]` on all 7 public enums
- `#[must_use]` on all pure functions
- `#[inline]` on hot-path functions (tokenize, eval, find_unit, convert)
- Recursion depth limit (256) in expression evaluator — prevents stack overflow
- All dependencies updated to latest compatible versions

## [0.22.4] - 2026-03-22

### Added

- `dsp` module — pure numeric DSP math primitives for audio engines
  - Decibel conversions: `amplitude_to_db`, `db_to_amplitude` (f32 and f64 variants), `db_gain_factor`
  - MIDI: `midi_to_freq`, `freq_to_midi`, constants `A4_FREQUENCY`, `A4_MIDI_NOTE`, `SEMITONES_PER_OCTAVE`
  - Envelope: `time_constant` (one-pole smoothing coefficient from ms + sample rate)
  - Waveform: `poly_blep` (anti-aliasing correction), `angular_frequency` (biquad filter design)
  - Panning: `constant_power_pan` (sin/cos law), `equal_power_crossfade`
  - Utility: `sanitize_sample` (NaN/Inf → 0.0)
- 24 tests for dsp module
- 21 DSP criterion benchmarks (scalar + batch-4096)
- ROADMAP.md

### Performance

- dB conversions use `ln`/`exp` with precomputed constants instead of `log10`/`powf` — 42-62% faster
- MIDI-to-frequency uses `exp2` instead of `powf(2.0, x)`
- Pan/crossfade use single `sin_cos()` call instead of separate `sin()` + `cos()`

### Changed

- Benchmark script outputs both CSV history and 3-point tracking Markdown table
- 50 criterion benchmarks total (was 29), 242 tests

## [0.22.3] - 2026-03-22

### Performance

- Tokenizer rewritten to byte-level iteration: 43-62% faster expression evaluation
- Unit lookup indexed with HashMaps for O(1) symbol/name resolution: 94-98% faster lookups
- Registry creation pre-allocates HashMap capacity for 100+ units
- CalculationHistory switched from Vec to VecDeque for O(1) front eviction
- Function dispatch consolidated: arity check and dispatch in single match

### Added

- IEC binary data size units: KiB, MiB, GiB, TiB, PiB (powers of 1024)
- SI decimal data sizes corrected: kB, MB, GB, TB, PB now use powers of 1000
- Cross-conversion between SI and IEC (e.g. 1 GB = 0.931 GiB)
- 29 criterion benchmarks, 218 tests (all features), 99.4% line coverage
- CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md
- codecov.yml with 90% project target
- Example: examples/basic.rs
- CI: deny, MSRV, coverage, doc, benchmark, multi-platform test jobs
- Release workflow with crates.io publish and version verification

### Changed

- License aligned to AGPL-3.0-only across Cargo.toml, LICENSE, README
- Cargo.toml: added documentation, exclude fields
- deny.toml: added version fields, Unicode-DFS-2016
- Makefile: added coverage, test-all, doc with -D warnings
- CI: 8-job pipeline (was 4), multi-platform testing
- Release: library publish workflow (was binary packaging)
- .gitignore: comprehensive (was 6 lines)

### Fixed

- Bench-history script: handles criterion's wrapped benchmark name format

## [0.1.0] - 2026-03-22

### Changed — Flatten to shared math crate

- Refactored from multi-crate workspace to single flat library crate
- Extracted GUI and binary to [abacus](https://github.com/MacCracken/abacus)
- Feature-gated AI module behind `ai` feature flag
- Added rustls-tls to reqwest
- Removed binary deps (clap, anyhow, tracing-subscriber) — library only

### Modules

- `core` — Value types (Integer, Float, Fraction, Complex, Text), Unit, UnitCategory (14 categories), Currency
- `eval` — Tokenizer, recursive descent parser, evaluator with 28+ functions, variables, scientific notation, percentage shorthand
- `units` — Unit registry with 95+ built-in units across 14 categories, conversion engine
- `ai` — Natural language math parsing, calculation history (feature-gated)

[2.1.0]: https://github.com/MacCracken/abaco/compare/2.0.0...2.1.0
[0.22.4]: https://github.com/MacCracken/abaco/compare/0.22.3...0.22.4
[0.22.3]: https://github.com/MacCracken/abaco/compare/0.1.0...0.22.3
[0.1.0]: https://github.com/MacCracken/abaco/releases/tag/0.1.0
