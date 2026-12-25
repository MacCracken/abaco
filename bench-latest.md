# Benchmark Results — Last 3 Runs

| Benchmark | 26-12-24 (9367838) | 26-12-24 (9367838-dirty) | 26-12-24 (dcb70a6-dirty) |
|-----------|------|------|------|
| is_prime_small | 1.43 us | 282 ns | 382 ns |
| is_prime_large | 3.89 us | 1.97 us | 2.85 us |
| next_prime | 1.87 us | 531 ns | 877 ns |
| factor_small | 95 ns | 123 ns | 340 ns |
| factor_large | 3.14 us | 3.87 us | 4.80 us |
| totient | 55 ns | 69 ns | 89 ns |
| factor_semiprime62 | 521.34 us | 680.15 us | 1.02 ms |
| totient_semiprime62 | 519.31 us | 683.15 us | 1.01 ms |
| mod_inverse | 27 ns | 33 ns | 43 ns |
| jacobi | 145 ns | 178 ns | 192 ns |
| crt3 | 122 ns | 155 ns | 182 ns |
| mobius | 3.04 us | 3.79 us | 4.14 us |
| sum_divisors | 3.08 us | 3.81 us | 4.30 us |
| carmichael | 3.08 us | 3.86 us | 4.37 us |
| primitive_root | 29.15 us | 29.57 us | 34.66 us |
| iroot3 | 143 ns | 177 ns | 235 ns |
| is_perfect_power | 301 ns | 388 ns | 511 ns |
| fibonacci | 79 ns | 97 ns | 152 ns |
| abaco_binomial | 119 ns | 147 ns | 173 ns |
| poly_blep_mid | 7 ns | 9 ns | 14 ns |
| poly_blep_edge | 8 ns | 11 ns | 17 ns |
| angular_frequency | 4 ns | 5 ns | 8 ns |
| sanitize_finite | 4 ns | 5 ns | 8 ns |
| sanitize_nan | 4 ns | 5 ns | 8 ns |
| hypot | 10 ns | 13 ns | 25 ns |
| lerp | 5 ns | 6 ns | 9 ns |
| clamp | 5 ns | 6 ns | 10 ns |
| round | 6 ns | 8 ns | 13 ns |
| sqrt | 3 ns | 3 ns | 5 ns |
| abs | 3 ns | 4 ns | 5 ns |
| amplitude_to_db | 39 ns | 49 ns | 49 ns |
| db_to_amplitude | 17 ns | 21 ns | 33 ns |
| db_gain_factor | 16 ns | 20 ns | 32 ns |
| midi_to_freq | 31 ns | 39 ns | 43 ns |
| freq_to_midi | 26 ns | 33 ns | 38 ns |
| pitch_class | 50 ns | 63 ns | 81 ns |
| time_constant | 29 ns | 35 ns | 67 ns |
| pan_center | 63 ns | 47 ns | 91 ns |
| crossfade_mid | 39 ns | 48 ns | 90 ns |
| window_hann | 36 ns | 45 ns | 66 ns |
| window_hann_periodic | 37 ns | 45 ns | 65 ns |
| window_hamming | 37 ns | 40 ns | 64 ns |
| window_hamming_periodic | 38 ns | 45 ns | 64 ns |
| window_blackman | 58 ns | 65 ns | 104 ns |
| window_blackman_periodic | 54 ns | 69 ns | 102 ns |
| window_kaiser | 175 ns | 212 ns | 320 ns |
| window_kaiser_periodic | 169 ns | 216 ns | 422 ns |
| window_nuttall | 89 ns | 111 ns | 151 ns |
| window_blackman_harris | 89 ns | 112 ns | 173 ns |
| window_flattop | 107 ns | 135 ns | 197 ns |
| window_bartlett | 8 ns | 10 ns | 15 ns |
| window_tukey | 49 ns | 63 ns | 78 ns |
| window_gaussian | 37 ns | 48 ns | 66 ns |
| window_enbw_1024 | 9.37 us | 11.60 us | 18.36 us |
| window_scalloping_1024 | 56.67 us | 69.13 us | 104.49 us |
| biquad_design_peak | 118 ns | 142 ns | 230 ns |
| biquad_response | 189 ns | 224 ns | 302 ns |
| biquad_process_256 | 1.58 us | 1.92 us | 2.69 us |
| fft_twiddles_1024 | 14.70 us | 5.55 us | 7.83 us |
| fft_ifft_1024 | 82.59 us | 98.92 us | 164.13 us |
| rfft_1024 | 23.36 us | 37.13 us | 45.91 us |
| rfft_irfft_1024 | — | 60.42 us | 100.67 us |
| stft_frame_1024 | 28.34 us | 34.92 us | 53.97 us |
| magnitude_spectrum_513 | 5.52 us | 6.51 us | 11.56 us |
| power_spectrum_513 | 570 ns | 799 ns | 1.23 us |
| category_name | 5 ns | 6 ns | 9 ns |
| category_from_str | 162 ns | 189 ns | 284 ns |
| value_integer | 10 ns | 12 ns | 38 ns |
| value_as_f64 | 19 ns | 38 ns | 64 ns |
| sanitize_4096 | 10.06 us | 11.55 us | 18.82 us |
| poly_blep_4096 | 21.66 us | 26.31 us | 40.18 us |
| hypot_4096 | 22.27 us | 25.26 us | 49.28 us |
| sqrt_4096 | 9.22 us | 10.33 us | 12.20 us |
| round_4096 | 21.68 us | 24.91 us | 41.80 us |
| simd_add_4096 | 1.59 us | 1.82 us | 2.99 us |
| simd_mul_4096 | 1.58 us | 1.83 us | 3.14 us |
| simd_sub_4096 | 1.55 us | 1.81 us | 2.30 us |
| simd_mac_4096 | 7.55 us | 9.42 us | 16.59 us |
| simd_div_4096 | 2.39 us | 2.71 us | 3.15 us |
| simd_sqrt_4096 | 4.58 us | 5.24 us | 5.92 us |
| simd_abs_4096 | 1.18 us | 1.40 us | 3.04 us |
| kaiser_fill_1024 | 88.87 us | 53.42 us | 78.68 us |
| kaiser_periodic_fill_1024 | 88.94 us | 54.08 us | 78.16 us |
| addition | 279 ns | 185 ns | 341 ns |
| mixed_ops | 401 ns | 249 ns | 478 ns |
| parentheses | 528 ns | 314 ns | 596 ns |
| division | 283 ns | 183 ns | 336 ns |
| eval_sqrt | 463 ns | 342 ns | 613 ns |
| sin | 556 ns | 427 ns | 724 ns |
| log2 | 514 ns | 362 ns | 642 ns |
| pow | 871 ns | 706 ns | 1.09 us |
| min | 617 ns | 403 ns | 731 ns |
| lcm | 678 ns | 478 ns | 865 ns |
| choose | 715 ns | 517 ns | 949 ns |
| tan | 571 ns | 460 ns | 783 ns |
| mean8 | 1.63 us | 1.08 us | 1.88 us |
| stddev8 | 2.07 us | 1.60 us | 2.81 us |
| mean_ovf | 4.55 us | 4.57 us | 6.40 us |
| factorial170 | 1.27 us | 1.39 us | 2.14 us |
| mixed_ops_funcs | 1.05 us | 795 ns | 1.31 us |
| nested_parens | 1.29 us | 744 ns | 1.35 us |
| trig_chain | 1.30 us | 991 ns | 1.75 us |
| long_addition | 1.23 us | 726 ns | 1.35 us |
| eval_exp | 499 ns | 362 ns | 620 ns |
| eval_ln | 510 ns | 376 ns | 640 ns |
| eval_log10 | 544 ns | 416 ns | 700 ns |
| eval_powf | 412 ns | 337 ns | 540 ns |
| eval_asin | 573 ns | 473 ns | 775 ns |
| eval_atan | 576 ns | 463 ns | 743 ns |
| eval_atan2 | 727 ns | 543 ns | 904 ns |
| eval_sinh | 9.59 us | 11.45 us | 17.64 us |
| eval_tanh | 579 ns | 458 ns | 772 ns |
| eval_asinh | 13.40 us | 13.17 us | 20.32 us |
| eval_acosh | 13.54 us | 12.43 us | 19.22 us |
| eval_atanh | 9.39 us | 10.93 us | 16.17 us |
| eval_deg | 499 ns | 385 ns | 621 ns |
| eval_rad | 490 ns | 375 ns | 621 ns |
| max4 | — | — | 1.02 us |
| gcd4 | — | — | 1.26 us |
| perm | — | — | 888 ns |
| mod | — | — | 974 ns |
| eval_clamp | — | — | 902 ns |
| cbrt | — | — | 739 ns |
| eval_hypot | — | — | 950 ns |
| eval_lerp | — | — | 1.14 us |
| log_base | — | — | 29.09 us |
| svar8 | — | — | 2.77 us |
| sstdev8 | — | — | 2.82 us |
| erf | — | — | 32.19 us |
| erfc | — | — | 51.88 us |
| gamma | — | — | 66.10 us |
| lgamma | — | — | 60.99 us |
| fact_real | — | — | 56.30 us |
| exact_erf | — | — | 35.68 us |
| exact_gamma | — | — | 71.83 us |
| exact_literal | 310 ns | 322 ns | 497 ns |
| exact_add | 2.72 us | 3.10 us | 4.86 us |
| exact_mixed | 3.64 us | 4.04 us | 6.29 us |
| exact_sqrt | 4.38 us | 3.23 us | 5.22 us |
| exact_sin | 7.00 us | 8.05 us | 13.15 us |
| exact_trig | 14.30 us | 15.92 us | 26.06 us |
| exact_zero | 23.32 us | 27.16 us | 44.31 us |
| exact_floor | 882.82 us | 411.41 us | 584.62 us |
| exact_fractions | 13.28 us | 15.64 us | 24.21 us |
| exact_long_add | 7.50 us | 7.90 us | 12.23 us |
| sci_add | 332 ns | 214 ns | 410 ns |
| sci_mul | 313 ns | 197 ns | 361 ns |
| lit_long40 | 562 ns | 517 ns | 830 ns |
| lit_near_mid | 968 ns | 979 ns | 1.61 us |
| lit_tie_1e23 | 419 ns | 400 ns | 638 ns |
| lit_sci_const | 378 ns | 352 ns | 545 ns |
| lit_mid_worst | 19.51 us | 21.14 us | 30.80 us |
| tok_simple | 836 ns | 835 ns | 1.17 us |
| tok_complex | 1.47 us | 1.36 us | 2.29 us |
| nl_parse_convert | 975 ns | 1.00 us | 1.80 us |
| ccy_http_split | 898 ns | 1.01 us | 2.17 us |
| history_push_full | 22 ns | 26 ns | 45 ns |
| km_to_miles | 156 ns | 137 ns | 226 ns |
| celsius_to_fahr | 160 ns | 178 ns | 223 ns |
| bytes_to_gb | 154 ns | 134 ns | 221 ns |
| bytes_to_gib | 174 ns | 136 ns | 223 ns |
| gb_to_gib_cross | 175 ns | 137 ns | 228 ns |
| same_unit_id | 144 ns | 81 ns | 120 ns |
| exact_symbol | 63 ns | 40 ns | 57 ns |
| by_name | 149 ns | 112 ns | 244 ns |
| case_insensitive | 188 ns | 111 ns | 184 ns |
| plural | 152 ns | 184 ns | 226 ns |
| miss | 93 ns | 171 ns | 363 ns |
| alias_kph | 204 ns | 149 ns | 135 ns |
| mpg_to_l100km | 193 ns | 168 ns | 226 ns |
| density_g_to_kg | 191 ns | 143 ns | 268 ns |
| viscosity_cp_pas | 227 ns | 135 ns | 289 ns |
| lux_to_fc | 155 ns | 134 ns | 284 ns |
| registry_creation | 74.52 us | 90.34 us | 147.38 us |

_Generated by `scripts/bench-history.sh` — Cyrius port benchmarks_
