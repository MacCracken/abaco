# Abaco — State Snapshot

> Volatile state, refreshed every release. Durable rules live in
> [`../../CLAUDE.md`](../../CLAUDE.md); forward plan in [`roadmap.md`](roadmap.md);
> per-tag history in [`../../CHANGELOG.md`](../../CHANGELOG.md).

**Last updated:** 2026-12-24 (2.11.0 — **literals and operators in expressions**: integers in base 16, 8 and 2, `_` between digits, the six comparisons, `&&` / `||` / `not` / `if(c, a, b)`, and `&` / `|` / `<<` / `>>` / `xor(a, b)` on integers below 2^53, in both evaluators, 70 names in all. One loop reads the operators of two sides ([table](../architecture/005-operator-precedence.md), [ADR 0007](../adr/0007-comparison-logic-and-bits.md)), and `fuzz_eval` holds it to a second parser. No function of the library added; `parse_term`, a part of the parser, is gone. Suite 8845 → **18683**)

**Previous:** 2026-12-24 (2.10.0 — **functions in expressions**: Γ, ln Γ, erf, erfc, `cbrt`, `hypot`, `clamp`, `lerp`, `mod`, `perm`, `svar`, `sstdev`, `log(x, b)`, `min` / `max` / `gcd` / `lcm` of 2 to 32 numbers and x! = Γ(x + 1) for any x, in both evaluators, 68 names in all. Those of real numbers are the nearest f64 with the same bits on every target, and `stddev` now is too; Γ and erf come from `src/real.cyr` instead of a ganita port ([ADR 0006](../adr/0006-special-functions.md)). `abaco_perm` is new in the library. Suite 7088 → **8845**)

**Previous:** 2026-12-24 (2.9.1 — **the P(-1) audit** of the whole project ([report](../audit/2026-12-24-audit.md)), the FFT of 2.8.0 included. `Evaluator_eval_exact` no longer gives a wrong value for numbers far outside the f64 range, and stops after a fixed amount of work; unit conversions are rounded once; refused memory and null texts are errors in every module; everyday expressions take 25–41 % fewer instructions and `is_prime` about half as many over all composites. No API added or removed but `UERR_NOMEM`. Suite 5189 → **7088**, `fuzz_dsp` new)

