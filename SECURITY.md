# Security Policy

## Scope

Abaco is the AGNOS math engine (Cyrius). It has no network I/O in
the core compute modules. The `ai` module's `CurrencyCache_fetch` talks to a
configurable rates endpoint over one of two transports: plaintext
`lib/http.cyr::http_get` to a `http://localhost` / `127.0.0.1` server only,
or — from 2.4.12, opt-in — HTTPS through `lib/tls.cyr`'s native backend, compiled
only into a consumer that builds with `-D ABACO_TLS` (and lists `tls` in its own
stdlib). A build without the define links no TLS code and refuses `https://`
with `AI_ERR_TLS`. Consumers that don't call `fetch` never open a socket. The
history save/load pair reads and writes the file path the consumer passes, and
`CurrencyCache_set_ca_file` names a CA bundle the HTTPS fetch reads.

## Attack surface

| Area | Risk | Mitigation |
|------|------|------------|
| Expression parsing | Stack overflow via deep nesting | `eval_depth` bounded at `ABACO_MAX_DEPTH`; **every** recursive path charges depth — parens, call arguments, unary signs and `^` chains (the last two were unbounded before 2.3.4). `not` and the other operators of two sides do not recurse (2.11.0): one loop reads them, in the frame of their parenthesis |
| Expression parsing | Token-array overrun | `tokenize` / `implicit_mul` bound every write against `ABACO_MAX_TOKENS` (1024 as of 2.4.0), returning `ABACO_ERR_PARSE` (unchecked before 2.3.4 — see the 2026-08-13 audit) |
| Expression parsing | Algorithmic-complexity DoS | `eval_pow` uses binary exponentiation (O(log n); an integer power whose result is past ±2^1100 returns ±Inf or 0 at once), `factor` and `totient` trial-divide only to 8191 and split the rest by Pollard–Brent rho (≈ 1 ms for two 31-bit primes, a few ms at most for any i64; through 2.5.1 trial division to √n took 2.1 s there, and the evaluator capped `totient` at 10¹² for it), a literal's decimal exponent saturates at `ABACO_DEC_EXP_MAX` (10^9) and is applied through at most `ABACO_POW10_MAX` (340) scalings, `factorial` at 170, `fibonacci` at 92. `Evaluator_eval_partial` parses at most `1 + ABACO_PARTIAL_TRIES` (5) times (through 2.4.8 it retried once per token, about 88 s on a 1000-token input). `%` scales its divisor in exact steps, so a subnormal divisor terminates (a first 2.4.9 cut looped forever on `1e300 % 5e-324`) |
| Exact evaluation (2.9.0) | Algorithmic-complexity DoS, memory | `Evaluator_eval_exact` works at 128, then 320, then at most 5,680 bits; a rational past 6,800 bits becomes a bounded ball; a literal's digits past the 2,100th become a radius; and the token and depth caps are `Evaluator_eval`'s. Within those, the work is counted: at 2·10^9 units (`_XR_WORK`), about 2 s, the evaluation stops with `ABACO_ERR_UNDECIDED` (2.9.1; through 2.9.0 a text of 1,024 tokens could run for minutes). Its memory is the Evaluator's, kept and reused. Γ's table of Stirling coefficients (2.10.0) is not counted: it is made once per Evaluator and precision, in about 0.2 s at the largest. An Evaluator keeps the memory its heaviest text took: about 100 KB for everyday ones, up to 13 MB with Γ on the last pass, and 53 MB for the `median`, `min` or `max` of 32 fractions of nearly 6,800 bits |
| Refused memory | A crash, or a half-made object | Every allocation is checked (all modules since 2.9.1; the evaluator since 2.9.0): a constructor returns 0, `UnitRegistry_convert` sets `UERR_NOMEM`, `reg_add` returns -1 with nothing registered, and in `ai` the call reports its error and keeps what it held. In an evaluation: `ABACO_ERR_NOMEM`, `Evaluator_new` 0, `Evaluator_set_variable` -1. `tests/test_{eval_errors,units,ai}.tcyr` refuse each allocation in turn |
| Expression parsing | Out-of-range f64 → integer | Every user-controlled conversion goes through `abaco_f64_to_i64`, which refuses NaN, ±Inf and \|x\| ≥ 2^63 — the integer functions then answer `ABACO_ERR_MATH`. Before 2.4.7 the evaluator leaned on x86's old `f64_to` answer; on Cyrius ≥ 6.6.8 (and aarch64 always) `nextprime(1e300)` never returned, and `lcm(-1e300, 1e300)` raised SIGFPE on x86 — as `lcm(-(2^63), 5)` did on every toolchain. aarch64's `sdiv` does not trap, so there the same calls returned a wrong value (-9.22e18) with no error |
| Expression parsing | Integer overflow in numeric literals | `parse_number` uses an exact 18-digit mantissa plus a decimal exponent — no accumulator can wrap. Both exponents are genuinely combined before clamping as of 2.3.5 (2.3.4 still saturated the written exponent separately, preserving the bug its own comment claimed to have removed) |
| History JSON | Structure smuggled through string values | All structural scanning skips string contents via `_jf_skip_string`; keys match only in key position. Before 2.3.4 a `{`, `}` or `]` in any field silently destroyed the whole history on reload |
| Expression parsing | Bytes the grammar does not know | `tokenize` refuses any byte it does not recognise (`ABACO_ERR_PARSE`). Through 2.4.8 it skipped them, so a pasted U+2212 minus or `²` vanished: `−5+3` was 8 and `3²` was 3, with no error. `nl_parse` maps U+2212 to `-` before tokenising |
| Division by zero | Undefined / inf propagation | `/` and `%` by zero set `ABACO_ERR_DIV_ZERO`; a reciprocal unit (L/100km) refuses a zero, negative, non-finite or overflowing amount with `UERR_CONVERT` |
| NaN / Infinity | Silent propagation | **Not trapped.** NaN and ±Inf are ordinary IEEE values: `sqrt(-1)` is NaN and `1e308*10` is +Inf with `ABACO_ERR_NONE`. A consumer that must not show them tests the result bits. In DSP, `sanitize_sample` scrubs a sample when the consumer calls it; nothing calls it implicitly. The integer functions (`isprime`, `totient`, `gcd`, …) refuse NaN, ±Inf and non-integers: `isprime` answers 0, the others set `ABACO_ERR_MATH` |
| Unit lookup | Malformed query | Hashmap-based, constant work per lookup and no heap for a query under 128 bytes; unknown, ambiguous or NULL → `UERR_UNKNOWN`, never panics |
| Unit lookup | Wrong unit from case folding | Symbols match only as written, as SI and IEC define them, and names and aliases in any case. Through 2.4.8 every symbol also matched case-folded, so `MW` read in lowercase was milliwatt (10^9 too small), `mHz` was MHz and `Mb` (megabit) was MB, all with no error |
| AI currency fetch | Plaintext fetch / rate poisoning | `_ccy_validate_url` accepts `https://`, or plaintext only when `localhost` / `127.0.0.1` is the **whole** host (then an optional port, `:` and 1 to 65535, and then `/` or the end). Through 2.4.6 a prefix match let `http://localhost.<domain>` through — inert until Cyrius 6.6.9's `http_get` began connecting. Control bytes are refused anywhere in the URL (audit §4.1). The plaintext `http_get` has a deadline only from Cyrius 6.7.18 (5 s without progress, 30 s per exchange; CYRIUS-2026-0049): on an older pin a stalled local server holds the fetching thread |
| AI currency fetch (HTTPS) | Impersonation / MITM | Native backend only, fail closed: the chain must reach a trusted root (the system store, or only the cache's CA file — one that is unreadable, empty, holds no PEM certificate or more than 300 is `AI_ERR_TLS` before any socket, one in which no certificate parses is `AI_ERR_TLS` once connected; never a fallback) **and** the leaf's subjectAltName must match the host: a DNS name against dNSName entries, an IPv4 literal against iPAddress entries **only** (RFC 9525 §6.4), both checked by lib/tls.cyr. Through 2.4.13 abaco re-read the verified leaf for an IP literal itself (`_ccy_cert_ip_san`), because lib/tls.cyr through Cyrius 6.6.12 also matched an IP literal against a dNSName that spells it, wildcards included (`DNS:127.0.0.1`, `DNS:*.0.0.1`; cyrius issue 2026-10-01-tls-ip-literal-dnsname, fixed in 6.6.13); `tests/test_ccy_tls.tcyr` still pins both refusals. The libssl backend is refused — at build time under `-D CYRIUS_TLS_LIBSSL`, at runtime unless `tls_get_backend()` is native (checked by `abaco_tls_init`, before connecting and again in the connect hook): abaco drives the native backend only, and through Cyrius 6.6.12 the libssl one never checked the host name (cyrius issue 2026-09-30, High). No redirect is followed. TLS 1.3 only: the native client offers 1.2 only when pinned to it, which abaco does not do, so a TLS 1.2-only server is refused. Pin Cyrius ≥ 6.7.18 for HTTPS: through 6.7.17 chain verification ignored nameConstraints, so a name-constrained intermediate could vouch for any host (CYRIUS-2026-0042) |
| AI currency fetch (HTTPS) | Truncated / smuggled response | Through Cyrius 6.6.12 `tls_read` reported any alert, fatal ones included, as end of stream (from 6.6.13 a fatal alert is `TLS_ERR_ALERT`, `AI_ERR_TLS`), so the body is framed by `Content-Length` only: required, `1*DIGIT` and equal when repeated; reading stops once head + `Content-Length` bytes are in, so a body cut short is refused, bytes past it that arrive in the same read are refused, and bytes the server sends later are never read; `Transfer-Encoding`, obs-fold, bare CR / LF and control bytes in the head are refused (`_ccy_http_head`) |
| AI currency fetch (HTTPS) | Stalled fetch (slowloris, on-path stall) | Two bounds: each step — the connect (`net_connect_nb`), the handshake, writing the request, each response read — must finish within 10 s, and the whole fetch within 30 s, so a peer dripping a byte every few seconds is cut at the deadline with `AI_ERR_HTTP`. The TLS steps run under lib/tls.cyr's per-connection deadline (`tls_set_deadline`, Cyrius 6.6.13), which waits for the socket with the time left before every read and write, on Linux, macOS and Windows; a fetch starts no thread. Through 2.4.13 the 30 s bound was a watchdog thread per fetch (Linux only) that shut the socket's read side and swapped it for `/dev/null`, and elsewhere only `SO_RCVTIMEO` / `SO_SNDTIMEO` (10 s per socket operation) applied (cyrius issue 2026-10-01-tls-native-no-deadline). Plaintext ChangeCipherSpec records out of place, which lib/tls.cyr skipped without limit through Cyrius 6.6.12, are `AI_ERR_TLS` at once from 6.6.13. The deadline starts before the name lookup, which counts against it (from 2.6.0; through 2.5.2 it started after, and a resolver sending stray replies stretched a fetch to 38.6 s in a probe). The lookup itself cannot be cut: lib/net.cyr's resolver takes no deadline and gives up after 2 tries of up to 8 replies, 2 s each (~32 s), after which a spent deadline is `AI_ERR_HTTP` |
| AI currency fetch (HTTPS) | Resource exhaustion | Response ≤ 64 KB, request ≤ 2048 B (sized before allocating), at most 32 `tls_read` calls per fetch (through Cyrius 6.6.12 each native read retained ~33 KB on the no-free heap, so 1-byte records could have cost 64 Ki × 33 KB; from 6.6.13 a connection allocates its record buffers once), 10 s per step and 30 s per fetch; every exit closes the TLS ctx and the socket. Retained heap per fetch 230,864 B (2.5.0, Cyrius 6.7.9; the system store is parsed once per process from 6.6.13). A CA file adds its decoded and parsed roots to every fetch, plus, once per cache, a read buffer that grows to ≤ 3× the file and is reused after (measured with a 300-certificate bundle: 1,046,104 B for the first fetch through a cache, 525,856 B for each after). A file of more than 300 certificates (`CCY_TLS_CA_MAX_CERTS`, abaco's own bound; through Cyrius 6.6.12 lib/tls.cyr's `TLS_CA_MAX_ROOTS` refused such a bundle too) is refused before any socket, unparsed |
| AI currency fetch (HTTPS) | Threads racing the TLS stack's first use | `abaco_tls_init()` warms the TLS stack on the main thread through lib/tls.cyr's `tls_init_main()` (it refuses any other thread, and the libssl backend); a fetch refuses with `AI_ERR_TLS` until it has run. Through sigil 3.13.5 (Cyrius 6.6.12) the lazy tables were not race-safe: two concurrent first handshakes broke every later one, and a worker-first handshake crashed the main thread (cyrius issue 2026-09-30-tls-first-use-thread-race). sigil 3.13.6 made each init race-free; abaco keeps the rule. Separately, through sigil 3.13.13 a process that had used more than 63 crypto threads shared crypto lanes, and a forged ChaCha20-Poly1305 record could be accepted (CYRIUS-2026-0040); Cyrius 6.7.18 makes lanes a pool held only while used, and a 65th concurrent operation is refused |
| AI currency fetch | Malicious response body | Every extractor bounds-checks its offsets against the body length. `base` and `rates` are read from the top-level object only (through 2.4.8 a `"base"` inside `"rates"` won); the rates object must be flat; each value is trimmed of JSON whitespace and parsed as one strict literal; a rate must be finite, > 0 and ≤ 10^6. Malformed → `AI_ERR_CURRENCY`, no crash (covered by `fuzz_ai` and explicit tests) |
| AI currency convert | Overflowing cross-rate | `CurrencyCache_convert` refuses a rate or result that is not finite, or a rate that is not > 0, with `AI_ERR_CURRENCY` — including rates installed through `set_rates`, which are not vetted. Through 2.4.8 a 0 rate or a tiny source rate came back as +Inf with `AI_OK` |
| History file | Lost or corrupted history | `save_to_file` writes a temp file and renames it over the target, so a failed save leaves the old file intact. Save and load share one 16 MiB bound. `from_json` checks the whole array before storing any entry, so a malformed file leaves the history unchanged (through 2.4.8 it answered success for non-JSON and kept a prefix on error). The temp file takes the destination's mode at creation only from Cyrius 6.7.18 (CYRIUS-2026-0047); before, a 0600 history was briefly 0644 & ~umask |
| Natural-language parse | Adversarial input | `fuzz_ai.fcyr` runs 20k+ inputs through `nl_parse`, `CalcHistory_*`, `_ccy_load_body` and `_ccy_validate_url`, asserting the MED-7 rate and §4.1 URL invariants directly |
| ntheory primality | Timing side-channel | **Not constant-time.** `mod_pow` (via `bayan_u64_powmod`) branches on exponent bits and Miller–Rabin returns at the first witness that proves a composite. abaco is not for secret-dependent arithmetic |

## Fuzz coverage

- `fuzz/fuzz_eval.fcyr`    — random expression strings (up to 1200 bytes) → `Evaluator_eval` + `Evaluator_eval_partial`, plus targeted adversarial shapes every 4th iteration: long exponent digit-runs, deep unary-sign chains, deep `^` chains, and token-array overruns; and (2.9.0) `Evaluator_eval_exact` on a/b ± c/d against one division of integers and on texts from a grammar, with every error's place inside the text; and (2.10.0) the new functions on any f64 bits, the same from both evaluators, and the identities that tie them together; and (2.11.0) texts of every operator against a second parser in the harness, comparisons and the operators of bits against the machine's own, the part that a condition leaves out, and literals in base 16, 8 and 2 and with separators
- `fuzz/fuzz_ntheory.fcyr` — random i64 → `is_prime`, `factor`, `totient`, `next_prime`; cross-checks `is_prime` against trial division for n < 10⁶; and (2.5.2) n built from 2–4 known primes, most past the trial bound, so `factor` must return exactly those primes and `totient` their product formula
- `fuzz/fuzz_units.fcyr`   — random cstrings → `UnitRegistry_find`, `UnitRegistry_convert`; checks sampled factors to 1 ulp and whole-number conversions bit for bit against the exact definitions, that two spellings of one unit convert as the identity, and that `"<letter>s"` never resolves
- `fuzz/fuzz_ai.fcyr`      — `nl_parse` on random bytes and grammar-shaped phrases; `CalcHistory` ring-buffer bounds and JSON round-trip; `_ccy_load_body` on adversarial rate payloads and deep nesting; `_ccy_validate_url`; and (2.4.12) the HTTPS parsers `_ccy_https_split`, `_ccy_https_request` and `_ccy_http_split`, each against a grammar written out in the harness, in both directions, plus truncation, extra-byte and never-read-past-`len` checks; and `_ccy_pem_cert_count` against placed markers and near-misses, on every prefix. Asserts, with oracles that do not call the code under test, that every cached rate is finite/positive/≤ 10⁶ and every must-drop rate is absent; that `% of` is rewritten exactly when both operands are strict literals; that `_nl_parse_f64` accepts exactly the strict literals, with the evaluator's value; that no URL with a control byte is ever accepted; and that loopback is accepted only as the whole host
- `fuzz/fuzz_dsp.fcyr`     — random sizes, offsets, scales and parameters through the FFT, `stft_frame`, the batch ops, the windows and the biquads (2.9.1): sentinels around every buffer, one random bin against the DFT's definition, round trips, and every batch op against the scalar op, bit for bit

Run with `./fuzz/run.sh [iters]`. Each harness has passed 20k+ iterations with
no crashes or invariant violations.

> The 2026-08-13 audit found the pre-2.3.4 `fuzz_eval` could not reach any of
> the four defects it reported: a 48-byte input cap left a 10× margin against
> the 512-token limit that the generator could never close, and `^` appeared
> only via a ~0.04%/byte wild-byte path. Passing iteration counts are not
> coverage. The extended harness hangs against the 2.3.3 evaluator.

## Supported versions

| Version | Supported |
|---------|-----------|
| 2.11.x  | Yes (current — Cyrius 6.7.x) |
| 2.10.x  | Security fixes only |
| 2.9.x   | Security fixes only |
| 2.8.x   | Security fixes only |
| 2.7.x   | Security fixes only |
| 2.6.x   | Security fixes only |
| 2.5.x   | Security fixes only |
| 2.4.x   | Security fixes only |
| 2.3.x   | Security fixes only |
| 2.0.x – 2.2.x | Security fixes only |
| 1.x     | No (Rust crate, unmaintained) |

⚠ The `mod_pow` SIGFPE fixed at 2.4.3 arrives through the **stdlib**, not
through abaco's own source: `dist/abaco.cyr` bundles no `bayan`, so a consumer
supplies it from their own `[deps].stdlib`. Pinning abaco 2.4.x does not by
itself close it — the consumer's own `cyrius.cyml` must pin **≥ 6.5.34**, where
bayan 1.5.2 lands (`lib/bayan.cyr` is byte-identical between 6.5.34 and 6.5.35,
so 6.5.34 is the true floor). abaco's own pin is `[package].cyrius` in
`cyrius.cyml`.

## Reporting vulnerabilities

- Email: security@agnos.dev
- Please do not open public issues for security bugs.
- 48-hour acknowledgment SLA.
- 90-day coordinated disclosure timeline.

## Design principles

- **Pure compute, headless.** No filesystem / network / process side
  effects in core compute modules. ai's HTTP fetch is opt-in.
- **Bounds are abaco's own.** The code is plain Cyrius with no C, and Cyrius
  does not check `load64` / `store64` addresses: every buffer is sized and
  every index bounded by the code that uses it.
- **Fuzz-tested.** Five harnesses guard invariants, not just
  happy-path behaviour. New parser / lookup code extends the
  harnesses as part of the PR.
- **Deterministic.** No hidden RNG, no clocks in the compute path.
  `CalcHistory` takes timestamps as caller-supplied strings.
