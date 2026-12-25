# Abaco — Sources

Academic and domain citations for every algorithm, formula, and constant in
abaco. Required for a math crate: a reviewer should be able to trace any
result back to its origin and verify the implementation against the published
source. No magic numbers.

> **Completeness audit: done 2026-05-26 (2.2.2).** Every algorithm, formula, and
> constant in `src/` was cross-checked against a citation below. The audit added
> the synthesis/envelope entries (PolyBLEP, constant-power pan, time constant).

## Number theory — `src/ntheory.cyr`

- **Deterministic Miller–Rabin primality** with witness set
  {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}. Proven correct for all
  *n* < ψ₁₂ = 318665857834031151167461 ≈ 3.187 × 10²³ (OEIS A014233), the
  smallest strong pseudoprime to all twelve bases; that covers the entire i64
  range (< 9.23 × 10¹⁸) exactly, not probabilistically. Through 2.4.8 these
  docs gave 3.317 × 10²⁴, which is ψ₁₃: it needs witness 41 as well.
  - Jaeschke, G. (1993). "On strong pseudoprimes to several bases."
    *Mathematics of Computation*, 61(204), 915–926. doi:10.1090/S0025-5718-1993-1192971-8
  - Sorenson, J. & Webster, J. (2017). "Strong pseudoprimes to twelve prime
    bases." *Mathematics of Computation*, 86(304), 985–1003. doi:10.1090/mcom/3134
    (ψ₁₂ and ψ₁₃).
  - OEIS A014233, "Smallest odd number for which Miller-Rabin primality test
    on bases <= n-th prime does not reveal compositeness."
  - **Fewer witnesses for a smaller n (2.9.1).** n < ψ_k that passes the first k
    primes is prime, so `is_prime` returns after base 2, 3, 5, 7, 11, 13, 17 or 23
    where n is below 2047, 1373653, 25326001, 3215031751, 2152302898747,
    3474749660383, 341550071728321 or 3825123056546413051. ψ₁ to ψ₈ are Jaeschke's
    (above); ψ₉ = ψ₁₀ = ψ₁₁ is from Jiang, Y. & Deng, Y. (2014). "Strong
    pseudoprimes to the first eight prime bases." *Mathematics of Computation*
    83(290), 2915–2924. doi:10.1090/S0025-5718-2014-02830-5
  - Avoids the random-witness weakness of Albrecht et al. (2018),
    "Prime and Prejudice: Primality Testing Under Adversarial Conditions"
    (ACM CCS 2018) — abaco's witness set is fixed and exact.
- **Modular exponentiation / multiplication** — right-to-left binary method,
  delegated to stdlib `bayan_u64_powmod` / `bayan_u64_mulmod`. (The bare
  `u64_powmod` / `u64_mulmod` spellings named here through 2.4.3 are the
  pre-6.2.x `lib/u128.cyr` names; they survive only as back-compat aliases, and
  abaco has called the canonical `bayan_*` symbols since 2.3.0.)
  - Knuth, D. E. *The Art of Computer Programming, Vol. 2: Seminumerical
    Algorithms* (3rd ed.), §4.6.3.
- **Euler's totient φ(n)** via prime-factor product form.
  - Hardy, G. H. & Wright, E. M. *An Introduction to the Theory of Numbers*
    (6th ed.), Theorem 62.
- **Factorization: trial division, then Pollard–Brent rho (2.5.2)** — trial
  divisors 2 then odd *d* up to min(⌊√n⌋, 8191), the bound computed by `_isqrt`
  (an f64 estimate corrected by at most a step each way, never squaring past
  ⌊√(2⁶³−1)⌋ = 3037000499) and again only when n shrinks. Through 2.4.8 the test
  was `d·d ≤ n`, which wraps once d passes 3037000499, so factor and totient of
  a prime near 2⁶³ never returned. A cofactor left past 8191 has every prime
  factor above it, so at most four below 2⁶³. It is split by Pollard's rho with
  f(y) = y² + c (c = 1, 2, …, 32) in Brent's form, until the deterministic
  Miller–Rabin test accepts every part. Brent's form doubles the stretch
  compared against a fixed point, and multiplies 128 differences mod n before
  each gcd, replaying a batch one step at a time when it overshoots to n. If
  every polynomial fails, trial division past the bound finds the smallest
  factor, so the split always ends. Expected cost is O(p^½) mulmods for the
  second-largest prime p, ≈ 2¹⁶ for two 31-bit primes: `factor(2147483647 ·
  2147483629)` takes ~1 ms, against 2.1 s by trial division through 2.5.1.
  - Pollard, J. M. (1975). "A Monte Carlo method for factorization." *BIT* 15,
    331–334. doi:10.1007/BF01933667
  - Brent, R. P. (1980). "An improved Monte Carlo factorization algorithm."
    *BIT* 20, 176–184. doi:10.1007/BF01933190
  - Cohen, H. (1993). *A Course in Computational Algebraic Number Theory*,
    §8.5 (Pollard's ρ method).
- **Modular inverse (`mod_inverse`, 2.6.0)** — the extended Euclidean
  algorithm on (a mod m, m). Every remainder and Bézout coefficient stays
  within m in magnitude, so nothing overflows for m < 2⁶³; refused when
  gcd(a, m) ≠ 1.
  - Knuth, D. E. *TAOCP Vol. 2* (3rd ed.), §4.5.2, Algorithm X.
- **Chinese remainder theorem (`crt`, 2.6.0)** — congruences merged one at a
  time. With g = gcd(M, m), a solution exists iff g | (r − x), and then
  x += M · ((r − x)/g · (M/g)⁻¹ mod m/g), the product through
  `bayan_u64_mulmod`. lcm(M, m) is checked to fit in i64 first, so moduli need
  not be coprime and no step overflows.
  - Knuth, *TAOCP Vol. 2*, §4.3.2.
  - Bach, E. & Shallit, J. (1996). *Algorithmic Number Theory, Vol. 1:
    Efficient Algorithms*, MIT Press, ch. 5.
- **Jacobi symbol (`jacobi`, 2.6.0)** — the binary algorithm. Factors of 2
  are stripped with the second supplement ((2/n) = −1 iff n ≡ 3, 5 mod 8), and
  the arguments are swapped by quadratic reciprocity (a sign flip iff both are
  ≡ 3 mod 4). For prime n it is the Legendre symbol; `fuzz_ntheory` checks it
  against Euler's criterion.
  - Cohen, H. (1993). *A Course in Computational Algebraic Number Theory*,
    §1.4.
- **Integer roots (`isqrt`, `iroot`, `is_perfect_power`, 2.6.0)** — an f64
  estimate corrected both ways by exact, overflow-free comparisons of bᵏ
  against n (abaco's own; Newton's iteration on integers is the usual way). A
  perfect power needs checking only at prime exponents k ≤ 61, since
  m^(ab) = (m^a)^b.
  - Cohen (1993), above, §1.7 (integer square roots and power detection).
- **Multiplicative functions (`mobius`, `num_divisors`, `sum_divisors`,
  `carmichael`, 2.6.0)** — from one factorization (`_factor_pe`: trial
  division to 8191, then Pollard–Brent rho):
  - μ(n) is (−1)^ω(n), or 0 when a square divides n.
  - τ(n) = ∏(e + 1).
  - σ(n) = ∏(1 + p + … + pᵉ), each factor by Horner's rule with every product
    tested before it is formed, so a sum past i64 is refused: σ(5²⁷) is, while
    σ(2⁶²) = 2⁶³ − 1 fits exactly.
  - λ(n) = lcm of λ(pᵉ) = pᵉ⁻¹(p − 1), except λ(2ᵉ) = 2ᵉ⁻² for e ≥ 3.
  - Hardy, G. H. & Wright, E. M. *An Introduction to the Theory of Numbers*
    (6th ed.), §16.3 (μ) and §16.7 (τ, σ).
  - Carmichael, R. D. (1910). "Note on a new number theory function." *Bull.
    Amer. Math. Soc.* 16, 232–238.
- **Primitive roots (`primitive_root`, 2.6.0)** — they exist exactly for
  n = 2, 4, pᵏ and 2pᵏ (p an odd prime). g generates the units iff
  g^(φ(n)/q) ≢ 1 (mod n) for every prime q | φ(n). The least such g is found
  by scanning from 2, with φ(n) factored once.
  - Gauss, C. F. (1801). *Disquisitiones Arithmeticae*, Section III (power
    residues and primitive roots, arts. 45–93).
- **Binomial coefficient (`abaco_binomial`)** — the multiplicative recurrence
  C(n, i+1) = C(n, i) · (n − i) / (i + 1) after folding k to min(k, n − k),
  with the division done first: with g = gcd(C(n, i), i + 1), the cofactor
  (i + 1)/g is coprime to C(n, i)/g and so divides n − i, making both
  quotients exact and the only product formed C(n, i+1) itself. Overflow is
  tested on that product, so the result is exact iff it fits in i64. ganita's
  `binomial`, used through 2.4.8, forms C(n, i) · (n − i) first and refuses
  any result above i64_MAX / k (C(62, 31) onward).
  - Knuth, D. E. *TAOCP Vol. 1* (3rd ed.), §1.2.6 (the factorial form, the
    symmetry C(n, k) = C(n, n − k), and the step from C(n, k) to C(n, k+1)).
- **k-permutations (`abaco_perm`, 2.10.0)** — the falling factorial
  n·(n − 1)⋯(n − k + 1), each product tested against i64_MAX before it is formed.
  The partial products only grow, so the result is exact iff it fits in i64. It is 0
  for k > n, where one factor is 0.
  - Knuth, *TAOCP Vol. 1* (3rd ed.), §1.2.5 (permutations; p(n, k)).
- **`mod_pow` with a negative exponent** — the exponent is read as a u64, as
  `bayan_u64_powmod`'s contract says.

## DSP — `src/dsp.cyr`

- **12-tone equal temperament (12-TET), MIDI ↔ frequency.**
  `freq = 440 · 2^((m−69)/12)`. A4 = 440 Hz (ISO 16:1975); MIDI note 69 = A4.
- **C0 reference** = 440 / 2^(57/12) = 16.351597831287414 Hz (MIDI note 12;
  `DSP_C0_FREQ` = `0x4030_5A02_50C2_B956`, the correctly rounded double), used
  for pitch-class / octave computation: `round(12 · log2(freq / C0))`. Through
  2.4.7 the constant encoded 16.703125 Hz instead — see CHANGELOG 2.4.8.
  - `round` here is **ties away from zero** (`f64_round_half_away`), not the
    IEEE-754 round-half-to-even that the Cyrius 6.5.x `f64_round` builtin
    implements. Same rule as the expression evaluator's user-facing `round()`;
    the two modes are pinned apart by `test_round_ties_away` (2.3.4).
    - IEEE 754-2019 §4.3.1 (roundTiesToEven, the default) vs §4.3.3
      (roundTiesToAway, an explicitly sanctioned attribute).
- **Decibel** — `20 · log10(amplitude ratio)` (field/amplitude quantity);
  dBFS uses a 1.0 full-scale reference (float-audio norm). Computed as
  `(20 / ln 10) · ln(a)`; `DB_SCALE`, `DB_EXP` (ln 10 / 20) and `DB_GAIN_EXP`
  (ln 10 / 40) are the correctly rounded doubles of those quotients (2.4.9;
  they were each an ulp or more off), checked bit-for-bit in
  `test_db_constants_exact` against a 50-digit computation.
  - IEC 60027-3:2002, *Letter symbols ... Logarithmic and related quantities*
    (the field-quantity level, 20 log10).
- **RMS of two values** — `sqrt((a² + b²) / 2)` evaluated as
  `hypot(a, b) · (1/√2)`, so neither square overflows or underflows (the
  direct form lost everything below ~1e-154 and overflowed above ~1e154).
  - Blue, J. L. (1978). "A Portable Fortran Program to Find the Euclidean
    Norm of a Vector." *ACM TOMS* 4(1), 15–23 (the scaled-norm technique
    `hypot` implements).
