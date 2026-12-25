# Abaco — Math Engine

> Italian / Spanish: *abacus*

**Abaco** is the math engine for the AGNOS ecosystem. Expression
evaluation, unit conversion, DSP primitives, number theory, and
natural-language parsing — all headless, all in [Cyrius][cyrius].

Abaco is a **backend**. Frontends (desktop calculator, CLI, REPL,
MCP bridges) live in other projects and consume abaco. If you want a
math engine you can wrap any way you like, this is it.

[cyrius]: https://github.com/MacCracken/cyrius

## Modules

| Module | What it does |
|--------|--------------|
| [`core`](src/core.cyr)     | `Value` (Integer / Float / Fraction / Complex / Text), `Unit`, `UnitCategory` (19 categories), `Currency`, `ConversionResult` |
| [`ntheory`](src/ntheory.cyr) | `is_prime` (deterministic Miller–Rabin), `next_prime` / `prev_prime`, `factor` / `totient` (Pollard–Brent rho past trial division), `mod_pow`, `mod_inverse`, `crt`, `jacobi`, `isqrt` / `iroot` / `is_perfect_power`, `mobius`, `num_divisors`, `sum_divisors`, `carmichael`, `primitive_root`, `abaco_binomial` and `abaco_perm` (exact whenever the result fits in i64) |
| [`dsp`](src/dsp.cyr)       | dB ↔ amplitude, MIDI ↔ frequency, envelope time constants, PolyBLEP, panning, crossfade, Hann / Hamming / Blackman / Kaiser / Nuttall / Blackman–Harris / flat-top / Bartlett / Tukey / Gaussian windows (symmetric, and periodic / DFT-even for STFT) with coherent gain, ENBW and scalloping loss, RBJ biquads (design, response, TDF-II processing), radix-2 FFT (complex and real, inverse, STFT frame, magnitude / power spectra), cubic / sinc interpolation, chromagram helpers, SIMD batch ops, samples ↔ ms, BPM ↔ Hz |
| [`eval`](src/eval.cyr)     | Tokenizer + operator-precedence parser, 70 functions (those of real numbers correctly rounded, the same bits on every target), comparison, logic and bitwise operators, variables, implicit multiplication, `%` operator, scientific notation, integers in base 16, 8 and 2, `eval_partial` for live-as-you-type feedback, `eval_exact` for the exact value rounded once, and where in the text an error is |
| [`real`](src/real.cyr)     | Internal: exact rationals and proven bounds under `eval_exact` |
| [`units`](src/units.cyr)   | Built-in units in 19 categories with factors exact to the definition (NIST SP 811), O(1) hashmap lookup, reciprocal units (L/100km), pitch (semitones / cents / octaves), BPM via frequency |
| [`ai`](src/ai.cyr)         | Natural-language parsing (`"convert 5 km to miles"`, `"what is 15% of 230"`), bounded calculation history with JSON save/load, currency cache + a live rates fetch: plaintext from a loopback server, or HTTPS when built with `-D ABACO_TLS` (opt-in, see below) |

## Quick start

Requires the Cyrius toolchain pinned in `cyrius.cyml` (`[package].cyrius`).

```bash
# Vendor the pinned stdlib into lib/ (a gitignored build artifact)
cyrius deps

# Build the smoke binary
cyrius build src/main.cyr build/abaco

# Regenerate the consumer bundle dist/abaco.cyr
cyrius distlib

# Run the demo
cyrius run programs/basic.cyr

# Run tests (auto-discovers tests/*.tcyr)
cyrius test

# Run benchmarks
cyrius bench benches/bench.bcyr

# Run all fuzz harnesses
./fuzz/run.sh 10000
```

## Consuming abaco from your own Cyrius project

```
# your-project/cyrius.cyml
[deps]
stdlib = ["string", "fmt", "alloc", "vec", "str", "syscalls", "tagged",
          "hashmap", "fnptr", "math", "ganita", "io", "net", "http", "bayan"]

[deps.abaco]
git = "https://github.com/MacCracken/abaco.git"
tag = "2.11.0"
modules = ["dist/abaco.cyr"]   # self-contained library bundle
```

`cyrius deps` vendors the bundle and reads `dist/abaco.deps` beside it — the
stdlib modules the bundle needs — and vendors those too, so from 2.4.11 the
`[deps] stdlib` line above is optional (repeating it is harmless: each module
is vendored once). Keep it for a tag before 2.4.11, or if you include
`dist/abaco.cyr` without `cyrius deps`. There is nothing to `include` from
abaco's `src/`. The bundle needs Cyrius ≥ 6.7.21 (also with
`-D ABACO_TLS`, below). Then call the public API directly:

```cyr
fn main() {
    alloc_init();
    var e = Evaluator_new();

    # Evaluate expressions.
    var r = Evaluator_eval(e, "2 + 3 * 4");        # -> 14 (f64 bits)
    var r2 = Evaluator_eval(e, "sqrt(144) + sin(pi/2)");  # -> 13

    # Variables.
    Evaluator_set_variable(e, "x", f64_from(42));
    var r3 = Evaluator_eval(e, "x^2 + 1");         # -> 1765

    # Comparisons and logic give 1 or 0, and only the branch chosen is evaluated.
    var r8 = Evaluator_eval(e, "if(x > 40 && x != 50, x/2, 0)");  # -> 21

    # The exact value of the text, rounded once.
    var r6 = Evaluator_eval_exact(e, "0.1 + 0.2 - 0.3");  # -> 0
    var r7 = Evaluator_eval_exact(e, "sin(pi)");          # -> 0

    # After a failure: the code, the byte it is at, and the name in question.
    Evaluator_eval(e, "2 * foo(1)");
    if (eval_err(e) != ABACO_ERR_NONE) {
        var at = eval_err_at(e);                   # -> 4
        var name = eval_err_name(e);               # -> "foo", or 0
    }

    # Unit conversion.
    var reg = UnitRegistry_new();
    var r4 = UnitRegistry_convert(reg, f64_from(100), "C", "F");  # -> 212
    var r5 = UnitRegistry_convert(reg, f64_from(120), "bpm", "Hz"); # -> 2
    return 0;
}
```

In an expression a `%` before a number, a name or a `(` is the floored modulo, with b's
sign in `a % b`, and at the end or before an operator, a `,` or a `)` it is percent:
`7 % 3` is 1, `50%` is 0.5. A negative b therefore
needs parentheses: `7 % (-3)` is −2, but `7 % -3` is 7 % − 3 = −2.93. `mod(7, -3)` is
the same modulo without that trap. A sign belongs to its operand before `^` and `!`:
`-2^2` is 4, and `-2.5!` is (−2.5)!.

The other operators, from the loosest: `||`, `&&`, `not`, the comparisons `<` `<=` `>` `>=`
`==` `!=`, then `|`, `&`, `<<` `>>`, and then `+ -` and `* / %`. So `x & 1 == 0` tests the
lowest bit, and `not a == b` is `not (a == b)`; but `not(a) + 1` is `not (a + 1)`, as in
Python. A comparison is of two numbers: `1 < x < 3` is an error, and `1 < x && x < 3` is
not. `^` is the power, and `xor(a, b)` the exclusive or. The operators of bits take
integers below 2^53 in size. `0x1F`, `0o17`, `0b1011` and `1_000_000` are numbers.
([The whole table](docs/architecture/005-operator-precedence.md).)

See [`programs/basic.cyr`](programs/basic.cyr) for a runnable end-to-end
example.

### HTTPS currency fetch (opt-in, 2.4.12; Cyrius ≥ 6.7.21)

`CurrencyCache_fetch` over `https://` needs Cyrius's TLS stack, which is large,
so abaco does not pull it in: without the define below an `https://` base URL is
refused with `AI_ERR_TLS`, and a consumer that only does DSP or evaluation links
no TLS code at all. To turn it on:

1. Add `"tls"` to **your** `[deps] stdlib` (abaco's `dist/abaco.deps` never
   lists it).
2. Build every unit that includes the bundle with `-D ABACO_TLS`
   (`cyrius build -D ABACO_TLS …`, also for `test` / `bench`).
3. Call `abaco_tls_init()` **once, on the main thread, before any thread
   fetches** (or uses `lib/tls.cyr` itself). It warms the TLS stack's lazily
   built tables (`tls_init_main()`); a fetch refuses with `AI_ERR_TLS` until
   it has run, and it refuses to run off the main thread (through Cyrius
   6.6.12 the TLS stack broke, or crashed, when its first use happened on two
   threads at once or on a worker first; abaco keeps the rule).

```cyr
fn main() {
    alloc_init();
    abaco_tls_init();                                    # main thread, once
    var c = CurrencyCache_new("https://rates.example.net");
    CurrencyCache_set_ca_file(c, "/etc/myapp/rates-ca.pem");   # optional pin
    if (CurrencyCache_fetch(c) == 0) {
        var r = CurrencyCache_convert(c, f64_from(100), "USD", "EUR");
    }
    return 0;
}
```

- **Native backend only.** The chain must reach a trusted root (the system
  store, or only the file given to `CurrencyCache_set_ca_file`, at most 300
  certificates) and the certificate must name the host — an IPv4 literal
  through an iPAddress entry only, never a DNS name that spells it; all fail
  closed. The libssl backend (`-D CYRIUS_TLS_LIBSSL`, or
  `tls_set_backend(TLS_BACKEND_LIBSSL)` at runtime) is refused: abaco drives
  the native backend only.
- **TLS 1.3 only.** The native client offers TLS 1.3 alone and abaco does not
  pin it to 1.2, so a rates server that speaks only TLS 1.2 is refused with
  `AI_ERR_TLS`.
- **The response** must carry a `Content-Length` matching its body; no
  redirects, no chunked encoding, 64 KB at most, IPv4 only.
