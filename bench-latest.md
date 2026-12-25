# Benchmark Results — Last 3 Runs

| Benchmark | 26-12-24 (9367838-dirty) | 26-12-24 (dcb70a6-dirty) | 26-12-25 (95f43cc-dirty) |
|-----------|------|------|------|
| is_prime_small | 282 ns | 382 ns | 414 ns |
| is_prime_large | 1.97 us | 2.85 us | 2.77 us |
| next_prime | 531 ns | 877 ns | 797 ns |
| factor_small | 123 ns | 340 ns | 200 ns |
| factor_large | 3.87 us | 4.80 us | 4.74 us |
| totient | 69 ns | 89 ns | 86 ns |
| factor_semiprime62 | 680.15 us | 1.02 ms | 1.04 ms |
| totient_semiprime62 | 683.15 us | 1.01 ms | 1.13 ms |
| mod_inverse | 33 ns | 43 ns | 52 ns |
| jacobi | 178 ns | 192 ns | 194 ns |
| crt3 | 155 ns | 182 ns | 188 ns |
| mobius | 3.79 us | 4.14 us | 4.49 us |
| sum_divisors | 3.81 us | 4.30 us | 4.92 us |
| carmichael | 3.86 us | 4.37 us | 4.62 us |
| primitive_root | 29.57 us | 34.66 us | 37.71 us |
| iroot3 | 177 ns | 235 ns | 258 ns |
| is_perfect_power | 388 ns | 511 ns | 595 ns |
| fibonacci | 97 ns | 152 ns | 192 ns |
| abaco_binomial | 147 ns | 173 ns | 183 ns |
| poly_blep_mid | 9 ns | 14 ns | 54 ns |
| poly_blep_edge | 11 ns | 17 ns | 21 ns |
| angular_frequency | 5 ns | 8 ns | 10 ns |
| sanitize_finite | 5 ns | 8 ns | 9 ns |
| sanitize_nan | 5 ns | 8 ns | 9 ns |
| hypot | 13 ns | 25 ns | 27 ns |
| lerp | 6 ns | 9 ns | 12 ns |
| clamp | 6 ns | 10 ns | 13 ns |
| round | 8 ns | 13 ns | 16 ns |
| sqrt | 3 ns | 5 ns | 6 ns |
| abs | 4 ns | 5 ns | 6 ns |
| amplitude_to_db | 49 ns | 49 ns | 49 ns |
| db_to_amplitude | 21 ns | 33 ns | 42 ns |
| db_gain_factor | 20 ns | 32 ns | 32 ns |
| midi_to_freq | 39 ns | 43 ns | 45 ns |
| freq_to_midi | 33 ns | 38 ns | 42 ns |
| pitch_class | 63 ns | 81 ns | 83 ns |
| time_constant | 35 ns | 67 ns | 69 ns |
| pan_center | 47 ns | 91 ns | 98 ns |
| crossfade_mid | 48 ns | 90 ns | 88 ns |
| window_hann | 45 ns | 66 ns | 68 ns |
| window_hann_periodic | 45 ns | 65 ns | 67 ns |
| window_hamming | 40 ns | 64 ns | 68 ns |
| window_hamming_periodic | 45 ns | 64 ns | 67 ns |
| window_blackman | 65 ns | 104 ns | 117 ns |
| window_blackman_periodic | 69 ns | 102 ns | 117 ns |
| window_kaiser | 212 ns | 320 ns | 423 ns |
| window_kaiser_periodic | 216 ns | 422 ns | 344 ns |
| window_nuttall | 111 ns | 151 ns | 171 ns |
| window_blackman_harris | 112 ns | 173 ns | 171 ns |
| window_flattop | 135 ns | 197 ns | 251 ns |
| window_bartlett | 10 ns | 15 ns | 19 ns |
| window_tukey | 63 ns | 78 ns | 83 ns |
| window_gaussian | 48 ns | 66 ns | 68 ns |
| window_enbw_1024 | 11.60 us | 18.36 us | 22.69 us |
| window_scalloping_1024 | 69.13 us | 104.49 us | 121.45 us |
| biquad_design_peak | 142 ns | 230 ns | 225 ns |
| biquad_response | 224 ns | 302 ns | 319 ns |
| biquad_process_256 | 1.92 us | 2.69 us | 2.71 us |
| fft_twiddles_1024 | 5.55 us | 7.83 us | 8.71 us |
| fft_ifft_1024 | 98.92 us | 164.13 us | 215.00 us |
| rfft_1024 | 37.13 us | 45.91 us | 58.49 us |
| rfft_irfft_1024 | 60.42 us | 100.67 us | 116.28 us |
| stft_frame_1024 | 34.92 us | 53.97 us | 64.09 us |
| magnitude_spectrum_513 | 6.51 us | 11.56 us | 12.06 us |
| power_spectrum_513 | 799 ns | 1.23 us | 1.39 us |
| category_name | 6 ns | 9 ns | 9 ns |
| category_from_str | 189 ns | 284 ns | 420 ns |
| value_integer | 12 ns | 38 ns | 25 ns |
| value_as_f64 | 38 ns | 64 ns | 65 ns |
| sanitize_4096 | 11.55 us | 18.82 us | 24.83 us |
| poly_blep_4096 | 26.31 us | 40.18 us | 56.96 us |
| hypot_4096 | 25.26 us | 49.28 us | 50.81 us |
| sqrt_4096 | 10.33 us | 12.20 us | 14.15 us |
| round_4096 | 24.91 us | 41.80 us | 54.57 us |
| simd_add_4096 | 1.82 us | 2.99 us | 3.45 us |
| simd_mul_4096 | 1.83 us | 3.14 us | 3.48 us |
| simd_sub_4096 | 1.81 us | 2.30 us | 3.46 us |
| simd_mac_4096 | 9.42 us | 16.59 us | 19.75 us |
| simd_div_4096 | 2.71 us | 3.15 us | 4.62 us |
| simd_sqrt_4096 | 5.24 us | 5.92 us | 6.03 us |
| simd_abs_4096 | 1.40 us | 3.04 us | 3.28 us |
| kaiser_fill_1024 | 53.42 us | 78.68 us | 84.25 us |
| kaiser_periodic_fill_1024 | 54.08 us | 78.16 us | 82.36 us |
| addition | 185 ns | 341 ns | 408 ns |
| mixed_ops | 249 ns | 478 ns | 575 ns |
| parentheses | 314 ns | 596 ns | 690 ns |
| division | 183 ns | 336 ns | 423 ns |
| eval_sqrt | 342 ns | 613 ns | 738 ns |
| sin | 427 ns | 724 ns | 957 ns |
| log2 | 362 ns | 642 ns | 986 ns |
| pow | 706 ns | 1.09 us | 1.61 us |
| min | 403 ns | 731 ns | 928 ns |
| lcm | 478 ns | 865 ns | 1.03 us |
| choose | 517 ns | 949 ns | 1.09 us |
| tan | 460 ns | 783 ns | 929 ns |
| mean8 | 1.08 us | 1.88 us | 2.19 us |
| stddev8 | 1.60 us | 2.81 us | 3.23 us |
| mean_ovf | 4.57 us | 6.40 us | 7.54 us |
| factorial170 | 1.39 us | 2.14 us | 2.63 us |
| mixed_ops_funcs | 795 ns | 1.31 us | 1.53 us |
| nested_parens | 744 ns | 1.35 us | 1.61 us |
| trig_chain | 991 ns | 1.75 us | 2.03 us |
| long_addition | 726 ns | 1.35 us | 1.53 us |
| eval_exp | 362 ns | 620 ns | 742 ns |
| eval_ln | 376 ns | 640 ns | 760 ns |
| eval_log10 | 416 ns | 700 ns | 838 ns |
| eval_powf | 337 ns | 540 ns | 661 ns |
| eval_asin | 473 ns | 775 ns | 935 ns |
| eval_atan | 463 ns | 743 ns | 916 ns |
| eval_atan2 | 543 ns | 904 ns | 1.10 us |
| eval_sinh | 11.45 us | 17.64 us | 22.88 us |
| eval_tanh | 458 ns | 772 ns | 883 ns |
| eval_asinh | 13.17 us | 20.32 us | 26.20 us |
| eval_acosh | 12.43 us | 19.22 us | 25.50 us |
| eval_atanh | 10.93 us | 16.17 us | 21.94 us |
| eval_deg | 385 ns | 621 ns | 748 ns |
| eval_rad | 375 ns | 621 ns | 767 ns |
| max4 | — | 1.02 us | 1.24 us |
| gcd4 | — | 1.26 us | 1.50 us |
| perm | — | 888 ns | 1.08 us |
| mod | — | 974 ns | 1.26 us |
| eval_clamp | — | 902 ns | 1.10 us |
| cbrt | — | 739 ns | 907 ns |
| eval_hypot | — | 950 ns | 1.04 us |
| eval_lerp | — | 1.14 us | 1.36 us |
| log_base | — | 29.09 us | 37.57 us |
| svar8 | — | 2.77 us | 3.23 us |
| sstdev8 | — | 2.82 us | 3.64 us |
| erf | — | 32.19 us | 38.88 us |
| erfc | — | 51.88 us | 65.73 us |
| gamma | — | 66.10 us | 87.00 us |
| lgamma | — | 60.99 us | 85.51 us |
| fact_real | — | 56.30 us | 74.09 us |
| eval_hex | — | — | 405 ns |
| eval_separators | — | — | 456 ns |
| eval_compare | — | — | 693 ns |
| eval_logic | — | — | 1.62 us |
| eval_skipped | — | — | 2.04 us |
| eval_if | — | — | 1.32 us |
| eval_bits | — | — | 1.36 us |
| exact_erf | — | 35.68 us | 51.16 us |
| exact_gamma | — | 71.83 us | 98.24 us |
| exact_compare | — | — | 9.28 us |
| exact_bits | — | — | 5.86 us |
| exact_literal | 322 ns | 497 ns | 610 ns |
| exact_add | 3.10 us | 4.86 us | 6.58 us |
| exact_mixed | 4.04 us | 6.29 us | 8.54 us |
| exact_sqrt | 3.23 us | 5.22 us | 7.29 us |
| exact_sin | 8.05 us | 13.15 us | 17.22 us |
| exact_trig | 15.92 us | 26.06 us | 33.55 us |
| exact_zero | 27.16 us | 44.31 us | 57.09 us |
| exact_floor | 411.41 us | 584.62 us | 751.87 us |
| exact_fractions | 15.64 us | 24.21 us | 32.64 us |
| exact_long_add | 7.90 us | 12.23 us | 16.75 us |
| sci_add | 214 ns | 410 ns | 509 ns |
| sci_mul | 197 ns | 361 ns | 479 ns |
| lit_long40 | 517 ns | 830 ns | 1.00 us |
| lit_near_mid | 979 ns | 1.61 us | 2.12 us |
| lit_tie_1e23 | 400 ns | 638 ns | 787 ns |
| lit_sci_const | 352 ns | 545 ns | 646 ns |
| lit_mid_worst | 21.14 us | 30.80 us | 44.11 us |
| tok_simple | 835 ns | 1.17 us | 1.38 us |
| tok_complex | 1.36 us | 2.29 us | 2.55 us |
| nl_parse_convert | 1.00 us | 1.80 us | 2.37 us |
| ccy_http_split | 1.01 us | 2.17 us | 2.62 us |
| history_push_full | 26 ns | 45 ns | 51 ns |
| km_to_miles | 137 ns | 226 ns | 262 ns |
| celsius_to_fahr | 178 ns | 223 ns | 300 ns |
| bytes_to_gb | 134 ns | 221 ns | 258 ns |
| bytes_to_gib | 136 ns | 223 ns | 269 ns |
| gb_to_gib_cross | 137 ns | 228 ns | 274 ns |
| same_unit_id | 81 ns | 120 ns | 174 ns |
| exact_symbol | 40 ns | 57 ns | 77 ns |
| by_name | 112 ns | 244 ns | 233 ns |
| case_insensitive | 111 ns | 184 ns | 243 ns |
| plural | 184 ns | 226 ns | 285 ns |
| miss | 171 ns | 363 ns | 280 ns |
| alias_kph | 149 ns | 135 ns | 179 ns |
| mpg_to_l100km | 168 ns | 226 ns | 259 ns |
| density_g_to_kg | 143 ns | 268 ns | 320 ns |
| viscosity_cp_pas | 135 ns | 289 ns | 331 ns |
| lux_to_fc | 134 ns | 284 ns | 235 ns |
| registry_creation | 90.34 us | 147.38 us | 155.88 us |

_Generated by `scripts/bench-history.sh` — Cyrius port benchmarks_
