# The bump to cyrius 6.7.24: the four fuzz programs do not build with DCE, and `test_ccy_tls` names flags that sigil dropped — fixed in 2.9.0

**Status:** ✅ **FIXED** in 2.9.0, 2026-12-23. The pin is 6.7.24. The DCE defect is Cyrius's and is filed there (2026-12-23-dce-refuses-a-live-fn-after-a-dead-jump-table);
until it is fixed, CI builds the x86_64 fuzz and bench programs with `CYRIUS_DCE=0`. `test_ccy_tls` reads the 20 flags that
sigil 3.14.9 still has, and passes (86). The 16 others guarded buffers that are now made per call.
**Filed:** The maintainer wants abaco on 6.7.24. Tried on a copy of 2.8.0, 2026-12-23, x86_64.
**Placement:** The next release, before
[the functions](2026-12-23-evaluator-functions-misround-and-differ-by-target.md).
**Discovered:** 2026-12-23, by muharrir, which is on 6.7.24 and takes `dist/abaco.cyr` 2.8.0.
**Severity:** Medium. CI builds with `CYRIUS_DCE=1`, so the pin alone would turn it red.
**Affects:** abaco 2.8.0, cyrius 6.7.20 to 6.7.24.

## What works as it is

Pin 6.7.18 → 6.7.24, `lib/` and `cyrius.lock` made again:

- the text of `dist/abaco.cyr` stays the same, `fmt` and `lint` are clean, `src/main.cyr` builds with DCE;
- `test_eval` (1016), `test_dsp` (510), `test_ai` (401), `test_units` (367), `test_ntheory` (246), `test_integration` (63),
  `test_simd` (27) and `test_ccy_tls_libssl` (7) pass.

`cyrius deps` alone refuses to lock again over the old `lib/`: it says so, and names the two ways on.

## 1. A live function that DCE damages: a compiler defect, since 6.7.20

```sh
cat > build/p.cyr <<'END'
include "src/core.cyr"
include "src/ntheory.cyr"
fn main(): i64 { alloc_init(); println_int(is_prime(97)); return 0; }
var r = main();
sys_exit_group(r);
END
CYRIUS_DCE=1 cyrius build build/p.cyr build/p
# error: dead-code elimination corrupted 1 live function body/bodies; refusing to emit
```

6.7.18 and 6.7.19 build it; 6.7.20, 21, 22, 23 and 24 refuse it. With `CYRIUS_DCE=0` it builds on 6.7.24 and prints 1. The same
refusal, on 6.7.24, for `fuzz_ai`, `fuzz_eval`, `fuzz_ntheory`, `fuzz_units` and `bench_eval`; the four fuzz programs build on
6.7.18.

What was ruled out: `is_prime`, `_mr_witness` and `mod_pow` copied out beside `lib/bayan.cyr` build, and so do calls of
`bayan_u64_mulmod` and `bayan_u64_powmod`. The rest of the bundle has to be there. Which function is damaged was not found.

It is Cyrius's to repair, and is not filed there yet. Until it is, the bump needs `CYRIUS_DCE=0` for those programs. 6.7.19 is
the one version that builds them with DCE and also carries ganita's `_cr` tier, which the functions need.

## 2. `test_ccy_tls.tcyr` reads sigil's private flags

Lines 582 to 615 copy sigil's lazy-init flags, to show that a worker thread starts none. sigil 3.14 (3.14.9 in 6.7.24, 3.13.15 in
6.7.18) no longer has 16 of them, so the suite does not compile: `_onc_inited`, `_p256_inv_inited`, `_p256fi_inited`,
`_p256_ninv_inited`, `_p256si_inited`, `_ptd_inited`, `_pta_inited`, `_ptm_inited`, `_ecq_inited`, `_p384_inv_inited`,
`_p384_ninv_inited`, `_onc384_inited`, `_ptd384_inited`, `_pta384_inited`, `_ptm384_inited`, `_ecq384_inited`.

The rows for those go. Whether what replaced them needs a row is worth a look at sigil's ADR 0010, which retired the state they
guarded. After that the suite has still to be run on 6.7.24: it was not, here.