- **Compensated summation (`batch_sum`)** — Neumaier's improvement of Kahan
  summation: the running compensation also catches the case where the new
  term is larger than the sum, so the error is O(ε) independent of n for
  well-conditioned sums (plain left-to-right summation is O(nε)).
  - Kahan, W. (1965). "Further remarks on reducing truncation errors."
    *Comm. ACM* 8(1), 40. doi:10.1145/363707.363723
  - Neumaier, A. (1974). "Rundungsfehleranalyse einiger Verfahren zur
    Summation endlicher Summen." *ZAMM* 54(1), 39–51. doi:10.1002/zamm.19740540106
- **Window functions.** Coefficients per the standard survey:
  - Harris, F. J. (1978). "On the Use of Windows for Harmonic Analysis with
    the Discrete Fourier Transform." *Proc. IEEE*, 66(1), 51–83. doi:10.1109/PROC.1978.10837
  - Hann / Hamming (a₀ = 0.54, a₁ = 0.46); Blackman (0.42, 0.5, 0.08);
    Kaiser window via the zeroth-order modified Bessel function I₀(β).
  - `window_hann` / `_hamming` / `_blackman` / `_kaiser` (and
    `window_kaiser_fill`) are the **symmetric** form (denominator size − 1),
    the filter-design convention. Since 2.4.10 they are evaluated on the centred
    phase φ = π(2n − (N−1))/(N−1) (cos θ = −cos φ for θ = 2πn/(N−1)), which is
    exactly negated at N−1−n, so w(n) and w(N−1−n) are the same double and an
    FIR built from them is exactly linear-phase. An index outside [0, size) is
    0 and a 1-point window is 1 (2.4.9; out-of-range indices used to wrap onto
    the cosine).
  - **Periodic (DFT-even) windows** (2.4.11) — `window_hann_periodic`,
    `window_hamming_periodic`, `window_blackman_periodic`,
    `window_kaiser_periodic`, `window_kaiser_periodic_fill`. Harris defines
    the windows for harmonic analysis as DFT-even sequences: w(n) = w(N − n)
    for 1 ≤ n < N, which is the symmetric window of N + 1 points with its last
    sample dropped (denominator N), so the window is one period of a periodic
    sequence and its N-point DFT is real. abaco evaluates them on the same
    centred phase with denominator N, φ = π(2n − N)/N, so periodic(n, N) is
    symmetric(n, N + 1) bit for bit (N ≥ 2) and w(n) == w(N − n) exactly; N + 1
    is never formed, so any i64 size works. Conventions follow
    `scipy.signal.get_window(name, N, fftbins=True)` for all four windows and
    MATLAB's `'periodic'` flag for Hann, Hamming and Blackman (MATLAB's
    `kaiser(L, beta)` has no such flag), including a 1-point window of [1]
    (the N + 1 recipe would give the first sample of a 2-point symmetric
    window); out-of-range indices and size ≤ 0 answer 0, as for the symmetric
    forms.
  - At its hop the periodic window overlap-adds to a constant (COLA): Hann and
    Hamming at N/2 (sums 1 and 1.08), Blackman at N/3 (3 · 0.42 = 1.26) — the
    condition for exact STFT resynthesis; the symmetric Hann at hop N/2
    ripples by about π/(2(N − 1)), ~2.5% at N = 64. The test suite checks
    each sum within 2⁻⁵⁰ of its constant (4 ulp, as all three lie in [1, 2);
    2⁻⁵¹ observed) for every size up to 256 that the hop divides: even sizes
    for N/2, multiples of 3 for N/3.
    - Allen, J. B. & Rabiner, L. R. (1977). "A unified approach to short-time
      Fourier analysis and synthesis." *Proc. IEEE*, 65(11), 1558–1564.
      doi:10.1109/PROC.1977.10770
  - I₀ is summed from its power series until a term no longer changes the
    sum (capped at 2000 terms). Through 2.4.8 it stopped at a fixed 29 terms;
    the terms grow until k ≈ x/2, so I₀ and every Kaiser window were wrong for
    β above about 20.
    - Abramowitz, M. & Stegun, I. A. (1964). *Handbook of Mathematical
      Functions*, eq. 9.6.12 (the series for I₀).
  - Kaiser, J. F. (1974). "Nonrecursive digital filter design using the
    I₀-sinh window function." *Proc. IEEE ISCAS*, 20–23.
  - **2.7.0 windows**, each symmetric and periodic under the same
    conventions: bit-exact symmetric on the integer 2n − d, and periodic(n, N)
    is symmetric(n, N + 1) bit for bit.
    - **Nuttall** (4-term, the lowest side lobes: −98 dB, falling 6 dB per
      octave, since its ends are 0.00036 and not 0; Heinzel's Nuttall4c and
      `scipy.signal.windows.nuttall`): a = 0.3635819, 0.4891775, 0.1365995,
      0.0106411. Through 2.9.0 this line described another of his windows, the
      one with a continuous first derivative.
    - **Blackman–Harris** (4-term, −92 dB): a = 0.35875, 0.48829, 0.14128,
      0.01168 (Harris 1978).
    - **Flat-top** (5-term): a = 0.21557895, 0.41663158, 0.277263158,
      0.083578947, 0.006947368, the coefficients of
      `scipy.signal.windows.flattop` and MATLAB's `flattopwin`. Its peak is
      1.000000003 and its ends dip to −0.000421, as published.
    - The cosine sums are evaluated in the centred phase φ = θ − π, where
      cos kθ = (−1)ᵏ cos kφ, so every term is added. The coefficients are the
      correctly rounded doubles of the published decimals.
    - **Bartlett:** (d − |2n − d|) / d, one rounding, so it is correctly
      rounded.
    - **Tukey(α):** flat over 1 − α, with Hann halves over α/2 at each end.
      α ≤ 0 is rectangular and α ≥ 1 is Hann bit for bit, as scipy defines
      the ends.
    - **Gaussian(σ):** exp(−t²/2) with t = (2n − d)/(2σ), σ in samples
      (scipy's `std`). σ = 0 is the limit, the centre impulse, and σ = +Inf is
      rectangular.
    - **Accuracy:** checked against 45-digit Decimal formulas over every
      sample of sizes 1–130, 1000 and 4097. The cosine sums and Tukey are
      within 1.54 ulp of the peak and the Gaussian within 0.65 ulp of the
      peak; Bartlett is exact.
    - Nuttall, A. H. (1981). "Some windows with very good sidelobe behavior."
      *IEEE Trans. Acoustics, Speech, and Signal Processing* 29(1), 84–91.
      doi:10.1109/TASSP.1981.1163506
    - Bingham, C., Godfrey, M. D. & Tukey, J. W. (1967). "Modern techniques
      of power spectrum estimation." *IEEE Trans. Audio and Electroacoustics*
      15(2), 56–66. doi:10.1109/TAU.1967.1161895
    - D'Antona, G. & Ferrero, A. (2006). *Digital Signal Processing for
      Measurement Systems: Theory and Applications.* Springer (the flat-top).
  - **Window metrics** (2.7.0), defined as in Harris 1978, Table I, for any
    window buffer:
    - Since 2.8.0 a metric whose sums overflowed, or fell below 2⁻⁷⁰⁰, runs
      again on w·2⁻ᵉ, with max |w| in [1, 2). The scaling is exact, so no
      square or sum overflows or flushes at any scale.
    - **Coherent gain:** Σw / N.
    - **Equivalent noise bandwidth:** N·Σw² / (Σw)², in bins.
    - **Scalloping loss:** −20 log₁₀(|Σ w(k) e^(−iπk/N)| / Σw), in dB.

    Sums are compensated (Neumaier). For the periodic cosine sums the gain is
    exactly a₀, and the ENBW is (a₀² + (a₁² + a₂² + …)/2) / a₀². The tests
    pin rectangular, Hann, Blackman–Harris, Nuttall and flat-top against
    45-digit references.
- **Biquad filters (2.7.0)** — `biquad_design`, `biquad_response` and
  `biquad_process`.
  - **Design:** the RBJ cookbook's low-pass, high-pass, band-pass (constant
    skirt and 0 dB peak), notch, all-pass, peaking EQ and both shelves, with
    the shelves taking Q (S = 1 is Q = 1/√2). The formulas are the
    bilinear-transform images of the analog prototypes, prewarped so f0 maps
    exactly. abaco forms 1 − cos w₀ as 2 sin²(w₀/2) and 1 + cos w₀ as
    2 cos²(w₀/2), which do not cancel near DC or Nyquist.
  - **Angles (2.8.0):** the angles come from the nearest of 0, π/2 and π, with
    the offsets formed from exact frequency differences (`_bq_trig`). Each
    coefficient is within ~2.4 ulp of itself near DC and near fs/2; 2.7.0 was
    up to 77,269 ulp off near fs/2. Around fs/4 the peak's b2 = (1 − αA)/a0
    cancels in the cookbook formula itself, with an absolute error of about ε.
    Over 1,135 designs the coefficients are within 2.1 ulp of the largest
    coefficient, against 45-digit Decimal from the exact inputs.
  - **Stability (2.8.0):** a design is Err unless its stored coefficients
    pass the stability triangle, |a₂| < 1 and |a₁| < 1 + a₂ (Jury). Exact RBJ
    designs always do, but at extremes the doubles lose the margin: f0
    within ~1e-8·fs of 0 or fs/2, gains past ~450 dB, or a huge q.
  - **Response:** each of N(e^jw) and D(e^jw) is expanded about the nearer of
    DC and Nyquist, in e = sin²(w/2) or cos²(w/2). Near poles at z = ±1 the
    leading sums 1 ± a₁ + a₂ and a₁ ± 2a₂ are then exact (Sterbenz), where
    1 + a₁ cos w + a₂ cos 2w and a₁ sin w + a₂ sin 2w cancel. Next to Nyquist,
    π − w is formed from fs/2 − f, so sin w keeps its relative accuracy.
    Mid-band, where |cos w| < ½, it uses the direct form.
  - **Accuracy:** on 10,581 response points (|H| > 1e-9) against exact
    evaluation of the stored coefficients, p99 is 5.5 ulp, where the direct form gives 250,098.
    The worst well-conditioned point is 100 ulp, at Q 41 mid-band, which is
    the rounding of w itself and matches the direct form. The phase is within
    6.2e-14 rad away from the zeros of H. At a resonance the error grows with
    Q, as D(e^jw) shrinks to ~1/Q there. The 2.8.0 review's worst per Q was
    3.9 ulp at Q 0.707, 41 at 20, 206 at 50, 689 at 200 and 3,151 at 1,000,
    about 1e-12 relative.
  - **Processing:** transposed direct form II, with the two-sample state
    owned by the caller.
  - Bristow-Johnson, R. "Cookbook formulae for audio equalizer biquad filter
    coefficients." Published as *Audio EQ Cookbook*, W3C Working Group Note,
    8 June 2021. https://www.w3.org/TR/audio-eq-cookbook/
  - Smith, J. O. (2007). *Introduction to Digital Filters with Audio
    Applications.* W3K Publishing (transposed direct form II).
  - Sterbenz, P. H. (1974). *Floating-Point Computation.* Prentice-Hall (the
    subtraction of doubles within a factor of 2 of each other is exact).
  - Jury, E. I. (1964). *Theory and Application of the z-Transform Method.*
    Wiley (the stability conditions on a second-order denominator).
