# 0003 — Deterministic Miller–Rabin over a fixed witness set

- **Status**: accepted
- **Date**: 2026-05-26 (recorded; decision predates the 2.2.x arc)
- **Version**: 2.2.1 (ADR written; `is_prime` shipped earlier)

## Context

`ntheory::is_prime(n)` must classify any `i64`. The textbook Miller–Rabin test
is probabilistic with randomly chosen witnesses, which has two problems for a
library:

1. **Non-determinism** — the same input can take different code paths; results
   aren't reproducible, and a flaky witness draw can misclassify.
2. **Adversarial inputs** — random-witness MR is defeatable. Albrecht et al.,
   "Prime and Prejudice: Primality Testing Under Adversarial Conditions"
   (ACM CCS 2018), constructs composites that pass with high probability.

## Decision

Use a **fixed** witness set {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}. This
set is proven to give a deterministic, exact answer for all
*n* < ψ₁₂ = 318665857834031151167461 ≈ 3.187 × 10²³ (Jaeschke 1993 for the
smaller ψ; Sorenson & Webster 2017 for ψ₁₂). That bound covers the entire `i64`
range (*n* < 9.22 × 10¹⁸), so abaco's `is_prime` is **exact, not
probabilistic**, and immune to the adversarial class above. (Corrected 2.4.9:
this ADR gave 3.317 × 10²⁴, which is ψ₁₃, the bound with witness 41 added.)

## Consequences

- Reproducible and attack-resistant; no RNG dependency.
- Worst case is 12 modular-exponentiation rounds, each fast via stdlib
  `bayan_u64_powmod` (hardware `mul`/`div`; `lib/bayan.cyr`, formerly the
  standalone `lib/u128.cyr`'s `u64_powmod`).
- **Hard constraint**: the witness set is valid only up to the proven bound. Do
  not widen `is_prime` past `i64` without re-selecting witnesses for the larger
  range. See [`../architecture/004-miller-rabin-witness-bound.md`](../architecture/004-miller-rabin-witness-bound.md).
- Citations live in [`../sources.md`](../sources.md).

## Update — 2.9.1: fewer witnesses where they are proven enough

The witness set stays. What changes is that a small n does not go through all of
it: ψ_k, the smallest strong pseudoprime to the first k primes (OEIS A014233), is
known for each k up to 13, so an n < ψ_k that has passed k witnesses is prime.
Below 2047 one witness is enough, below 3.2 × 10⁹ four, below 3.4 × 10¹⁴ seven.
Trial division by 5, 7, 11 and 13 comes first, and alone decides below 17². The
answers are the same; a prime near 10⁹ takes about a third of the work.