**Previous:** 2026-12-23 (2.9.0 — **correctly rounded functions, exact evaluation, error places**, on **Cyrius 6.7.24**. `Evaluator_eval_exact` rounds the exact value of a whole expression once, over the new internal module `src/real.cyr` ([ADR 0005](../adr/0005-exact-evaluation.md)); the evaluator's functions of real numbers are the nearest f64, with the same bits on x86_64 and aarch64; `eval_err_at` / `eval_err_name` say where and about what; refused allocations are `ABACO_ERR_NOMEM` instead of a crash. The five issues in [`issues/`](issues/) are closed. [Review](../audit/2026-12-23-exact-evaluation-audit.md): 1 medium and 4 low, all fixed. Suite 2723 → **5189**)

**Previous:** 2026-10-31 (2.8.0 — **the FFT**: radix-2 `fft` / `ifft` in place on split arrays with a caller-owned twiddle table (`fft_twiddles`, one table for every size up to it), `rfft` / `irfft` through the half-length transform, `stft_frame`, `magnitude_spectrum`, `power_spectrum` (SIMD) and `bin_frequency`. The butterflies of stages h ≥ 8 run through the `f64v_*` wrappers, bit-identical to scalar; 0.17–0.30 u·log₂ n against O(n²) long-double DFTs up to 16,384. The P(-1) review of the 2.7.0 changes ([report](../audit/2026-10-31-dsp-audit.md)) found 3 low and 6 info issues: `stddev` read 16 bytes below its buffer on a trailing Inf / NaN, `biquad_design` returned unstable sections as Ok at extremes (now Err), the window metrics overflowed at extreme scales (now scaled exactly), and coefficients near fs/2 were up to 77,269 ulp off (now ~2.4). Suite 2633 → **2723**)

**Previous:** 2026-10-31 (2.7.0 — **DSP**: six more windows (Nuttall, Blackman–Harris, flat-top, Bartlett, Tukey(α), Gaussian(σ)), each symmetric and periodic, bit-exact symmetric and within 1.54 ulp of the peak against 45-digit references; window metrics (coherent gain, ENBW, scalloping loss); RBJ biquads, `biquad_design` (nine kinds, `Ok` / `Err`), `biquad_response` expanded about DC or Nyquist (p99 5.5 ulp where the direct form gives 250,098) and `biquad_process` in TDF-II with caller-owned state. The P(-1) review of the 2.6.0 changes ([report](../audit/2026-10-31-fix-audit.md)) found 3 issues, all fixed: `mean`'s overflow path is correctly rounded (619 of 10,000 overflowing means were wrong), `stddev` is within 1 ulp (was up to 89), and a malformed call past the argument cap is `ABACO_ERR_PARSE`. Suite 2435 → **2633**)

**Previous:** 2026-10-31 (2.6.0 — **number theory**: `mod_inverse`, `crt`, `jacobi`, `isqrt` / `iroot` / `is_perfect_power`, `mobius`, `num_divisors`, `sum_divisors`, `carmichael` and `primitive_root`, exact for every i64, with eight evaluator names (`modinv`, `modpow`, `jacobi`, `mobius`, `numdiv`, `sigma`, `carmichael`, `isqrt`). The P(-1) review of everything since the 2.4.9 audit ([report](../audit/2026-10-31-audit.md)) found 8 issues, all fixed: `mean` is now correctly rounded in every case (292 of 20,000 random means were wrong, some returning 0), `stddev` uses the corrected two-pass sum, the HTTPS deadline counts the name lookup, 33+ arguments is `ABACO_ERR_ARITY`, `sinc_kernel`'s envelope, the absolute-zero margin. Suite 2308 → **2435**)

**Previous:** 2026-10-31 (2.5.2 — **`factor` and `totient` by Pollard–Brent rho** past trial division to 8191: `factor(2147483647 · 2147483629)` 2,061 ms → ~1 ms, any i64 in a few ms at most, results unchanged and the existing ntheory bench rows within 2 % of 2.5.1. The evaluator's `totient` drops its 10¹² cap (`ABACO_TOTIENT_MAX` removed). Checked against an independent factoriser over 814 numbers on x86_64 and aarch64; `fuzz_ntheory` builds n from known primes. Suite 2291 → **2308**)

**Previous:** 2026-10-31 (2.5.1 — **Cyrius 6.7.9 → 6.7.18**, stdlib re-vendored (bayan 1.5.13 → **1.11.1**, ganita 1.2.15 unchanged; sigil 3.13.15 for TLS builds); `cyrius.lock` 33 → 41 files (`slice` and seven `unicode/` files, through bayan). **abaco's source is unchanged**: the bundle differs from 2.5.0 only in its version header, and a 97,944-record differential is identical on both pins. Through bayan: from **6.7.13** it includes ~318 KB of Unicode tables in every binary (a DSP + evaluator program 164,864 → 510,096 B; the smoke binary 83,704 → 425,152 B), and from **6.7.18** a rates body listing a currency twice is `AI_ERR_CURRENCY` (bayan refuses duplicate JSON keys). `benches/bench.bcyr` returns its builtins' values (6.7.17 refuses a discarded one). Suite 2288 → **2291**)

**Previous:** 2026-10-31 (2.5.0 — **Cyrius 6.6.20 → 6.7.9**, stdlib re-vendored (bayan 1.5.13, ganita 1.2.15; sigil 3.13.11 for TLS builds); a 97,944-record differential is identical on both pins and between 2.4.13 and 2.5.0. **Five workarounds removed** now that the stdlib covers them: `tan` is ganita's `f64_tan` (bit-identical), and over HTTPS the deadline is lib/tls.cyr's `tls_set_deadline` (no watchdog thread; it now holds on macOS and Windows too), the IP-literal SAN check is lib/tls.cyr's, the warm-up is `tls_init_main()`, and `TCP_NODELAY` is `sock_set_nodelay` on every target. No result or error code changed; a consumer's pin must be **≥ 6.6.13** for the bundle and **≥ 6.7.9** with `-D ABACO_TLS`. `parse_number` kept over `f64_parse_n` (bit-identical, ~1.4× faster on short literals). Suite 2325 → **2288** (the removed code's tests went with it). `dist/abaco.cyr` **not** byte-identical to 2.4.13)

**Previous:** 2026-10-31 (2.4.13 — **Cyrius 6.6.12 → 6.6.20**, stdlib re-vendored (bayan 1.5.12, ganita 1.2.14; sigil 3.13.10 for TLS builds). ganita moves **eight evaluator functions** (`asin`, `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`, `atan2`): a 97,944-record differential found 9,163 differing results, all in those eight, worst error 99,566,017 ulp → ≤ 1.81 ulp, and `atan2` now C99 on signed zeros. `dist/abaco.deps` **15 → 12** compile-verified leaves and the bundle carries a `# Requires` block (6.6.18). Over HTTPS a misplaced ChangeCipherSpec is `AI_ERR_TLS` at once (6.6.13). Fixed: a refused allocation in the currency parser took SIGSEGV; a TLS test helper could pass a failing stall case. Suite 2300 → **2325**. `dist/abaco.cyr` **not** byte-identical to 2.4.12)

**Previous:** 2026-10-01 (2.4.12 — **HTTPS currency fetch, opt-in** behind `-D ABACO_TLS` (consumers add `tls` themselves; a build without the define compiles no TLS code and `dist/abaco.deps` is unchanged). Native backend only, chain + host verified fail closed, IPv4 literals against iPAddress SANs only, TLS 1.3, strict `Content-Length` framing, 30 s per fetch (a watchdog thread on Linux), `abaco_tls_init()` required on the main thread first. New `AI_ERR_TLS` (5): an `https://` URL without the define is now `AI_ERR_TLS`, was `AI_ERR_HTTP`. Two more cyrius TLS issues filed. Suite 2062 → **2300** in 9 files. `dist/abaco.cyr` **not** byte-identical to 2.4.11)

**Previous:** 2026-09-30 (2.4.11 — **every literal is correctly rounded**, at any length: a certified double-double estimate falls back to an exact comparison against the midpoint (Clinger / Gay) when it cannot decide. 0 wrong of ~242,000 literals and 400,000+ more from two reviewers' generators; 2.4.10 got ~25% of adversarial midpoints wrong by 1 ulp. **Periodic (DFT-even) windows** for FFT / STFT. **`dist/abaco.deps` committed** (15 leaves, test-only modules out of `[deps].stdlib`), CI and release on `distlib --check`. The test and fuzz files are lint-clean and CI lints them. Suite 1801 → **2062**. `dist/abaco.cyr` **not** byte-identical to 2.4.10)

**Previous:** 2026-09-30 (2.4.10 — the abaco-side roadmap items. A wrong argument count is now **`ABACO_ERR_ARITY`** (was `UNKNOWN_FN`), and builtins dispatch on an id from one name lookup instead of a `streq` chain. Accuracy: `tan` is an fdlibm port (≤ 1 ulp; `sin/cos` was up to 2), `n!` is exact to 170, `mean` is correctly rounded and `stddev` cannot overflow, literals round once (subnormals and 19-36 digits), and the windows are bit-exact symmetric. Units: `short_ton` / `long_ton`; below absolute zero is `UERR_CONVERT`. CI gains an **aarch64 (qemu) lane**. Suite 1704 → **1801**. `dist/abaco.cyr` **not** byte-identical to 2.4.9 — consumers re-vendor; one new error code)

**Previous:** 2026-09-30 (2.4.9 — the two items 2.4.8 filed (the `sqrt` bench-row collision; `binomial` past ganita's limit, now `abaco_binomial`, exact whenever the result fits) and a **project-wide audit**: 170 findings, 166 confirmed, 131 fixed in code, 22 in docs, 11 deferred, plus 14 from a final review of the finished diff, all fixed ([report](../audit/2026-09-30-audit.md)). The worst: **`batch_*` wrote past `dst` for odd `n`**; **units case-folded symbols** (`MW` read as milliwatt through `nl_parse`) and used 6-digit factors; **`factor` / `totient` / `next_prime` never returned near 2^63**; the evaluator skipped unknown bytes, accepted `1.2.3`, truncated fractions and leaked 16-33 KB per evaluation. Gates that could not fail were rewritten and run against 2.4.8. Suite 938 → **1704**, green on x86_64 and aarch64 (qemu). `dist/abaco.cyr` **not** byte-identical to 2.4.8 — consumers re-vendor; dhvani fixes two `time_constant` call sites first)

**Previous:** 2026-09-30 (2.4.8 — the two bugs 2.4.7 filed, fixed. **`DSP_C0_FREQ` encoded 16.703125 Hz**, not 16.3516 Hz, so every pitch class and octave ran 0.368 semitone flat and a tone ~0.13 semitone flat of a note (435 Hz for A4) read as the note below — present since the Cyrius port; now the correctly rounded 440 / 2^(57/12). And `binomial` passed ganita's -1 sentinel through as a value while `lcm` wrapped past i64, both with no error; both now `ABACO_ERR_MATH`. Suite 909 → **938**. `dist/abaco.cyr` **not** byte-identical to 2.4.7 — consumers re-vendor)

**Previous:** 2026-09-30 (2.4.7 — Cyrius 6.6.12, stdlib re-vendored (bayan 1.5.9, ganita 1.2.9), `cyrius.cyml` reduced to data, `cyrius.lock` introduced. Not source-neutral: **6.6.8 made `f64_to` saturate** (NaN → 0, ≥ 2^63 → `i64_MAX`) where x86 had answered `i64_MIN`, and the evaluator used that `i64_MIN` as its integer-domain check — on the new pin `nextprime(1e300)` never returned, `lcm(-1e300, 1e300)` took SIGFPE and `(-1)^(2^63)` answered -1. One checked conversion (`abaco_f64_to_i64`) closes it under either convention; `gcd` / `lcm` / `binomial` gained a domain check; the currency cache's loopback exception stopped being a prefix match, which 6.6.9's working `http_get` had made live. Suite 827 → **909**. `dist/abaco.cyr` **not** byte-identical to 2.4.6)

**Previous:** 2026-09-11 (2.4.6 — Cyrius 6.6.2 and the `Result` value form; `[lib.abaco]` → flat `[lib]`, so a bare `cyrius distlib` writes `dist/abaco.cyr`. Suite 813 → 827)

**Previous:** 2026-08-22 (2.4.5 — CI-only. **2.4.4's security-scan hardening broke CI on the clean path**: `grep` exits 1 when it finds nothing, and splitting the `grep | awk` pipeline made the assignment inherit that status, which `bash -e` treats as fatal — so the step died at the first pattern with no output at all. Fixed with a `|| rc=$?` list, along with the same latent hazard on the Test step, which fires on the *failure* path and would have swallowed 2.4.4's new failure-count reporting. Every runnable `ci.yml` step is now verified under `/usr/bin/bash -e` against the real tree; all 12 pass. No source change — `dist/abaco.cyr` byte-identical to 2.4.4 bar the version header)

## Versions

| What | Value |
|------|-------|
| abaco | **2.11.0** |
| Cyrius toolchain pin | **6.7.24** |
| License | GPL-3.0-only |

## Stdlib (6.2.x batching — unchanged through 6.7.24)

The 6.2.x stdlib re-batched several modules; abaco's `[deps].stdlib` list
adjusted accordingly at 2.2.5, and no toolchain since has re-batched: every
declared module still exists and the bundles only grow internally (18 declared
through 2.4.10; 15 since 2.4.11, which moved `assert`, `bench` and `args` into
the test, bench and fuzz files that use them). At 6.6.12
against 6.6.2 no public symbol left any of them; bayan 1.5.5 → 1.5.9 and ganita
1.2.4 → 1.2.9, and `chrono` and `alloc_cx` join the vendored set transitively.
At 6.6.20 (2.4.13): bayan 1.5.12, ganita 1.2.14, and `poison` joins
transitively (included by `alloc` only under `CYRIUS_POISON`). At 6.7.9 (2.5.0):
bayan 1.5.13 (TOML only), ganita 1.2.15 (version stamp only), the same 33 files;
`math` gains `f64_parse_n` and `net` `sock_set_nodelay`. At 6.7.18 (2.5.1):
bayan **1.11.1** (from 1.9.0, Cyrius 6.7.13, one bundle with base64, CSV, u128,
bigint, TOML, CYML, YAML, JSON, PDF and Markdown, including seven
`lib/unicode/` files — ~318 KB of tables no DCE removes; from 1.11.1 a
duplicate JSON key is refused), ganita 1.2.15 unchanged, and `slice` plus the
`unicode/` files join transitively. At 6.7.24 (2.9.0): bayan 1.11.7, which no
longer includes the Unicode tables, and ganita's correctly rounded
`ganita_f64_*_cr` (from 6.7.19), which the evaluator calls. The 38 vendored files
are pinned in `cyrius.lock` (41 at 2.5.1–2.8.0, 33 at 2.4.13–2.5.0, 32 at 2.4.11–2.4.12, 36 through 2.4.10).
Since 6.6.18 `[deps].stdlib` no longer feeds the published sidecar: distlib
derives `dist/abaco.deps` from what the bundle needs to compile. As of 2.3.0 abaco calls the **canonical `bayan_*` API
directly**, not the deprecated back-compat aliases:

| Was (6.0.x) | Now (6.2.x) | Canonical symbols abaco uses |
|-------------|-------------|------------------------------|
| `json`, `u128` | `bayan` (batched bundle) | `bayan_json_{parse,key,value}`, `bayan_u64_{mulmod,powmod}` |
| extended `math` | `ganita` (math bundle) | `ganita_f64_{exp,ln,log2,log10,pow,sin,cos,tan,asin,acos,atan,atan2,tanh}_cr` (2.9.0), `ganita_f64_hypot_cr` and `ganita_f64_cbrt` (2.10.0), plain `f64_{a,}sinh/cosh` and `f64_atanh` for results that need no rounding, `fibonacci` |
| `math` (slim) | `math` | basics: `f64_sin/cos/sqrt/log`, constants, aarch64 polyfills (`f64_pow` lives in `ganita`, not here) |

**Toolchain semantics abaco depends on** (the first four pinned by tests; the network one is not exercised):

- `f64_le` / `f64_ge` / `f64_trunc` are compiler builtins (reserved names)
  from 6.6.13, like `f64_lt` / `f64_gt` / `f64_eq`; through 6.6.12 they were
  `lib/math.cyr` calls.
- `f64_round` is a reserved builtin (6.5.x) that ties to **even**; abaco's
  ties-away-from-zero rounding is `f64_round_half_away`. Call arity is enforced.
- `f64_to` saturates out of range from 6.6.8 (NaN → 0, ≥ 2^63 → `i64_MAX`,
  < -2^63 → `i64_MIN`); x86 answered `i64_MIN` for all of them before, aarch64
  always saturated. abaco never relies on either: user-controlled values go
  through `abaco_f64_to_i64`.
- `f64_neg` is a sign-bit flip from 6.6.8 (x86 computed `0 - x`), so `-0` in an
  expression is negative zero.
- x86 `f64_sin` / `f64_cos` are fdlibm ports within 1 ulp from 6.6.9, not x87
  `fsin` / `fcos` (which returned |x| ≥ 2^63 unchanged).
- `http_get` resolves names and connects from 6.6.9 (before, it reached no host);
  it has no TLS. Since 2.4.12 abaco's `https://` path is its own, over
  `lib/tls.cyr`, only with `-D ABACO_TLS`. At 6.6.12 that native client had no
  deadline and let an IP literal match a dNSName, so abaco adds both (cyrius
  issues 2026-10-01-tls-*). 6.6.13 shipped both upstream (`tls_set_deadline`,
  iPAddress-only IP literals) and refuses a misplaced ChangeCipherSpec
  (`TLS_ERR_PROTOCOL`), which abaco reports as `AI_ERR_TLS`. From 2.5.0 abaco
  uses both (its watchdog and IP check are gone), warms through
  `tls_init_main()` and sets `TCP_NODELAY` with `sock_set_nodelay` (6.7.9), so
  `-D ABACO_TLS` needs ≥ 6.7.9 (≥ 6.6.13 at 2.4.13, when sigil 3.13.6 removed
  `_xp_init`).
- The evaluator's functions are ganita's `ganita_f64_*_cr`, so the bundle needs
  ≥ 6.7.19 since 2.9.0 (≥ 6.6.13 from 2.5.0, for `f64_tan`). Since 2.9.1 it needs
  ≥ 6.7.21, for `str_builder_add_byte_a`, `str_builder_add_json_cstr_a` and
  `vec_reserve_a`, which report refused memory, and `map_get_key`; every suite passes
  there.
- From 6.7.20 to 6.7.24 DCE refuses to emit some x86_64 programs, an evaluator
  program among them (cyrius issue 2026-12-23): build those with `CYRIUS_DCE=0`.
- `sys_exit` is Linux's thread-only `exit`; a forked test child that may still
  hold a thread ends with `sys_exit_group`, or its status can be another
  thread's (2.4.13).

## Artifacts

| Artifact | Size | Notes |
|----------|------|-------|
| `build/abaco` | ~25 KB | DCE smoke binary (`src/main.cyr`) — x86_64 ELF. **25,256 B** at 2.9.0 to 2.11.0/6.7.24 (bayan's Unicode tables are gone); 429,560 B at 2.8.0/6.7.18 (unchanged from 2.7.0: the smoke entry calls no FFT; 429,384 B at 2.6.0; 425,168 B at 2.5.2; 425,152 B at 2.5.1/6.7.18 — bayan's Unicode tables, ~341 KB of data; 83,704 B at 2.5.0/6.7.9; 83,720 B at 2.4.13/6.6.20; 81,184 B at 2.4.12/6.6.12; 81,048 B at 2.4.11; 81,936 B at 2.4.10; 81,480 B at 2.4.9; 77,000 B at 2.4.8; 76,992 B at 2.4.7; 79,032 B at 2.4.6/6.6.2; 619,576 B at 2.4.4/6.5.35 — 6.6.x DCE drops dead code instead of NOP-filling it) |
| `dist/abaco.cyr` | ~535 KB (~13.4k lines) | Committed consumer bundle, regenerated by a bare `cyrius distlib` (flat `[lib]` since 2.4.6). **2.11.0: 534,514 B / 13,413 lines** (literals and operators); 2.10.0 519,815 B / 13,036 lines (the new functions); 2.9.1 472,930 B / 11,893 lines (the audit); 2.9.0 446,163 B / 11,282 lines (exact evaluation); 2.8.0 348,846 B / 8,529 lines (the FFT); 2.7.0 326,813 B / 7,939 lines (windows, metrics, biquads); 2.6.0 301,816 B / 7,369 lines (the new number theory); 2.5.2 280,073 B / 6,775 lines (Pollard–Brent rho); 2.5.1 (274,744 B / 6,618 lines) was identical to 2.5.0 but for the version header; 2.5.0 (the removed workarounds) was not byte-identical to 2.4.13 (286,298 B / 6,887 lines, opening with a 12-line `# Requires` block, 6.6.18), 2.4.12 (285,301 B / 6,864 lines; the `#ifdef ABACO_TLS` arms ship verbatim) or 2.4.11 (248,432 B / 6,047 lines; 2.4.10: 236,882 B / 5,779 lines) — most of the growth is comments recording what each fix replaced |
| `dist/abaco.deps` | 12 leaves | Committed since 2.4.11: the stdlib modules the bundle needs, which a consumer's `cyrius deps` reads beside it and vendors. Since 2.4.13 (Cyrius 6.6.18) compile-verified: `math string result alloc ganita fmt bayan vec hashmap str io http` (2.4.11–2.4.12: 15, from `[deps].stdlib`, with `syscalls tagged fnptr net` and no `result`); CI fails if `assert` / `bench` / `args` reappear |
| `cyrius.lock` | 39 lines | Committed. Hashes of the 38 vendored stdlib files plus the `cyrius 6.7.24` trailer (41 at 2.5.1–2.8.0; 33 at 2.4.13–2.5.0, `slice` and seven `unicode/` files joining at 2.5.1; 32 at 2.4.11–2.4.12; 36 until 2.4.11 dropped `args`, `args_win`, `assert`, `bench`; `poison` joined at 2.4.13); `cyrius deps --verify` checks `lib/` against it |

## Tests

**18683 asserts, 0 failures** across 13 `.tcyr` files, on x86_64 and on aarch64
(`cyrius test --aarch64`, qemu — a CI lane since 2.4.10):

| Suite | Asserts |
|-------|---------|
| `test_ai` | 975 |
| `test_ccy_tls` | 87 |
| `test_ccy_tls_libssl` | 7 |
| `test_dsp` | 593 |
| `test_eval` | 1676 |
| `test_eval_errors` | 849 |
| `test_eval_exact` | 1568 |
| `test_eval_functions` | 1735 |
| `test_eval_operators` | 9722 |
| `test_integration` | 88 |
| `test_ntheory` | 311 |
| `test_simd` | 30 |
| `test_units` | 1042 |

- Fuzz harnesses: **5** (`fuzz/fuzz_{eval,ntheory,units,ai,dsp}.fcyr`) — clean at 20,000 iters.
  Since 2.4.9 every invariant uses an oracle independent of the code under test,
  and each harness was shown to catch the 2.4.8 code or a targeted mutant
- Benchmarks: 3 (`bench`, `bench_eval`, `bench_units`). ⚠ `bench_units` rows
  swing up to 5× between processes (per-process hash seeding) — compare medians
  over many runs, never one row from one run. `bench-history.csv` rows either side
  of 2.4.7 are not strictly comparable: 6.6.x reworked `lib/bench.cyr`'s statistics.
- fmt / lint: clean across `src/`, `tests/`, `benches/` and `fuzz/`, all in the CI
  gate since 2.4.11; vet: clean

## Library surface

7 modules (bundled into `dist/abaco.cyr` in this order):
`core` → `ntheory` → `dsp` → `real` → `eval` → `units` → `ai`. `src/main.cyr` is the
smoke entry, excluded from the bundle.

## Consumers

Two live bundle consumers (verified by the 2.4.9 audit against their manifests;
through 2.4.8 this table said there were none):

| Consumer | Domain | Status |
|----------|--------|--------|
| dhvani | Audio DSP | **live on 2.8.0** — `[deps.abaco] modules = ["dist/abaco.cyr"]` since its Cyrius port (on abaco 2.3.2). Calls `time_constant`, `amplitude_to_db` / `db_to_amplitude`, `db_gain_factor`, `f64_round_half_away`, … |
| jalwa | Media player | **live on 2.8.0** — declares the bundle and also reaches abaco through dhvani's (graphic EQ → biquad) |
| Abacus | Desktop calculator app | planned — will import `dist/abaco.cyr` (user-confirmed) |

The 2.4.9 audit built both consumers against the 2.4.9 bundle: no new warnings,
undefined or duplicate symbols; dhvani 64 suites / 1714 asserts and jalwa 35 /
1331 unchanged.

**Not a consumer:** hisab is a *sibling* higher-math library (linear algebra,
geometry, calculus, numerical methods) — distinct domain, no abaco dependency.

## In flight

- **2.2.x modernization arc CLOSED** (2.2.1–2.2.4); **2.2.5** tracked the
  Cyrius 6.2.11 toolchain bump + stdlib re-batch. **2.3.0** opened the
  ecosystem-rollout minor and landed the two deferred API cleanups:
  - ✅ Migrated off the deprecated `bayan` back-compat aliases to canonical
    `bayan_*` (`bayan_u64_powmod`, `bayan_json_{parse,key,value}`).
  - ✅ Trimmed the semi-public uncalled helpers `mod_mul`, `reg_alias_exact`,
    `eval_has_more` (the 2.2.4 dead-code audit flag).
- **2.3.1** tracked the **Cyrius 6.3.10 toolchain bump** — pin 6.2.11 → 6.3.10,
  stdlib re-vendored. No re-batch, no source change, no functional change;
  `dist/abaco.cyr` byte-identical to 2.3.0 bar the version header. (6.3.x stdlib
  now ships `lib/tls.cyr` + `tls_native_*` — relevant to the open currency-cache
  TLS item below, but not wired in that patch.)
- **2.3.2** fixes the **DSP dB conversion constants**. `DB_SCALE`
  (20/ln10), `DB_EXP` (ln10/20), and `DB_GAIN_EXP` (ln10/40) had been encoded
  from slightly-wrong f64 bit patterns (shared corrupted mantissa
  `…764D5B4BCDB5`); `DB_SCALE * DB_EXP` = 0.99919, so the
  `amplitude_to_db`/`db_to_amplitude` round trip drifted ~0.081% of |db| and
  blew a 0.01 dB tolerance for |db| ≥ 20. Re-encoded to the correctly-rounded
  values; added `test_db_roundtrip` (|db| up to 60). **`dist/abaco.cyr` is no
  longer byte-identical to 2.3.0/2.3.1** — consumers (dhvani) must re-vendor.
  A Cyrius-port encoding regression, not an f32→f64 issue.
- **2.3.3** tracks the **Cyrius 6.4.66 toolchain bump** — pin
  6.3.10 → 6.4.66, stdlib re-vendored. **No stdlib re-batch** (module list
  unchanged; 6.4.x bundles grew internally only). Also namespaced the `EvalErr`
  error enum `ERR_*` → `ABACO_ERR_*` to clear the new 6.4.x `cyrlint`
  error-enum-namespace advisory (leaf libs must prefix `<LIB>_ERR_*` so flat
  enum constants don't collide with the sakshi base logger / sibling libs).
  Behaviour-neutral (same integer values 0–6); `dist/abaco.cyr` regenerated with
  the new names — **no longer byte-identical to 2.3.2**. Suite green (479
  asserts); fuzz 3/3; fmt/lint/vet clean; DCE build passes; benchmarks
  flat-to-faster vs 6.3.10.
- **2.3.4** tracks the **Cyrius 6.5.20 toolchain bump** — pin
  6.4.66 → 6.5.20, stdlib re-vendored. **No stdlib re-batch**, but unlike 2.3.1
  and 2.3.3 this bump was **not source-neutral** — 6.5.x broke the build twice:
  - **`f64_round` became a compiler builtin** (reserved keyword), so abaco's
    hand-rolled `fn f64_round` in `src/dsp.cyr` no longer parses. The builtin is
    not a drop-in: it ties to **even** (`round(2.5) = 2`), abaco's said ties
    **away from zero** (`round(2.5) = 3`). Renamed to `f64_round_half_away`.
    **This changes `round()` for exact-`.5` inputs** — because the hand-rolled
    body was dead code the intrinsic had been shadowing since 6.2.11, so 2.3.3
    shipped ties-to-even while its own source, tests and `docs/sources.md` all
    described ties-away-from-zero. The rename restores the documented behaviour;
    `test_round_ties_away` now pins both modes so they cannot silently swap
    again.
  - **Call arity is enforced** — a bare `print(cstr)` compiled at 6.4.66 despite
    `lib/io.cyr` declaring `print(msg, len)`; all three fuzz harnesses used the
    1-arg form and now route through a local `_fz_puts(s)` helper.
  - `cyrlint`'s **untracked-deferral gate** (a deferral marker needs a
    `CHANGELOG`/`roadmap`/`docs/`/`issue` reference **on the same line**, or
    `#skip-lint`) was finally acted on. **Not new in 6.5.x** — the 6.3.10 and
    6.4.66 binaries report the same two deferrals against the 2.3.3 tree. It went
    unnoticed because CI matched only `^\s*warn ` lines and because
    `cyrius lint src/*.cyr` lints only the **first** path (extra args are
    silently dropped), so "lint clean" at 2.3.1–2.3.3 meant "`src/ai.cyr` has no
    *warnings*". Both holes are closed: CI now matches `deferral line` too, and
    `CLAUDE.md` documents the per-file loop.

  It also carries six fixes from the **2026-08-13 audit**
  ([`../audit/2026-08-13-audit.md`](../audit/2026-08-13-audit.md)), all
  pre-existing and unrelated to the bump, all reproduced before being fixed:
  - **`tokenize()` wrote past the token array** — `ABACO_MAX_TOKENS` was
    allocated against but never checked. Because the bump allocator places the
    per-number `nend` cells right after the array, the overflow produced
    **silently wrong answers** (a 343-term sum returned 342) well before it
    SIGSEGVed. Both `tokenize` and `implicit_mul` now bound every write.
  - **`eval_pow` had an unbounded O(exponent) loop** — `2^1000000000000000000`
    was ~81 years of work from 20 bytes. Capped at `ABACO_POW_EXACT_MAX` (1024),
    above which the O(1) path returns the identical value; now 2 ms.
  - **`ABACO_MAX_DEPTH` did not bound unary/power recursion** — `----…--1` and
    `2^2^…^1` overflowed the native stack. Both now charge depth.
  - **`totient()` had no domain cap** over an O(√n) loop; capped at 10¹².
  - **`parse_number`'s i64 accumulators wrapped** — a ~19-digit literal went
    NEGATIVE, a ~19-digit fraction wrapped its divisor. Replaced with an exact
    18-digit mantissa plus a decimal exponent, which removes the wrap point,
    improves fractional rounding, and keeps whole numbers bit-exact.
  - **`CalcHistory_from_json` discarded the whole history** if any field held a
    `{` or `}` — object boundaries were found by counting raw braces without
    skipping string contents, so `save_to_file`/`load_from_file` silently lost
    everything. Found by the new `fuzz_ai` harness on its first run. All
    structural JSON scanning is now string-aware.

  Plus: parser limits namespaced (`MAX_TOKENS` collided with stdlib
  `patra.cyr`, and duplicate globals only *warn*); `fuzz_eval` extended to
  actually reach these paths (it hangs against the 2.3.3 evaluator); and a new
  `fuzz/fuzz_ai.fcyr` covering the previously unfuzzed `src/ai.cyr` — the only
  code in the crate that parses data off the network.

  Suite green (547 asserts, was 479); fuzz **4/4** (20,000 iters — `fuzz_ai` is
  new, closing the audit's P-1 gap); fmt/lint/vet clean; DCE build passes
  (395,712 B, ~42 KB larger than 6.4.66); `dist/abaco.cyr` regenerated
  (123,434 B — **not** byte-identical to 2.3.3).

- **2.3.5** is the **fix audit** — a second adversarial pass run
  against 2.3.4's fixes rather than the bugs they replaced
  ([`../audit/2026-08-13-fix-audit.md`](../audit/2026-08-13-fix-audit.md); 74
  findings raised, 39 confirmed). It found that:
  - **Two 2.3.4 fixes introduced new silent wrong answers.** The `eval_pow` cap
    turned `(±Inf)^n` into NaN for n > 1024 (2.3.3 correctly gave ±Inf), and a
    zero significand with a large exponent made `0e400` parse as NaN. Both had
    `eval_err = NONE`, i.e. exactly the failure class 2.3.4 set out to remove.
  - **`eval_pow` is now binary exponentiation** — O(log|exp|), ≤63
    multiplications for any i64 exponent. That removes the DoS *without* a cap,
    propagates Inf/0 per IEEE, and recovers the ~493 ulps the cap was costing
    across `0.5 < |base| < 2`, where its "behaviour-preserving" claim was false.
  - **The H-4 JSON fix was incomplete**: `_jf_get_object` was never made
    string-aware, `_ccy_json_depth_ok` could FALSE ACCEPT via `]` padding, and
    `CalcHistory_load_from_file` wrote one byte past its allocation.
  - **Six regression assertions were decorative** — green with the code they
    guarded deleted. The H-3 depth test's inputs exceeded the token cap so they
    never reached the parser; the key-confusion payload escaped its own
    lookalike; `fuzz_eval` discarded every result and so passed 50,000
    iterations with all token bounds removed; `fuzz_ai`'s CRLF assertion could
    never fire; the MED-7 probe checked 1 key in 26; the deep-nesting block
    asserted nothing. All now verified to fail when their fix is reverted.

  Suite 547 → **631 asserts**; fuzz 4/4 at 20,000 iters; fmt/lint/vet clean;
  DCE build 395,712 B; `dist/abaco.cyr` 129,046 B — **not** byte-identical to
  2.3.4, consumers must re-vendor.

- **2.4.0** **closes both residuals** the fix audit left open, and
  is a minor because one of them is closed by a user-visible cap raise:
  - **Decimal literals are correctly rounded.** `parse_number` scales through an
    error-compensated (double-double) factor and splits the mantissa too — the
    mantissa mattered because 18 digits exceeds f64's exact-integer limit, so
    `f64_from(mant)` alone already cost the last ulp. `1.7976931348623157e308`
    (DBL_MAX) now parses exactly where 2.3.4/2.3.5 returned +Inf. Over a
    5000-literal corpus: **99.74% bit-exact, worst 1 ulp** (2.3.3 averaged
    ~73000 ulp). A Clinger fast path — exact mantissa, |exponent| ≤ 22, one
    provably correct rounding — plus a **cached** exact power-of-ten table makes
    this *faster* than 2.3.5 rather than slower.
  - **`ABACO_MAX_TOKENS` 512 → 1024**, so `parse_power`'s depth guard is
    reachable at last: 257 `^` operators is 515 tokens, which the old cap could
    not express. Verified discriminating — reverting the guard now fails 2
    assertions.

- **2.4.1** pins **Cyrius 6.5.21** and adopts the **tuples abaco
  proposed at 2.4.0**. `_two_product` is `: (f64, f64)`, `_dd_pow10` is
  `: (f64, f64, i64)` (the arity-3 case 6.5.21 added, and the one their
  `crossos/multi_return.tcyr` names), `parse_number` returns `(value, end)` —
  removing an `alloc(8)` per numeric literal — and `tokenize` returns
  `(count, ok)`, retiring the negative-count sentinel.
  ⛔ The proposal's premise was partly **false**, and that was abaco's error: the
  2-value form had shipped at Cyrius v3.7.2 and this crate tested the wrong
  syntax, so 2.4.0's out-parameter workarounds were never needed. **Arity 3**
  (`_dd_pow10`) was the one genuine gap, alongside declared return types and a
  destructure contract.
  ⭐ Implementing it surfaced **three silent miscompiles** in Cyrius's own
  multi-value return, shipped since v3.7.2 with three lines of integer-only
  coverage. One corrupted this crate's exact shape: a `: f64` fn returning a
  tuple lost its FIRST value on x86/PE. `test_two_product_exact` covers it here,
  order-sensitively, rather than assuming the fix.
  Parse accuracy is byte-identical to 2.4.0 — verified, not assumed.

- **2.4.2** pins **Cyrius 6.5.27**. Both issues abaco filed at
  2.4.1 are fixed upstream, and the workaround one of them forced is reverted:
  - **The typed-pointer warning tested the wrong sign** — it gated on `lt > 0`,
    but a positive local type is a width or a float tag while pointer-like is
    stored negative. Inverted in both directions at once. abaco's 5 spurious
    warnings are gone and the fresh-local dance in `_dd_mul_d` / `_mul_pow10` /
    `_div_pow10` is reverted to the natural `e = f64_add(e, …)`.
  - **`<source>` lines shifted +1 per prepended line** — abaco's 18-module
    `[deps].stdlib` made that +17, pointing past EOF on short files. Fixed with
    a `#@srcline` marker; confirmed here.
  - ⚠ **Warnings now fire inside `lib/bayan.cyr`** — the corrected check
    reaches real typed-pointer locals, and assignment does not consult the
    callee's declared return type (`str_new` is `: Str`). Vendored stdlib, not
    abaco's to fix; filed upstream with a repro. Diagnostic only.
    ✅ **Closed at 2.4.3** — and the count recorded here was wrong. A controlled
    rebuild against the 6.5.27 compiler *and* 6.5.27 stdlib produces exactly
    **3**, at `lib/bayan.cyr:1447:77`, `:1451:77`, `:1456:65`, not 7. What closed
    them is bayan 1.5.x re-declaring `_toml_parse_str` /
    `_toml_parse_multiline_q` as `: Str`, **not** the 6.5.28 compiler fix — that
    one addressed pointer-declared callees, and abaco's three were `: i64`.

  Parse accuracy byte-identical to 2.4.1 over the same corpus (13/5000 at 1 ulp),
  so `ganita`'s +146 lines moved nothing abaco relies on.
  ⛔ **Benchmarks: neither the toolchain nor this release moves them.** The run
  read ~30% faster across everything including `registry_creation`; a three-way
  A/B on one idle box (2.4.1 src on 6.5.21 and on 6.5.27, vs 2.4.2 on 6.5.27)
  came out identical within noise, so the delta is machine state. This corrects
  2.4.1's claim that the removed per-literal `alloc(8)` was visible — it is not
  at this granularity. `bench-history.csv` rows either side of this boundary are
  not comparable.

- **2.4.3** pins **Cyrius 6.5.35**, and the bump turned into a
  correctness release because auditing it surfaced two silent wrong answers that
  were abaco's own, not the toolchain's:
  - **`eval_pow` returned `+√2` for `(-2)^0.5`** and `+2` for `(-8)^(1/3)`, with
    `eval_err = NONE`, since 2.2.x. The non-integer branch computes
    `exp2(exp · log2(|base|))` and never restored the sign — and the comment on
    that very line had named the problem and pointed at a "sign correction below"
    that was never written. Now a quiet NaN per IEEE 754-2019 §9.2 / C99
    F.10.4.4, agreeing with `sqrt(-1)`. **NaN, not `ABACO_ERR_MATH`**:
    `ABACO_ERR_MATH` here guards *integer* domains and `eval_pow` holds no
    evaluator handle. The integer path is untouched, sign parity included.
  - **Every non-finite `pow` row returned NaN.** `f64_to` saturates to `i64_MIN`
    for `+∞`, `-∞` and NaN alike, so the round-trip that classifies the exponent
    never succeeds for one and they all fell through to `exp2`, which is NaN for
    every non-finite argument — the same fact behind the 2.3.4 `(±Inf)^n`
    regression, closed then for integer exponents only. The C99 table is now
    answered explicitly in row order. ⚠ Still open: an exponent ≥ 2⁶³ misses the
    `is_int` round-trip though every such f64 is even, so `(-2)^1e300` is NaN
    where C99 wants `+∞`; widening the round-trip is the integer path's business.
  - **`mod_pow` no longer traps.** bayan 1.5.2 fixes `bayan_u64_mulmod` taking
    SIGFPE on ordinary inputs (x86 `DIV` raises `#DE` when the *quotient*
    overflows, not only on a zero divisor). `src/ntheory.cyr` passes straight
    through to it, so `mod_pow(x, y, 0)` and a base ≥ 2⁶³ killed the process at
    2.4.2. `mod_pow` had **no coverage at all**; `test_mod_pow_boundaries` now
    pins it, and is discriminating in the strongest sense — the identical test
    file dies with SIGFPE before printing one assertion against the 6.5.27
    stdlib. ⚠ **The fix rides the consumer's pin, not abaco's tag** —
    `dist/abaco.cyr` bundles no bayan, so a consumer on 6.5.27 is still exposed
    against the 2.4.3 bundle. Consumers must pin ≥ 6.5.35. `is_prime` was never
    at risk (small witnesses, positive pre-reduced `n`), which is why 107 asserts
    and 20,000 fuzz iterations stayed green over a primitive that could trap.
  - ⛔ **Benchmarks: Miller–Rabin is 1.53× slower** — 100,000 `is_prime` calls go
    264.6 ms → 405.8 ms (wall clock, 5 interleaved rounds); `is_prime_small`
    1.600 → 2.454 us, `is_prime_large` 4.089 → 5.967, `next_prime` 1.947 → 2.911.
    The other 74 benchmarks are flat. This is the price of the SIGFPE fix — two
    guards and two `%` reductions per `mulmod`, twice per exponent bit — and it
    is **accepted, not worked around**: hand-rolling a reduced-operand `mulmod`
    would re-introduce in abaco the hazard upstream just removed. A
    `bayan_u64_mulmod_reduced` fast path belongs upstream; `powmod` already
    pre-reduces, so the reduction is redundant on this call path specifically.
    ⚠ Unlike 2.4.2's uniform machine-state swing, this signature is *selective* —
    only the three benchmarks reaching `bayan_u64_powmod` moved. The wall-clock
    row is the trustworthy one: `benches/bench.bcyr` subtracts a per-run timer
    floor (~1.35 us) that is a large fraction of readings this short, and a first
    A/B taken on a loaded box had to be discarded.
  - **Verified unchanged before either fix:** 74 evaluator results bit-for-bit
    identical across both pins — every transcendental, literal parsing including
    `DBL_MAX` and 18-digit mantissas, rounding, number theory, dB/MIDI. That is
    what makes the two `pow` bugs attributable to abaco's logic rather than the
    fold. Zero symbol collisions from bayan's +10,046 lines; no reserved-name
    collision this window; 6.5.28's decimal-literal fix cannot reach abaco, whose
    executable code holds zero bare decimal float literals (every f64 constant is
    a hex bit pattern — the habit the 2.3.2 dB fix established).

- **2.4.4** closes **nine of the ten** follow-ups 2.4.3's audit
  opened. A deliberate cleanup batch rather than the usual one-change-at-a-time
  release; every fix is discrimination-proven with a named, counted revert.
  - ⛔ **CI could not fail on a failing assertion.** `assert_summary()` RETURNS
    `_assert_fail`, and all seven `.tcyr` called it then `return 0;`, throwing
    that value away — so a red suite exited 0 and `ci.yml`, which gates on the
    exit code and otherwise greps only for `passed`, reported success with the
    failure text inside a collapsed `::group::`. Proven on the committed 2.4.3
    tree: one injected failing assertion gives `10 passed, 1 failed` and
    **exit 0**; the same probe on 2.4.4 gives **exit 1**. Fixed at the source in
    all seven files AND backed by an independent second mechanism in CI, which
    now parses the `N failed` count and treats a missing summary line as a
    failure. Compile errors, SIGSEGVs and timeouts always did gate.
  - **`0^(0-1)` returned `+0`.** The zero-base test ran ahead of any sign test
    on the exponent, so every `0^y` answered `+0` with `eval_err = NONE` — while
    an overflowing `2^10000` already returned `+Inf`, so it was internally
    inconsistent too. Now the full C99 F.10.4.4 table, negative-zero sign rows
    included (`(-0)^(0-3)` = `-Inf`, `(-0)^3` = `-0`). Not `ABACO_ERR_DIV_ZERO`
    despite `1/0` raising it: `eval_pow` holds no evaluator handle, per the
    2.4.3 precedent, and the asymmetry is pinned by its own assertion.
  - **Any exponent >= 2^63 answered NaN.** `f64_to` saturates, so the round-trip
    that classifies the exponent failed and 2.4.3's negative-base guard claimed
    them — yet every f64 at or above 2^53 is an even integer. `(0-2)^1e300` is
    `+Inf` again. Closes the gap 2.4.3 filed against itself.
  - **`Value_to_latex` printed the integer part of every float** — `0.25` as
    `0`, `-0.25` as `0` with the sign gone, `+/-Inf` and NaN as the literal
    `-9223372036854775808`, `1e300` as that same token. Zero tests
    and zero call sites, but exported in the bundle. Finite floats now delegate
    to `fmt_float_buf`; non-finite get LaTeX symbols; magnitudes outside
    `[1e-6, 1e16)` go to `m \times 10^{e}`. The COMPLEX branch had the same
    defect plus a sign test reading a TRUNCATED i64, so any imaginary part in
    `(-1, 0)` printed `0 + 0i`. ⭐ The mantissa renormalisation needs both bounds
    display-aware and the arms mutually exclusive — the obvious `[1, 10)` version
    cancels itself and leaves `10.000000 \times 10^{299}`.
  - **A security comment whose mechanism does not exist.** `src/ai.cyr`'s MED-4
    guard called itself a stack-exhaustion guard against a recursive
    `bayan_json_parse`. That parser is a FLAT single-pass scanner in both the
    6.5.27 and 6.5.35 stdlib — five `while` loops, no self-call. The recursive
    one is `_jp_parse_value_a`, which abaco never calls and which has capped
    itself at 128 since before 6.5.27. The guard stays (a flat fiat-rate map
    nested past 8 is not a rates object, and this is the only network-facing
    data in the crate); the rationale is rewritten in all three places it
    appeared. Same failure shape state.md already records at 2.4.1 — a
    load-bearing claim nobody re-checked.
  - **Three release gates were checking nothing:** CI's fmt loop covered
    `src/*.cyr` only, so three files sat dirty across releases (now widened, and
    all three formatted — verified whitespace-only); `release.yml`'s
    `[ -s body.md ]` could not see an unfilled 36-byte CHANGELOG stub (now
    strips headings and blank lines, and FAILS rather than substituting a
    placeholder); and `scripts/version-bump.sh` warned about `SECURITY.md` only
    on a MAJOR bump though that table is minor-granularity — which is why it
    still read `2.3.x` four releases after 2.4.0 — while self-healing the
    consumer tag in `README.md` alone, letting the guide drift.
  - Coverage: `test_pow_zero_base` (15), `test_pow_huge_integer_exponent` (14),
    `test_transcendental_coverage` (23 — the nine ganita transcendentals that
    had none, with anchors AND identities, since neither alone suffices), and
    `test_value_to_latex` (19). Suite 729 -> **813**.
  - ⭐ **An adversarial review of this release's own diff confirmed 16 findings;
    six were real defects, all fixed before tagging.** `pow(+/-0, NaN)` returned
    `+0` instead of NaN (the rewritten zero-base block returns ahead of the
    general NaN rows, and a NaN exponent passed every test inside it); an
    exponent of exactly `-(2^63)` — the one magnitude >= 2^63 that still
    round-trips through i64, so it meets the `i64_MIN` peel — had its parity
    flipped by peeling ONE, so `(0-0.5)^(0-2^63)` answered **-Inf** where C99
    answers `+Inf`; an infinite complex part emitted `\inftyi`, an undefined
    LaTeX control sequence, because TeX scans control words greedily over
    letters; a negative-zero imaginary part printed `+ -0.000000i`; the two
    smallest subnormals printed as `inf` because `f64_pow(10, e)` underflows for
    `e <= -324`; and **three of the six CI security-scan patterns had never
    matched anything**, dying with `Unmatched ( or \(` under grep's default BRE
    with the error swallowed by `2>/dev/null`. The first two are pre-existing;
    the middle three are this release's own; the last has never missed anything
    because `src/` contains only `sys_exit`.
  - ⭐ **Two more defects in this release's first cut, caught earlier in
    self-review.** The `Value_to_latex` rewrite fixed only the FLOAT branch,
    leaving COMPLEX still printing `i64_MIN` for a 1e300 part — the very bug
    being closed, left in half the function. And returning the raw failure count
    as the exit code reintroduces silent-green at EXACTLY 256 failures, an exit
    code being 8 bits; it is collapsed to 1. Also fixed in passing: the TEXT
    branch's `memcpy` was unbounded against its 128-byte buffer, pre-dating this
    release.
  - ⚠ **Not closed:** filing `bayan_u64_mulmod_reduced` upstream, which would
    recover 2.4.3's 1.53x Miller-Rabin regression. Outward-facing; left to the
    maintainer.

- **2.4.5** is **CI-only**, and exists because 2.4.4 broke CI.
  - ⛔ **The 2.4.4 security-scan hardening failed on every clean run.** To
    inspect grep's exit status it split the step's `grep | awk` pipeline into
    `hits=$(grep ...); rc=$?` — but grep exits **1 when it finds nothing**,
    which is the passing case, and GitHub runs every step under `bash -e`, so
    the assignment took that failing status as its own and the shell exited at
    the first pattern. No `FAIL:` line, no `::error::`, not even the closing
    `security scan complete` — just `Process completed with exit code 1`. The
    old form was accidentally safe: its pipeline ended in `awk`, which exits 0
    regardless. Now `rc=0; hits=$(grep ...) || rc=$?`, which `bash -e` exempts.
  - **The same hazard on the Test step**, pre-dating 2.4.4 and firing on the
    mirror case: `cyrius test` exits non-zero for a RED suite, so the step died
    at the assignment before `rc` was captured, before the per-suite `FAIL:`
    line, and before the failure-count gate 2.4.4 added could run. The job still
    went red, but silently. Both paths now verified: green exits 0, and one
    injected failure exits 1 printing BOTH gates.
  - ⭐ **The lesson, and the process change.** 2.4.4 verified the scan's *logic*
    — patterns against fixtures, in an ordinary shell — and never ran the
    *step* under the interpreter GitHub uses. `bash -e` was the entire defect.
    Every runnable step's `run:` block is now extracted from the YAML and
    executed under `/usr/bin/bash -e` against the real tree; all 12 pass. That
    is the check that would have caught this, and it is cheap.
  - `/bench-results.txt` gitignored — the `Bench (non-fatal)` step tees there in
    the repo root, dirtying a local tree and liable to ride a `git add -A`. Same
    class as the `dist/*.deps` sidecar ignored at 2.4.3.

- **2.4.6** pins **Cyrius 6.6.2**: the `Result` value form, and a flat `[lib]`
  so a bare `cyrius distlib` writes `dist/abaco.cyr`.

- **2.4.7** pins **Cyrius 6.6.12** — see CHANGELOG. The bump
  broke the bench build (a `_bench_round` arity clash with `lib/bench.cyr`) and,
  silently, every integer-domain check in the evaluator (6.6.8 `f64_to`
  saturation); both fixed and discrimination-proven. `gcd` / `lcm` / `binomial`
  gained a domain check, and the currency cache's loopback exception is no longer
  a prefix match (6.6.9's working `http_get` made that live). A 17,597-record
  differential corpus shows no other change against 2.4.6 on the 6.6.2 pin.
  `cyrius.cyml` holds data only; its durable rules moved to `CLAUDE.md`.
  Found in passing and **filed, not fixed** (roadmap): `DSP_C0_FREQ` encodes
  16.703125 Hz, so pitch class / octave run 0.368 semitone flat; `binomial`
  leaks ganita's -1 sentinel; `lcm` wraps on overflow.

- **2.4.8** fixes what 2.4.7 filed: the `DSP_C0_FREQ`
  encoding (every pitch class 0.368 semitone flat since the port; all 70 corpus
  pitch rows now match true 12-TET), and `binomial` / `lcm` answering
  out-of-range results as values. ganita's own limit — it refuses C(n, k) above
  `i64_MAX / k` even when the result fits, from C(62, 31) — stays open upstream;
  abaco now reports it as `ABACO_ERR_MATH` instead of -1.
- **2.4.9** closes both 2.4.8 filings — `abaco_binomial` makes
  every representable C(n, k) exact, and `bench-history.sh` refuses duplicate
  row names (`sqrt` → `eval_sqrt`) — and is a project-wide audit: 166 confirmed
  findings, 153 fixed, 11 deferred to the roadmap with reasons, 2 recorded;
  a final 4-agent review of the finished diff then found 14 more (among them a
  `%` hang and a thread-unsafe global arena the fixes had introduced), all fixed.
  Report: [`../audit/2026-09-30-audit.md`](../audit/2026-09-30-audit.md).
- **2.4.10** works the abaco-side roadmap items: `ABACO_ERR_ARITY`
  and id dispatch; `tan`, `n!`, `mean`, `stddev`, literal parsing and the window
  functions made correctly rounded or exact where the audit found them loose;
  US / imperial tons and an absolute-zero floor; an aarch64 (qemu) CI lane. The
  upstream filings (ganita, bayan, cyrius) stay open in their repos.
- **2.4.11** closes the literal-rounding residual (every literal
  correctly rounded, any length), adds periodic (DFT-even) windows, commits the
  `dist/abaco.deps` sidecar, and makes the test tree lint-clean under a widened
  gate. Studied, not shipped: currency TLS (ready behind `-D ABACO_TLS`, see the
  roadmap). Filed upstream: a ganita `tan`, and cyrius TLS findings.
- **2.4.12** ships the HTTPS currency fetch, opt-in behind
  `-D ABACO_TLS`, with guards for each cyrius TLS defect it found (libssl
  refused, main-thread init, a per-fetch deadline, abaco's own iPAddress
  check), and files two more of them.
- **2.4.13** pins **Cyrius 6.6.20**. The source barely changes
  (a null check after `bayan_json_parse`, `_xp_init` gone from
  `abaco_tls_init`); the stdlib does: ganita 1.2.14 moves eight evaluator
  functions — measured by a 97,944-record differential and scored against
  mpmath, every change but 442 tie-level ones an improvement — and 6.6.18's
  compile-verified sidecar drops to 12 leaves. The TLS suite was re-aimed at
  6.6.13's ChangeCipherSpec refusal, and a test helper that could pass a
  failing stall case (`sys_exit` ends one thread) fixed. The 6.6.13–6.6.16
  "drop the workaround" items stayed open on the roadmap until 2.5.0 did them.

- **Still open**: see [`roadmap.md`](roadmap.md). Consumers move onto a
  release on their own schedule; abaco's part is the upgrade notes in
  [`../guides/consuming-abaco.md`](../guides/consuming-abaco.md).