- **FFT (2.8.0)** — `fft_twiddles`, `fft`, `ifft`, `rfft`, `irfft` and
  `stft_frame`, plus `magnitude_spectrum`, `power_spectrum` and
  `bin_frequency`.
  - **Algorithm:** radix-2 decimation in time, in place on split re / im
    arrays, for power-of-two n: a bit-reversal permutation, then log₂ n
    stages of butterflies. The conventions are numpy.fft's: e^(−2πijk/n)
    forward, and e^(+2πijk/n) with the 1/n (exact for a power of two)
    inverse.
  - **Twiddles:** taken from a table the caller fills once. A size-tn table
    serves every n dividing tn, read with stride tn/n, and gives the same
    bits as a size-n table. Each angle is reduced to its octant first, so cos
    and sin are only taken of (π/4)·(j/o) with j/o exact. The quarter turn is
    exact and the eighth turn is √½ on both sides. Over a 65,536 table the
    twiddles are within 1.13 u of exact in each component and 1.42 u in
    modulus.
  - **Stages with half-length h ≥ 8** run their butterflies through the
    `f64v_*` batch wrappers, in chunks of 64 twiddles gathered once per
    stage. Every operation is the scalar path's, unfused and in the same
    order, so the results are bit for bit the same: 270 transforms of up to
    16,384 points compared identical. A 1024-point fft + ifft costs 160 →
    101 µs.
  - **Real transforms** go through the half-length complex transform of
    z[j] = x[2j] + i·x[2j+1]:
    - E = (Z[k] + Z̄[h−k])/2 and O = (Z[k] − Z̄[h−k])/2i;
    - X[k] = E + w^k·O, with k and h − k done together in place;
    - `irfft` folds the bins back the same way. As in numpy, im[0] and
      im[n/2] are ignored.
  - **Error:** Higham bounds the radix-2 FFT at
    ‖ŷ − y‖ / ‖y‖ ≤ log₂(n)·η / (1 − log₂(n)·η), with η = μ + γ₄(√2 + μ) and
    μ the twiddle error, a modulus (1.42 u): about 7.1·u·log₂ n.
    - **Measured:** against O(n²) DFTs in 80-bit long double, with each angle
      reduced exactly as (jk mod n)/n, and in 45-digit Decimal for n ≤ 64.
      Random complex input gives 0.17–0.30·u·log₂ n for n = 8..16,384, and
      2.40 u at 16,384. `rfft` is within 2.45 u, and `ifft∘fft` and
      `irfft∘rfft` within 3.5 u. n ≤ 4 multiplies only by 0 and ±1, so it is
      exact whenever its sums are.
    - **Edges:** impulses, constants and alternating signs are exact or
      nearly so, and mixtures of 1e300 and 1e-300 are within 1.8 u. Subnormal
      input loses relative precision, as any f64 arithmetic does on the
      2⁻¹⁰⁷⁴ grid: scale it up first. Values past DBL_MAX / n overflow.
  - **Tests:** the suite checks n ≤ 256 against its own O(n²) DFT, which has
    compensated sums and directly computed twiddles and shares no code with
    the FFT. It also checks ifft∘fft within 2u·log₂ n up to 4096. It catches
    17 of 17 mutants: permutation, twiddle signs and octants, both stage
    paths, the real-transform folds, stride and scale.
  - **`stft_frame`** is one frame of the short-time Fourier transform: src
    times a caller-filled window (a periodic one, for analysis and
    resynthesis; Allen & Rabiner 1977, above), zero-padded off either end.
  - **`magnitude_spectrum`** uses hypot. **`power_spectrum`** is re² + im²
    through the SIMD `batch_mul` / `batch_fmadd`.
  - Cooley, J. W. & Tukey, J. W. (1965). "An algorithm for the machine
    calculation of complex Fourier series." *Mathematics of Computation*
    19(90), 297–301. doi:10.1090/S0025-5718-1965-0178586-1
  - Sorensen, H. V., Jones, D. L., Heideman, M. T. & Burrus, C. S. (1987).
    "Real-valued fast Fourier transform algorithms." *IEEE Trans. Acoustics,
    Speech, and Signal Processing* 35(6), 849–863 (the real FFT through the
    half-length complex one).
  - Higham, N. J. (2002). *Accuracy and Stability of Numerical Algorithms*,
    2nd ed., SIAM, ch. 24 (the FFT's error bound).
- **Windowed-sinc interpolation kernel.**
  - Shannon, C. E. (1949). "Communication in the Presence of Noise."
    *Proc. IRE*, 37(1), 10–21 (Whittaker–Shannon interpolation).
- **Cubic (Catmull–Rom) interpolation** between control points b and c using
  neighbors a, d.
  - Catmull, E. & Rom, R. (1974). "A class of local interpolating splines."
    In *Computer Aided Geometric Design*, 317–326. doi:10.1016/B978-0-12-079050-0.50020-5
- **Samples ↔ milliseconds** — sample-rate-aware: `ms = 1000 · n / fs`.

## DSP — synthesis & envelopes (`src/dsp.cyr`)

- **PolyBLEP (polynomial band-limited step)** — anti-aliasing correction for
  oscillator discontinuities (`poly_blep(t, dt)`).
  - Välimäki, V. & Huovilainen, A. (2007). "Antialiasing Oscillators in
    Subtractive Synthesis." *IEEE Signal Processing Magazine*, 24(2), 116–125.
    doi:10.1109/MSP.2007.323276
- **Constant-power pan / equal-power crossfade** — the −3 dB sine/cosine law:
  `gain_L = cos(θ)`, `gain_R = sin(θ)` with `θ = (pan+1)·π/4`, preserving total
  power across the sweep (`constant_power_pan`, `equal_power_crossfade`).
  - Standard mixing-console pan law; see Roads, C. *The Computer Music Tutorial*
    (1996), ch. on spatialization.
- **Exponential envelope time constant** — `coeff = exp(-1 / (τ · fs))`, the
  one-pole smoothing coefficient for a given time constant τ (`time_constant`).
  - Standard one-pole/RC analogue: `y[n] = coeff·y[n-1] + (1-coeff)·x[n]`.
- **Modified Bessel function I₀** — `_bessel_i0`, used to weight the Kaiser
  window (cited under Window functions above; Kaiser 1974).

## Units — `src/units.cyr`

- **One rounding per conversion (2.9.1)** — (x + o₁)·F₁/F₂ − o₂ between two linear
  units, and (F₁/F₂)/x with a reciprocal one, are formed in double-double and
  rounded once: the low part of each factor is kept beside it, a product's error
  comes from Dekker's two-product (1971, below under Evaluator), a sum's from
  Knuth's two-sum (*TAOCP Vol. 2*, §4.2.2). Checked against exact fractions over
  every pair of units: the nearest f64 in each of more than 500,000 cases whose result
  is normal, with the f64 nearest to 273.15 as the kelvin's offset, where 2.9.0 missed
  about one in five.
- **SI definitions and exact conversion factors.** Every factor is built as one
  ratio of two integers, so it is the correctly rounded value of the exact
  definition; `test_units::test_exact_factors` checks all
  of them bit-for-bit. Through 2.4.8 the US/imperial factors were 6-digit
  truncations (lb = 0.453592, so 1 cup = 15.999946 tbsp and torr = mmHg).
  - BIPM. *The International System of Units (SI)*, 9th ed. (2019).
  - NIST Special Publication 811 (2008), "Guide for the Use of the
    International System of Units (SI)", Appendix B — e.g. 1 in = 0.0254 m,
    1 mile = 1609.344 m, 1 nautical mile = 1852 m.
  - International yard and pound (1959; *Federal Register* 24, 5348): 1 yd =
    0.9144 m, **1 lb = 0.45359237 kg**. oz = lb/16, stone = 14 lb,
    ft² = 0.09290304 m², acre = 43560 ft².
  - US liquid gallon = 231 in³ = **3.785411784 L**; qt, pt, cup, tbsp, tsp =
    gal/4, /8, /16, /256, /768 (the US customary cup, 8 fl oz).
  - Standard gravity g₀ = 9.80665 m/s² (3rd CGPM, 1901): kgf = 9.80665 N,
    lbf = lb · g₀ = 4.4482216152605 N, psi = lbf / in².
  - Pressure: atm = 101325 Pa (10th CGPM, 1954); torr = atm / 760;
    mmHg = 133.322387415 Pa, the conventional 13.5951 g/cm³ · g₀ · 1 mm (NIST
    SP 811 App. B). Different units: they differ in the seventh digit.
  - Energy: thermochemical calorie = 4.184 J; British thermal unit (IT) =
    1055.05585262 J (NIST SP 811 App. B).
  - Power: horsepower is mechanical, 550 ft·lbf/s = 745.69987158227022 W.
  - Time: year is the Julian year, 365.25 d = 31557600 s (IAU).
  - Speed: knot = 1852 m/h; mph = 0.44704 m/s.
  - Mass: `ton` is the **metric tonne** (1000 kg). The US short ton
    (2000 lb = 907.18474 kg) and UK long ton (2240 lb = 1016.0469088 kg) are
    registered by name (`short_ton`, `long_ton`; 2.4.10).
  - Temperature: nothing is below absolute zero — 0 K = −273.15 °C =
    −459.67 °F (SI Brochure §2.3.1, the kelvin). A conversion from below it is
    `UERR_CONVERT` (2.4.10), with a 1e-12 K margin for rounding (1e-9 K
    through 2.5.2). What the margin lets through is absolute zero: −459.67 °F
    is 0 K (2.9.1; −5.7e-14 K before).
- **Symbol case.** SI prefix and unit symbols are case-sensitive (m milli vs M
  mega; mHz vs MHz; Mm vs mm), and b is the bit where B is the byte, so a
  symbol matches only as written. Names, aliases and non-SI abbreviations
  (mi, lb, gal, psi, …) match in any case, and a fixed list of lowercase
  spellings of SI symbols ("hz", "ml", "kw") matches exactly as written.
  - BIPM SI Brochure, 9th ed., §3 and Table 7 (the prefix symbols, which
    differ by case: m/M, p/P, …) and §5.2 (unit symbols are case-sensitive).
  - IEEE 1541-2002 and IEC 80000-13:2008 (b for bit, B for byte; Ki, Mi, …).
- **Pitch units (semitone / cent / octave).** A cent is 1/1200 of an octave:
  `cents = 1200 · log2(f₂/f₁)`.
  - Ellis, A. J. (1885). Appendix XX to Helmholtz, *On the Sensations of Tone*.
- **BPM ↔ Hz** — `Hz = BPM / 60`.

## Expression evaluation — `src/eval.cyr`

- **Operator-precedence parsing (2.11.0).** `parse_expr` reads `not` and every operator of
  two sides but `^` in one loop: an operator waits, with its left side, until one that
  binds no tighter than it follows. What binds tighter still (`^`, `!`, the signs, a
  parenthesis, a call) is read by recursive descent, which through 2.10.0 read the sums
  and products too.
  - Floyd, R. W. (1963). "Syntactic Analysis and Operator Precedence." *Journal of the
    ACM* 10(3), 316–333. doi:10.1145/321172.321179.
  - Dijkstra, E. W. (1961). *Algol 60 translation: An Algol 60 translator for the X1*.
    Report MR 34/61, Mathematisch Centrum, Amsterdam (the shunting yard).
  - Aho, Lam, Sethi, Ullman. *Compilers: Principles, Techniques, and Tools*
    (2nd ed.), §4.4 (predictive parsing).
- **The levels of precedence (2.11.0).** Python's, for the operators the two have in
  common, but for the signs, which bind tighter than `^` here; and Rust's for refusing
  `a < b < c`. The table is in
  [architecture note 005](architecture/005-operator-precedence.md) and the reasons in
  [ADR 0007](adr/0007-comparison-logic-and-bits.md).
  - *The Python Language Reference* (3.12), §6.11 (Boolean operations) and §6.17 (operator
    precedence).
  - *The Rust Reference*, "Operator expressions", expression precedence: comparisons
    require parentheses.
  - Ritchie, D. M. (1993). "The Development of the C Language." *ACM SIGPLAN Notices*
    28(3), 201–208. doi:10.1145/155360.155580: how `&` came to bind looser than `==`
    in C.
- **The operators of bits (2.11.0)** take integers as two's complement numbers without
  end, so that `x >> n` is ⌊x / 2ⁿ⌋ for either sign.
  - *The Python Language Reference* (3.12), §6.8 and §6.9 (shifting and binary bitwise
    operations).
  - Warren, H. S. (2012). *Hacker's Delight* (2nd ed.), §2.
- **Parser depth bound (`ABACO_MAX_DEPTH`)** — guards against stack-exhaustion DoS
  from deeply nested input, in the spirit of the SandboxJS recursion-limit
  class of fixes. Documented inline in `eval.cyr`.
- **Correctly rounded literals (2.4.11).** Every literal parses to the
  IEEE 754 round-half-even double of its exact decimal value, at any length:
  normals, subnormals, underflow to +0, overflow to +Inf from the threshold
  2¹⁰²⁴ − 2⁹⁷⁰ up. Three tiers in `parse_number` / `_lit_value`:
  1. Clinger's fast path — mantissa below 2⁵³ and |exponent| ≤ 22 — one exact
     IEEE operation, unchanged.
  2. A double-double estimate (`_lit_mant`, `_lit_approx`): up to 36
     significant digits as a pair, digits past the 36th as half a unit of the
     36th, scaled by a double-double 10ᵏ, renormalised to (hi, lo) · 2^B with
     1 ≤ hi + lo < 2. Its relative error is below 72u² < 2⁻⁹⁹ (derivation in
     `_lit_round`; measured worst 2⁻¹⁰³·⁷), budgeted at 2⁻⁹⁰. `_lit_round`
     accepts its decision only when the estimate clears the rounding boundary
     — the midpoint c + ½ on the result's grid, uniform through the
     subnormals — by more than 2⁻³² ulp, sixteen times the worst error.
  3. Otherwise `_lit_cmp_mid` compares the literal's digits exactly against
     that one midpoint M = (2c + 1) · 2^(q−1): M's decimal expansion (at most
     768 significant digits, the bound for (2⁵⁴ − 1) · 5¹⁰⁷⁵) is built in a
     96-limb base-10⁹ integer on the stack, and the literal's digits are
     streamed against it from the input text, so no digit is ever truncated
     and the cost is linear in the literal's length. Equal is a tie, settled
     to even.
  Through 2.4.10 tier 2 was the answer, rounded once: right on 32,000 random
  literals, wrong on 7,101 of 28,272 built on or beside midpoints. 2.4.11's
  corpus of 60,316 (CPython's correctly rounded `float()` as oracle) has no
  error, on x86_64 and aarch64; the fallback fires only within 2⁻³² ulp of a
  boundary (4 of 29,493 random literals that reach tier 2, all exact ties).
  - Clinger, W. D. (1990). "How to read floating point numbers accurately."
    *ACM SIGPLAN PLDI*, 92–101. doi:10.1145/93542.93557 — the fast path, and
    AlgorithmR's principle: settle the rounding by an exact big-integer
    comparison of the input with the candidate's halfway point.
  - Gay, D. M. (1990). "Correctly Rounded Binary-Decimal and Decimal-Binary
    Conversions." Numerical Analysis Manuscript 90-10, AT&T Bell Laboratories.
    Its `strtod` (netlib `dtoa.c`, later revisions) adds `bigcomp`, which
    compares the input's digits with the decimal digits of the halfway case —
    the shape of `_lit_cmp_mid`.
  - Lemire, D. (2021). "Number parsing at a gigabyte per second." *Software:
    Practice and Experience* 51(8), 1700–1727. doi:10.1002/spe.2984 — the same
    fast-estimate-then-exact-fallback structure, with a 128-bit
    power-of-five table (not adopted: abaco has no 64 × 64 → 128 multiply and
    keeps no ~10 KB table).
  - Simple Decimal Conversion (Go `strconv/decimal.go`, and Nigel Tao's 2020
    write-up of it for Wuffs) was considered and not used: it shifts an
    800-digit buffer and keeps only a "truncated" flag for the rest, where
    streaming the input against the midpoint needs no truncation argument.
  - IEEE 754-2019 §4.3.1, roundTiesToEven — including its rule that a result
    of magnitude at least 2¹⁰²³ · (2 − 2⁻⁵³) = 2¹⁰²⁴ − 2⁹⁷⁰ rounds to ∞.
- **Integer literals in base 16, 8 and 2, and digit separators (2.11.0).** `0x`, `0o` and
  `0b` in either case, when a digit of the base follows; one `_` between two digits.
  The bases' digits make an exact integer, and `_` is passed over by every loop that
  reads digits, the third tier's included.
  - *The Python Language Reference* (3.12), §2.4.5 (integer literals), and PEP 515,
    "Underscores in Numeric Literals" (Brandl and Storchaka, 2016). Two differences: a `_`
    right after the base's letter (`0x_1F`) is not taken, and a badly placed one begins a
    name, since a number before a name is a product here.
- **Literal grammar.** Digits with at most one '.', and an exponent only when
  a digit follows the e/E (and its optional sign): a second '.' ends the
  literal, so `1.2.3` is a parse error rather than 1.23, and `2e` is 2 times
  the constant e. A byte the tokenizer does not recognise is a parse error
  (through 2.4.8 it was skipped, so a pasted `−5+3` with U+2212 was 8).
  The NL layer's `_nl_parse_f64` takes its literal from `_literal`, which puts
  together the two readers the tokenizer uses, `_based_int` and `parse_number`,
  so a literal means the same in a sentence as in an expression.
- **IEEE 754 number parsing** with scientific notation. Significant digits go
  into an exact 18-digit i64 mantissa (the largest count that cannot overflow on
  `mant * 10 + digit`); everything else moves a decimal exponent, so no
  accumulator can wrap at any input length. The literal's own decimal exponent
  and the written exponent are combined and *then* clamped — clamping them
  separately lets a long fraction and a large exponent cancel into the wrong
  magnitude. The clamp is +340 above (10³⁰⁹ is already +Inf) and
  −(340 + 36) below, the headroom of a 36-digit significand, so a clamped
  literal still rounds to 0 exactly as the unclamped one does. Adversarial `1e999…` inputs terminate in bounded
  work.
  - IEEE 754-2019, *Standard for Floating-Point Arithmetic*.
- **Integer exponents via binary exponentiation** — `eval_pow` resolves whole
  exponents by square-and-multiply, O(log |exp|): at most 63 steps for any i64
  exponent, so `2^1000000000000000000` is constant work with no cap needed.
  Since 2.4.9 (`_pow_int_dd`) the running product is a double-double pair
  (Dekker's two-product, below) with a separate binary exponent, renormalised
  to [1, 2) at every step so no intermediate overflows or underflows; a
  negative exponent takes one Newton step on the pair's reciprocal; the result
  is scaled by 2^e once at the end. Against a 50-digit reference over 2990
  cases (including 10^k for k in −323..308) every normal result was correctly
  rounded and one subnormal was 1 ulp off. **Correctly rounded from 2.9.1:** the
  pair's error grows with |n|, so where it could still change the rounding (Ziv's
  test, below), or the result is subnormal, `ganita_f64_pow_cr` answers. Through
  2.9.0, 214 of 120,000 powers chosen to be hard were one unit off. Plain f64 squaring, used through
  2.4.8, doubles its relative error at each step: up to 2.7 × 10⁹ ulp
  (1.0000000001^2⁴⁰), `10^k` disagreed with the literal `1ek`, and a negative
  power that is a representable subnormal came back 0.
  - Knuth, D. E. *The Art of Computer Programming, Vol. 2* (3rd ed.), §4.6.3
    (evaluation of powers; right-to-left binary method).
  - Graillat, S. (2009). "Accurate floating-point product and exponentiation."
    *IEEE Transactions on Computers* 58(7), 994–1000 (the double-double power and
    its error).
  - 2.3.4 instead capped a linear loop at 1024 and handed the tail to
    `exp2(exp · log2|base|)`. That was wrong twice over: the band
    0.5 < |base| < 2 is still changing well past 1024 (so the cap cost up to
    ~493 ulps in a function whose purpose is exactness), and `exp2(log2(+Inf))`
    is NaN, so `(±Inf)^n` silently stopped being ±Inf. See
    `docs/audit/2026-08-13-fix-audit.md` R-1 / P-1.
- **`pow` domain — negative base, non-integer exponent.** The non-integer branch
  is `ganita_f64_pow_cr` (2.9.0; `exp2(exp · log2|base|)` through 2.8.0). `x^y` for real `x < 0` and
  non-integer `y` has **no real value** — the principal complex root
  `|x|^y · e^(iπy)` is off the real line for every non-integer `y` — so
  returning the magnitude's root is a wrong answer, not an approximate one.
  The branch returns a quiet NaN.
  - IEEE 754-2019, *Standard for Floating-Point Arithmetic*, §9.2 (`pow`:
    qNaN for a negative base with a finite non-integer exponent).
  - ISO/IEC 9899:1999 (C99), Annex F.9.4.4 (F.10.4.4 in C11) — the same domain rule. Its
    non-finite rows are a separate matter and are cited below.
  - Chosen over an `ABACO_ERR_MATH` evaluator error for internal consistency:
    `sqrt(-1)` already yields NaN, and `pow(x, 0.5)` is the same operation.
    `ABACO_ERR_MATH` in `src/eval.cyr` guards integer domains only.
  - Through 2.4.2 the guard was missing: `(-2)^0.5` returned `+√2` and
    `(-8)^(1/3)` returned `+2`, both with `eval_err = NONE`.
- **`pow` non-finite operands — the C99 special-value table.** A non-finite
  operand is *not* a domain error: `pow` is defined on the extended reals by
  continuity, and the answers are finite infinities and zeros, not NaN. The
  non-integer branch answers the table explicitly before it calls
  `ganita_f64_pow_cr`. These operands never reach the exact integer path:
  `abaco_f64_to_i64` refuses ±∞ and NaN. (Through 2.8.0 the branch was
  `exp2(exp · log2|base|)`, which cannot give these rows: ∞·0 is NaN, and through
  Cyrius 6.6.0 `f64_exp2` was NaN for every non-finite argument.)
  - ISO/IEC 9899:1999 (C99), Annex F.9.4.4 (F.10.4.4 in C11) — the normative table.
    `pow(x, ±∞)` splits on |x| against 1: `+∞` when the exponent's sign agrees
    with |x| > 1, `+0` when it does not. `pow(±∞, y)` splits on the sign of y.
    `pow(-1, ±∞) = 1` and `pow(+1, y) = 1` for every y, NaN included, are
    listed ahead of the NaN-propagation row, as is `pow(x, ±0) = 1`.
  - IEEE 754-2019 §9.2 — `pow` is one of the recommended operations; the same
    special values, with `pow(-1, ±∞) = 1` justified as a limit of magnitude:
    the modulus is 1 for every exponent along the way, so it converges even
    though the sign does not.
  - Why the `pow(-∞, y)` odd-integer rows (`-∞` for odd y > 0, `-0` for odd
    y < 0) need no code in that branch: an odd integer has magnitude below
    2⁵³, since every f64 at or above 2⁵³ has an ulp of 2 or more and is
    therefore even. 2⁵³ is far inside i64, so an odd-integer exponent always
    survives the round-trip and takes the integer path, where the sign follows
    from the multiplication chain. What reaches the non-integer branch is a
    non-integer or an even integer too large to round-trip — hence
    `(-∞)^1e300 = +∞`, on the even row.
  - Goldberg, D. (1991). "What Every Computer Scientist Should Know About
    Floating-Point Arithmetic," *ACM Computing Surveys* 23(1), §"Infinity" —
    on why closing these cases with infinities rather than NaN is what makes
    ∞ arithmetic useful rather than merely defined.
  - Through 2.4.2 all six of `(-∞)^±2.5`, `(-2)^±∞` and `(-0.5)^±∞` returned
    NaN with `eval_err = NONE`, as did `1^±∞` and `1^NaN`. Same underlying
    `f64_exp2` fact as the 2.3.4 `(±∞)^n` regression above, which binary
    exponentiation closed for integer exponents only.
- **Decimal scaling — error-compensated (double-double).** The scale factor
  10^k is carried as a two-term (hi, lo) pair giving ~106 bits of significand,
  built with Dekker's error-compensated product; the 18-digit mantissa is split
  the same way, since it exceeds f64's exact-integer limit of 2⁵³ and would
  otherwise spend the last ulp before scaling even begins. Since 2.4.11 this is
  the certified estimate of the correctly rounded literal entry above, not the
  answer itself (through 2.4.10: within 1 ulp, wrong only near midpoints).
  - Dekker, T. J. (1971). "A floating-point technique for extending the
    available precision." *Numerische Mathematik*, 18(3), 224–242.
    doi:10.1007/BF01397083 (the splitting and two-product algorithms).
    Implemented as `_two_product(a, b): (f64, f64)` — a genuine two-valued
    function since 2.4.1, on the Cyrius 6.5.21 tuples abaco proposed for it.
  - Clinger, W. D. (1990). "How to read floating point numbers accurately."
    *ACM SIGPLAN PLDI*, 92–101. doi:10.1145/93542.93557 — source of the fast
    path: when the mantissa is below 2⁵³ and |exponent| ≤ 22 both operands are
    exact in f64, so a single multiplication is provably correctly rounded and
    no compensation is needed.
  - IEEE 754-2019 §3.3 (the exactly-representable decimal range).
- **tan (`ganita_f64_tan_cr` from 2.9.0; the stdlib `f64_tan` 2.5.0–2.8.0; abaco's
  own `_eval_tan` 2.4.10–2.4.13)** — of the last two:
  fdlibm 5.3 `s_tan.c` + `k_tan.c` (FreeBSD
  msun): Cody–Waite / Payne–Hanek reduction by the stdlib's own fdlibm port
  `_f64_rem_pio2` (`lib/math.cyr`), then a 13-term odd minimax polynomial on
  [−π/4, π/4], folding |x| ≥ 0.6744 onto π/4 − x, and −1/tan for odd quadrants
  with the division error compensated. Measured: ≤ 1 ulp, correctly rounded at
  97.6% of 30,008 points against mpmath (sin/cos division: ≤ 2 ulp, 69.7%).
  - Sun Microsystems fdlibm 5.3 (1993), `k_tan.c` (T[0..12], pio4, pio4lo).
- **n! (`_eval_factorial`, 2.4.10)** — exact i64 product to 20!, then a
  double-double product (Dekker 1971) over chunks of consecutive factors whose
  product stays below 2^53, rounded once; every n ≤ 170 matches the exact value.
- **mean (`_eval_mean`, 2.6.0)** — correctly rounded in every case, ties and
  subnormal results included. The sum is kept exactly as an expansion of
  non-overlapping partials (Shewchuk's GROW-EXPANSION with zero elimination,
  the algorithm of Python's `math.fsum`). q = round(S) / n is within about an
  ulp. The remainder R = S − q·n is formed exactly: n ≤ 32 has at most 6
  significant bits, so q's top 27 significant bits times n, and the rest of q
  times n, are each exact. q then steps to its neighbour while 2|R| > n·|q′ − q|,
  decided exactly as an expansion, with ties to even.
  - **Overflow.** When a partial sum overflows (2.7.0), every argument is
    split exactly as x = 2ᵏa + b: a = x·2⁻ᵏ rounded, and b = x − 2ᵏa, which
    lies on the 2⁻¹⁰⁷⁴ grid. Σb is then one exact double B, and
    S = 2ᵏA + B exactly.
    - A small A unscales exactly, and the mean finishes on the true grid.
    - Otherwise every sign the rounding needs, sign(2ᵏX + y), is taken
      exactly.

    2.6.0 rounded on the scaled grid instead: 619 of 10,000 overflowing means
    were wrong, up to 31 ulp, and the answer depended on the argument order.
  - **History.** 2.4.10–2.5.2 used a Neumaier-compensated sum of arguments
    scaled into [1, 2). The 2.6.0 review found 292 of 20,000 random means
    wrong, some by everything: a 7.6e120 mean came back 0.
  - **Checked:** 420,000 means in seven sets, and 80,000 adversarial
    overflowing ones, all exact.
  - Shewchuk, J. R. (1997). "Adaptive precision floating-point arithmetic and
    fast robust geometric predicates." *Discrete & Computational Geometry* 18,
    305–363. doi:10.1007/PL00009321
- **Sample variance (`_eval_spread`; `stddev` / `stdev`, and `svar`, `sstdev` from
  2.10.0)** — with V = Σ(x − x̄)², `stddev` is √(V/n), the population form, `svar`
  V/(n − 1) and `sstdev` √(V/(n − 1)), the sample's. They work on arguments scaled so
  that max |x| lies in [1, 2), so neither the deviations nor their squares overflow
  or underflow.
  - **2.10.0: correctly rounded.** V stays a pair of f64s through the division (whose
    remainder is exact) and one Newton step for the square root. With u = 2⁻⁵³ and
    n ≤ 32 its relative error is below 2⁻⁹³:
    - a deviation is within 4u² of itself: x − m̂ is an exact two-sum, and only where
      it needs both parts, and is then no less than half of m̂, does taking off the
      mean's low part round;
    - the compensated sum adds at most n²u²/2, and the rounded Σd at most n²u² through
      the correction (Σd)²/n;
    - the mean's own error is the same in every deviation, and (Σd)²/n takes it out.

    The result is rounded with 2⁻⁸⁸ of slack each way (Ziv's test, below). Where the
    two differ, or the result is subnormal, it comes from exact fractions
    (`src/real.cyr`), about once in 2³⁴ random calls and always for a tie. The
    `stddev` of 2.9.1 was one unit off for 15 to 18 % of ordinary data.
  - **2.6.0:** the corrected two-pass sum Σd² − (Σd)²/n. The uncorrected form
    of 2.4.10–2.5.2 was off by up to 443,769 ulp.
  - **2.7.0:**
    - the mean is a double-double, from the exact sum and its exact
      remainder;
    - each deviation is an exact two-sum, less the low part, renormalised and
      squared as a double-double (Dekker's two-product);
    - Σd² is compensated.

    Three roundings were left until 2.10.0 (the sum, the division, the square
    root), up to 1.5 ulp. 2.6.0 was 57–89 ulp off on data spread less than an ulp
    of the mean.
  - Knuth, D. E. (1997). *The Art of Computer Programming*, vol. 2, 3rd ed.,
    §4.2.2 (two-sum).
  - Dekker, T. J. (1971). "A floating-point technique for extending the
    available precision." *Numer. Math.* 18, 224–242 (two-product).
  - Chan, T. F., Golub, G. H. & LeVeque, R. J. (1983). "Algorithms for
    computing the sample variance: analysis and recommendations." *The
    American Statistician* 37(3), 242–247.
  - Neumaier, A. (1974). "Rundungsfehleranalyse einiger Verfahren zur Summation
    endlicher Summen." *ZAMM* 54, 39–51 (the compensated sum).
  - Higham, N. J. (2002). *Accuracy and Stability of Numerical Algorithms*,
    2nd ed., SIAM, §1.9 (two-pass variance) and ch. 4 (summation).
- **Correctly rounded functions (2.9.0).** `sin`, `cos`, `tan`, `exp`, `ln`,
  `log2`, `log` / `log10`, `asin`, `acos`, `atan`, `atan2`, `tanh`, `x^y` with a
  non-integer y and from 2.10.0 `hypot` are ganita's `ganita_f64_*_cr` (Cyrius 6.7.19
  and later), and `cbrt` its `ganita_f64_cbrt`: the f64 nearest to the exact result, so
  the same bits on every target. Their sources are in ganita's own `docs/sources.md`. `sinh`, `cosh`, `asinh`, `acosh` and `atanh`
  have no such function there and go through exact real arithmetic, below.
  Through 2.8.0 up to half of the results were one unit off, `x^y` was up to
  302 ulp off, and eleven functions gave other bits on aarch64 than on x86_64.
- **Angle conversion (`_eval_angle`, 2.9.0).** `deg` is x·(180/π) and `rad`
  x·(π/180), rounded once. The factor is a pair of f64s: the nearest one and the
  one nearest to what that leaves (relative error 2.9·10⁻³³ and 7.7·10⁻³⁴). The
  product with x is a double-double (Dekker's two-product). Where its error could
  still change the rounding, the value comes from exact real arithmetic.
  - Ziv, A. (1991). "Fast evaluation of elementary mathematical functions with
    correctly rounded last bit." *ACM Transactions on Mathematical Software*
    17(3), 410–423 — the rounding test, and a second, more precise pass when it
    fails.
- **Linear interpolation (`_eval_lerp`, 2.10.0)** — a + t·(b − a) of the exact
  numbers, rounded once: `lerp(a, b, 0)` is a, `lerp(a, b, 1)` is b, and nothing
  overflows on the way. t·a and t·b are exact two-products (Dekker 1971, above), and
  a + tb − ta an exact expansion of them (Shewchuk 1997, above). Exponents so far
  out that a product would not be exact go to exact fractions.
- **Logarithm to any base (`_eval_log`, 2.10.0)** — `log(x, b)` is ln x/ln b, by
  `log2` and `log10` for the bases 2 and 10. It is an integer or a fraction exactly
  where x^q = b^p; for rationals it is otherwise transcendental, so never a tie
  between two f64s, and the loop at a rising precision ends.
  - Gelfond–Schneider (1934), in Baker (1975), below, ch. 2.
- **Floored modulo, exact (`_eval_mod`)** — `%`, and `mod(a, b)` from 2.10.0, follow
  `a − ⌊a/b⌋·b`
  (the result takes b's sign) but is computed by binary long division: each
  step subtracts the largest |b|·2^k ≤ r, and that subtraction is exact by
  Sterbenz's lemma, so the remainder is exact for every finite pair. Through
  2.4.8 the formula itself was evaluated, so `2^60 % 10` was 0 (exact: 6). A
  finite `a % ±∞` is the floored limit: a when a is 0 or shares b's sign,
  else b (Python agrees; it was NaN).
  - Sterbenz, P. H. (1974). *Floating-Point Computation*, Prentice-Hall
    (Sterbenz's lemma: y/2 ≤ x ≤ 2y ⇒ x − y is exact). Here t = |b|·2^k is
    the largest such multiple ≤ r, so r/2 < t ≤ r.
  - Knuth, *TAOCP Vol. 1* (3rd ed.), §1.2.4 (x mod y = x − y⌊x/y⌋).
- **Integer arguments (`_int_arg`)** — the evaluator's integer functions
  (`factorial`/`!`, `isprime`, `nextprime`, `prevprime`, `totient`, `fib`,
  `gcd`, `lcm`, `binomial`, `perm`) take an argument only when it is an integer
  inside i64; a fraction, NaN or ±∞ is `ABACO_ERR_MATH` (`isprime` answers 0, and
  from 2.10.0 the factorial of a fraction is Γ(x + 1)). Through 2.4.8 a fraction was
  truncated silently: `3.9!` was 6.
- **No totient domain cap (2.5.2)** — through 2.5.1 the evaluator refused
  `totient(n)` past 10¹² (`ABACO_TOTIENT_MAX`), because φ(n) trial-divided to
  √n. With Pollard–Brent rho any i64 takes a few milliseconds at most, so the
  cap is gone; `factorial` (170) and `fibonacci` (92) keep theirs, which are
  where the result stops fitting.
- **Checked f64 → i64 conversion (`abaco_f64_to_i64`, `src/core.cyr`)** — an
  integer domain is decided by range, `-2^63 ≤ x < 2^63`, using two ordered
  comparisons (both false for NaN), never by what an out-of-range conversion
  returns. No standard fixes that value, and Cyrius changed it at 6.6.8 — from
  the x86 "integer indefinite" `0x8000000000000000` to saturation by sign with
  NaN → 0.
  - ISO/IEC 9899:2011 (C11) §6.3.1.4 ¶1 (an unrepresentable integral part is
    undefined behaviour) and Annex F.4 (infinite, NaN or out-of-range: the
    result is unspecified, and "invalid" is raised).
  - IEEE 754-2019 §5.8 — `convertToInteger` signals invalid for NaN, infinite
    and out-of-range operands; it does not specify the delivered integer.
  - Intel® 64 and IA-32 Architectures SDM, Vol. 2, `CVTTSD2SI` — returns the
    integer indefinite `80000000_00000000H` when the invalid exception is
    masked.
- **LaTeX text (`Value_to_latex`, `src/core.cyr`)** — the ten characters TeX reads
  as commands are escaped, so that a text value is typeset as written.
  - Lamport, L. (1994). *LaTeX: A Document Preparation System*, 2nd ed.,
    Addison-Wesley, §2.2.1.
- **Integer results must fit i64.** `binomial` / `choose` use
  `abaco_binomial` (see Number theory), which refuses a negative argument or a
  result past i64. `lcm` tests
  `a / gcd(a, b) ≤ ⌊i64_MAX / b⌋` before forming `(a / gcd) · b`, which for
  positive operands is exactly the condition that the product fits.
  - Knuth, *TAOCP Vol. 2* (3rd ed.), §4.5.2 — `lcm(u, v) = u·v / gcd(u, v)`.

## Exact real arithmetic — `src/real.cyr`

`Evaluator_eval_exact`, and in `Evaluator_eval` five hyperbolics, Γ, ln |Γ|, erf, erfc,
the logarithm to any base, and whatever a fast form leaves open. What was decided
and what it refuses: [ADR 0005](adr/0005-exact-evaluation.md) and
[0006](adr/0006-special-functions.md). First written for
muharrir (`scripts/oracle/exact/`), same author and licence.

- **Balls** — a midpoint and a radius, each step's radius bounded from its
  operands' and the working precision; and **a rising precision until both ends
  round alike**.
  - van der Hoeven, J. (2010). "Ball arithmetic." *Logical Approaches to Barriers
    in Computing and Complexity*, 179–208.
  - Johansson, F. (2017). "Arb: efficient arbitrary-precision midpoint-radius
    interval arithmetic." *IEEE Transactions on Computers* 66(8), 1281–1292.
  - Ziv (1991), above.
- **A limit on the work (2.9.1).** Each limb product, quotient step and gcd round
  is counted, and at 2·10⁹ the evaluation stops with `ABACO_ERR_UNDECIDED`, about
  2 s of a present-day core. It is a count and not a clock, so the same text gets
  the same answer on every machine.
- **No method decides equality** for these expressions, so there is a stated
  convention and `ABACO_ERR_UNDECIDED`.
  - Richardson, D. (1968). "Some undecidable problems involving elementary
    functions of a real variable." *Journal of Symbolic Logic* 33(4), 514–520.
- **Naturals** in 28-bit limbs: division is algorithm D, powers are binary. The
  square root is Newton's iteration on integers, each step on twice as many of the
  number's first bits as the one before (2.9.1), so that all of them cost about as
  much as the last. The gcd is Lehmer's: Euclid's quotients from the first 60 bits
  of both numbers for as long as those bits decide them, about 28 bits of the
  numbers a round.
  - Knuth, D. E. *TAOCP Vol. 2* (3rd ed.), §4.3.1 (algorithm D), §4.5.2
    (algorithm L), §4.6.3 (powers).
  - Lehmer, D. H. (1938). "Euclid's algorithm for large numbers." *American
    Mathematical Monthly* 45(4), 227–233.
  - Dickinson, M. The integer square root of CPython (3.8 and later),
    `Modules/mathmodule.c`, `math_isqrt`; its comment has the proof that each step
    is within 1 of the root.
- **π** by Machin's formula, π/4 = 4·arctan(1/5) − arctan(1/239) (J. Machin,
  1706), and ln 2 = 18·artanh(1/26) − 2·artanh(1/4801) + 8·artanh(1/8749), which is
  the identity (27/25)⁹·(4800/4802)·(8750/8748)⁴ = 2. **Exponential, sine, cosine
  and arctangent** by argument reduction and the Taylor series, the logarithm by
  the one of artanh, each with the tail's bound in the radius; the hyperbolics and
  their inverses from those. `_eval_hyper`'s loop at a rising precision ends: at an
  algebraic argument other than the ones answered first, the value is
  transcendental (Hermite–Lindemann), so it is never a tie between two f64s.
  - Baker, A. (1975). *Transcendental Number Theory*, Cambridge University Press,
    ch. 1.
  - Brent, R. P. & Zimmermann, P. (2010). *Modern Computer Arithmetic*, Cambridge
    University Press, ch. 4.
- **Cube root and hypot (2.10.0).** ∛ of a natural is Newton's iteration from above
  on integers, begun with the root of its first bits, and exact for a cube; `hypot` is
  the square root of an exact sum. ∛x of an f64 x is never a tie: a number half-way
  between two f64s has 54 significant bits, and its cube more than an f64 holds.
  `hypot` may be one, and is then a fraction and rounds to even.
  - Cohen (1993), above, §1.7 (algorithm 1.7.1, the iteration for the square root).
- **Γ and ln |Γ| (2.10.0)** by Stirling's series,
  ln Γ(X) = X(ln X − 1) + ½ ln(2π/X) + Σ (−1)^(k−1)·|B₂ₖ|/(2k(2k − 1)X^(2k−1)), at an
  X ≥ prec/4 + 2 that is x, or x + n with Γ(x) = Γ(X)/(x(x + 1)⋯(x + n − 1)). For
  X > 0 the sum leaves out less than its next term. A negative x is reflected,
  Γ(x)Γ(1 − x) = π/sin(πx), with x's distance to the nearest integer taken off exactly
  before the sine, so that nothing is lost next to a pole.
  - NIST Digital Library of Mathematical Functions, §5.5(ii) (5.5.3, reflection),
    §5.11(i) (5.11.1, Stirling's series) and §5.11(ii) (its remainder).
  - **Bernoulli numbers** from the tangent numbers, B₂ₖ = (−1)^(k−1)·2k·Tₖ/(4ᵏ(4ᵏ − 1))
    (DLMF 24.15.4), which are integers and come from additions and small products.
    The coefficients are made once per evaluator and precision.
    - Brent, R. P. & Harvey, D. (2013). "Fast computation of Bernoulli, tangent and
      secant numbers." *Computational and Analytical Mathematics*, Springer, 127–142
      (arXiv:1108.0286), algorithm TangentNumbers.
- **erf and erfc (2.10.0)** by erf x = (2x/√π)·e^(−x²)·Σ (2x²)ᵏ/(2k + 1)!!, all of whose
  terms are positive, with e^(−x²) more bits for 1 − erf x; and from x² ≈ 0.7·prec on
  by the asymptotic series erfc x = e^(−x²)/(x√π)·Σ (−1)ᵏ(2k − 1)!!/(2x²)ᵏ, whose
  remainder is below the first term left out.
  - DLMF 7.6.2, 7.12.1 and §7.12(i).
- **No proof that Γ or erf is never a tie** between two f64s at an f64 argument is
  known, except where they are answered first. Past the most bits the exact evaluator
  uses, `_eval_by_real` therefore takes one for a tie, by that evaluator's convention.
  None has been met.
- **tan at a pole** is ±∞ by the sign of the sine: IEEE 754-2019 §9.2, tanPi.
- **isprime past i64** — the strong test to the first 13 prime bases proves n
  prime below 3317044064679887385961981. A failed test proves n composite at any
  size.
  - Sorenson, J. & Webster, J. (2017). "Strong pseudoprimes to twelve prime
    bases." *Mathematics of Computation* 86(304), 985–1003.
- **Checked** against Python integers and MPFR 4.2 at 12,000 bits; the functions of
  2.10.0 against Python fractions and mpmath at 1,200 to 3,000 bits.

## Natural language, history, currency — `src/ai.cyr`

- **History JSON.** `to_json` escapes `"`, `\` and every byte U+0000–U+001F
  (as `\b \f \n \r \t` or `\u00XX`); `from_json` decodes all of RFC 8259's
  escapes, `\uXXXX` surrogate pairs included, to UTF-8, and refuses an unknown
  escape, a lone surrogate or `\u0000` (a cstring cannot hold NUL).
  - RFC 8259 (2017), *The JavaScript Object Notation (JSON) Data Interchange
    Format*, §7 (strings) and §8.1 (UTF-8).
  - RFC 3629 (2003), *UTF-8*, §3 (encoding).
  - RFC 2781 (2000), *UTF-16*, §2.2 (decoding a surrogate pair:
    0x10000 + (hi − 0xD800)·0x400 + (lo − 0xDC00)).
- **Ring buffer.** `CalcHistory` keeps max_entries slots and a head index;
  entry i (0 = oldest) is slot (head + i) mod len — O(1) per push.
  - Knuth, *TAOCP Vol. 1* (3rd ed.), §2.2.2 (sequential allocation, circular
    queues).
- **U+2212 MINUS SIGN** (UTF-8 E2 88 92) is mapped to ASCII `-` by `nl_parse`:
  it is the minus of typeset text (Unicode code chart *Mathematical Operators*,
  U+2200–U+22FF).
- **HTTPS currency fetch (2.4.12, opt-in `-D ABACO_TLS`).** The transport is
  Cyrius `lib/tls.cyr`'s native backend, which offers TLS 1.3 only unless a
  ctx is pinned to 1.2 (abaco does not pin it, so a TLS 1.2-only server is
  refused); abaco adds the URL, request and response framing around it and
  refuses the libssl backend.
  - RFC 8446 (2018), *The Transport Layer Security (TLS) Protocol Version 1.3*
    — §6.1 (closure alerts: `close_notify`), §4.4.3 (CertificateVerify).
  - RFC 5246 (2008), *The TLS Protocol Version 1.2* — §7.2 (alert protocol;
    cited for the alert taxonomy lib/tls.cyr reports, not because the fetch
    speaks 1.2).
  - RFC 9525 (2023), *Service Identity in TLS* (obsoletes RFC 6125) — the
    server's identity is the requested host, matched against the
    certificate's DNS-ID (dNSName) or IP-ID (iPAddress) subjectAltName;
    the native backend enforces it (libssl's did not through Cyrius 6.6.12,
    which is why abaco first refused that backend). §6.4 (RFC 6125 §6.2.1
    before it): an IP-address reference identity matches an iPAddress entry
    only — never a dNSName, and a wildcard never matches an IP. Through
    Cyrius 6.6.12 the native `_tn_cert_san_match` also tried an IP-literal
    host against every dNSName, so abaco 2.4.12–2.4.13 re-checked the
    verified leaf for an IPv4 literal itself (`_ccy_cert_ip_san`, a DER walk
    of RFC 5280 §4.1 / §4.2.1.6 under X.690 §8.1); from 6.6.13 lib/tls.cyr
    holds to §6.4 and 2.5.0 dropped the walk (cyrius issue
    `2026-10-01-tls-ip-literal-dnsname.md`).
  - RFC 8446 §5: a TLS 1.3 peer may receive an unprotected
    ChangeCipherSpec only between the first ClientHello and the peer's
    Finished; otherwise it MUST abort (`unexpected_message`). Through Cyrius
    6.6.12 `_tn_sock_read_record_skip_ccs` skipped any number of them, in the
    handshake and after it, and its reads had no deadline; from 6.6.13 one
    out of place is `TLS_ERR_PROTOCOL`. abaco bounds every step at 10 s and
    the whole fetch at 30 s (cyrius issue
    `2026-10-01-tls-native-no-deadline.md`).
  - The deadline's mechanics. From 2.5.0, lib/tls.cyr's `tls_set_deadline`
    (Cyrius 6.6.13): an absolute deadline on CLOCK_MONOTONIC, honoured by
    waiting for the socket with the time left — poll(2), WSAPoll on Windows
    — before every read and write; abaco re-arms it before each step at
    min(now + 10 s, the fetch's deadline). The connect is a non-blocking
    connect(2) polled for writability (`net_connect_nb`). Through 2.4.13 a
    watchdog thread per fetch waited on futex(2) and, at the deadline, shut
    the socket's read side (shutdown(2) `SHUT_RD`) and dup2(2)'d `/dev/null`
    over it.
  - RFC 6066 (2011), *TLS Extensions*, §3 (Server Name Indication, set from
    the host).
  - RFC 5280 (2008), *Internet X.509 PKI Certificate and CRL Profile*, §6
    (path validation to a trust anchor — the system store, or the cache's CA
    file in its place).
  - RFC 9110 (2022), *HTTP Semantics* — §8.6 (Content-Length: 1*DIGIT; a
    list or differing values are invalid), §6.4 (content and its length),
    §15.4 (3xx: abaco follows no redirect), §7.2 (Host carries the port when
    it is not the scheme's default), §7.1 (the target excludes a fragment), §5.5
    (CR, LF and NUL in a field value are invalid).
  - RFC 9112 (2022), *HTTP/1.1* — §6.1 (no Transfer-Encoding in answer to an
    HTTP/1.0 request), §6.3 (message body length), §5.1 (no whitespace
    between field name and colon), §5.2 (obs-fold), §2.2 (bare CR / LF).
  - RFC 1945 (1996), *Hypertext Transfer Protocol — HTTP/1.0* — the request
    abaco sends (`GET <path> HTTP/1.0`, `Host`, `Connection: close`).
  - RFC 3986 (2005), *URI: Generic Syntax*, §3.2 (authority: userinfo, host,
    port — abaco accepts a reg-name or IPv4 host only, no userinfo).
  - RFC 1035 (1987), *Domain Names*, §2.3.4 (a name is at most 255 octets on
    the wire, 253 characters as text — abaco's host bound).
  - RFC 6761 (2013), *Special-Use Domain Names*, §6.3 (`.localhost` resolves
    to loopback — a test host name not in the fixture SAN) and §6.4
    (`.invalid` — the fixture certificate issued for the wrong name).
  - Why Content-Length is required: through Cyrius 6.6.12 lib/tls.cyr's
    native read returned 0 for any alert, fatal or `close_notify` alike, so
    end-of-stream could not vouch for a complete body (cyrius issue
    `2026-09-30-tls-client-memory-and-alert-gaps.md`, (c); from 6.6.13 a
    fatal alert is `TLS_ERR_ALERT`). The rule stays: it is what proves the
    body whole.
  - Why `abaco_tls_init()`: cyrius issue
    `2026-09-30-tls-first-use-thread-race.md` (sigil's check-then-set table
    builders through 3.13.5, and sigil ADR 0007's main-thread prewarm
    contract). From 2.5.0 the warm is lib/tls.cyr's `tls_init_main()`.

## Constants

| Constant | Value | Source |
|----------|-------|--------|
| A4 frequency | 440.0 Hz | ISO 16:1975 |
| C0 frequency | 16.351597831287414 Hz | 12-TET: 440 / 2^(57/12), MIDI note 12 |
| Semitones/octave | 12 | 12-TET |
| Cents/octave | 1200 | Ellis (1885) |
| MR witness bound | ψ₁₂ = 318665857834031151167461 ≈ 3.187 × 10²³ | Sorenson & Webster (2017); OEIS A014233 |
| 1 lb | 0.45359237 kg (exact) | 1959 yard-and-pound agreement |
| 1 US gallon | 3.785411784 L (exact) | 231 in³ |
| g₀ | 9.80665 m/s² (exact) | 3rd CGPM (1901) |