- **Time:** 10 s per step (the connect, the handshake, the request, each
  read), and **30 s for the whole fetch**, name lookup included, so a peer
  that keeps every step just under 10 s is cut at 30 s. (The lookup alone
  cannot be cut: lib/net.cyr's resolver takes no deadline and gives up after
  ~32 s at worst.) Both bounds are lib/tls.cyr's own deadline (`tls_set_deadline`)
  on Linux, macOS and Windows; a fetch starts no thread. A fetch still blocks
  its thread for up to that long, so do not fetch on a UI thread.
- **Cost** (x86_64, Cyrius 6.7.9, abaco 2.5.0): listing `tls` grows a
  DSP-only consumer's DCE binary from 95,976 B to ~571 KB even if it never
  fetches (sigil's static tables; ~624 KB with `-D ABACO_TLS` too), adds ~1 s
  to every compile (614 → 1,659 ms), and makes every build print a warning
  from `lib/sigil.cyr`; a consumer that fetches is ~981 KB.
  `abaco_tls_init()` takes ~0.5 s and ~4.5 MB of resident memory once. Each
  fetch keeps ~231 KB of heap (Cyrius's allocator does not free); with a
  300-certificate CA file, ~1 MB the first time through a cache and ~526 KB
  after.

Details and error codes: [`docs/guides/consuming-abaco.md`](docs/guides/consuming-abaco.md)
(the 2.4.12, 2.5.0 and 2.5.1 upgrade notes; 2.5.1 lists the TLS advisories that
Cyrius 6.7.18 fixed).

## Supported functions (70)

**Basic** `sqrt`, `cbrt`, `hypot(x, y)`, `abs`, `exp`, `sign`/`sgn`, `deg`, `rad`, `pow`, `mod(a, b)`, `min`, `max`, `clamp(x, lo, hi)`, `lerp(a, b, t)`, `gcd`, `lcm`, `factorial`, `n!`
**Choice and bits** `if(c, a, b)`, `xor(a, b)`
**Trig** `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`
**Hyperbolic** `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`
**Logs** `log(x)` / `log10` (base 10), `log(x, b)`, `ln`, `log2`
**Special** `gamma`, `lgamma` (ln |Γ|), `erf`, `erfc`
**Rounding** `ceil`, `floor`, `round`, `trunc`, `fract`
**Statistical** `mean` / `avg`, `median`, `stddev` / `stdev` (of a population), `svar`, `sstdev` (of a sample)
**Number theory** `isprime`, `nextprime`, `prevprime`, `totient`, `fibonacci` / `fib`, `binomial` / `choose`, `perm(n, k)`, `modinv`, `modpow`, `jacobi`, `mobius`, `numdiv`, `sigma`, `carmichael`, `isqrt`

`min`, `max`, `gcd`, `lcm`, `svar` and `sstdev` take 2 to 32 numbers, `mean`, `median`
and `stddev` 1 to 32. `x!` is Γ(x + 1) for an x that is no integer: `0.5!` is √π/2.

## Unit categories (19)

Length, Mass, Temperature, Time, Data Size (SI + IEC), Speed, Area,
Volume, Energy, Pressure, Angle, Frequency, Force, Power, Fuel Economy,
Density, Luminosity, Viscosity, Pitch.

Names and aliases match in any case (`Kilometers`, `FEET`), with plurals
(`meters`, `tonnes`) and multi-word aliases (`"square kilometers"`,
`"miles per gallon"`). Symbols match **exactly as written**, because SI and
IEC symbols are case-sensitive: `MW` is megawatt and `mW` milliwatt, and an
unregistered symbol such as `mHz` or `Mb` is unknown rather than a near miss.
Non-SI abbreviations (`mi`, `lb`, `gal`, `MPH`) match in any case, and common
lowercase spellings (`hz`, `ml`, `kw`, `c`, `f`) are accepted. Reciprocal
units (L/100km). Tempo (BPM) routes through frequency so `120 bpm -> 2 Hz`
works.

## Ecosystem

Abaco sits at the base of a stack:

- **abacus** — desktop calculator / CLI / REPL GUI (rebuilding; consumes abaco)
- **hisab** — physics + symbolic algebra + high math (*sibling* library, distinct
  domain — not a consumer)
- **dhvani** — audio DSP pipelines (consumes `abaco::dsp`)
- **abaco** — math primitives (this repo)
- **cyrius** — language + stdlib

Abaco does not bundle a GUI, a CLI, or an MCP server. Those live in
consumer projects and call into abaco. This keeps the engine
headless, stable, and reusable.

## Status

- **v2.0.0** — Rust → Cyrius port complete (breaking: not a Rust crate anymore)
- 13 test suites, 5 fuzz harnesses (eval, ntheory, units, ai, dsp) and a benchmark
  CSV trail (`bench-history.csv`). Current counts, version, binary size and
  consumers are in [`docs/development/state.md`](docs/development/state.md).

Planned work lives in [`docs/development/roadmap.md`](docs/development/roadmap.md).

## License

GPL-3.0-only. See [LICENSE](LICENSE).
