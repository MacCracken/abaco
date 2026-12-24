# Benchmark Results — Last 3 Runs

| Benchmark | 26-11-01 (17c653c-dirty) | 26-12-24 (9367838) | 26-12-24 (9367838-dirty) |
|-----------|------|------|------|
| is_prime_small | 3.10 us | 1.43 us | 282 ns |
| is_prime_large | 7.98 us | 3.89 us | 1.97 us |
| next_prime | 3.81 us | 1.87 us | 531 ns |
| factor_small | 144 ns | 95 ns | 123 ns |
| factor_large | 3.54 us | 3.14 us | 3.87 us |
| totient | 64 ns | 55 ns | 69 ns |
| factor_semiprime62 | 920.44 us | 521.34 us | 680.15 us |
| totient_semiprime62 | 919.01 us | 519.31 us | 683.15 us |
| mod_inverse | 33 ns | 27 ns | 33 ns |
| jacobi | 160 ns | 145 ns | 178 ns |
| crt3 | 136 ns | 122 ns | 155 ns |
| mobius | 3.32 us | 3.04 us | 3.79 us |
| sum_divisors | 3.40 us | 3.08 us | 3.81 us |
| carmichael | 3.40 us | 3.08 us | 3.86 us |
| primitive_root | 41.07 us | 29.15 us | 29.57 us |
| iroot3 | 258 ns | 143 ns | 177 ns |
| is_perfect_power | 556 ns | 301 ns | 388 ns |
| fibonacci | 111 ns | 79 ns | 97 ns |
| abaco_binomial | 133 ns | 119 ns | 147 ns |
| poly_blep_mid | 13 ns | 7 ns | 9 ns |
| poly_blep_edge | 15 ns | 8 ns | 11 ns |
| angular_frequency | 7 ns | 4 ns | 5 ns |
| sanitize_finite | 6 ns | 4 ns | 5 ns |
| sanitize_nan | 7 ns | 4 ns | 5 ns |
| hypot | 34 ns | 10 ns | 13 ns |
| lerp | 9 ns | 5 ns | 6 ns |
| clamp | 7 ns | 5 ns | 6 ns |
| round | 12 ns | 6 ns | 8 ns |
| sqrt | 3 ns | 3 ns | 3 ns |
| abs | 3 ns | 3 ns | 4 ns |
| amplitude_to_db | 54 ns | 39 ns | 49 ns |
| db_to_amplitude | 22 ns | 17 ns | 21 ns |
| db_gain_factor | 23 ns | 16 ns | 20 ns |
| midi_to_freq | 39 ns | 31 ns | 39 ns |
| freq_to_midi | 33 ns | 26 ns | 33 ns |
| pitch_class | 62 ns | 50 ns | 63 ns |
| time_constant | 47 ns | 29 ns | 35 ns |
| pan_center | 71 ns | 63 ns | 47 ns |
| crossfade_mid | 71 ns | 39 ns | 48 ns |
| window_hann | 66 ns | 36 ns | 45 ns |
| window_hann_periodic | 62 ns | 37 ns | 45 ns |
| window_hamming | 62 ns | 37 ns | 40 ns |
| window_hamming_periodic | 63 ns | 38 ns | 45 ns |
| window_blackman | 104 ns | 58 ns | 65 ns |
| window_blackman_periodic | 106 ns | 54 ns | 69 ns |
| window_kaiser | 320 ns | 175 ns | 212 ns |
| window_kaiser_periodic | 321 ns | 169 ns | 216 ns |
| window_nuttall | 162 ns | 89 ns | 111 ns |
| window_blackman_harris | 161 ns | 89 ns | 112 ns |
| window_flattop | 204 ns | 107 ns | 135 ns |
| window_bartlett | 14 ns | 8 ns | 10 ns |
| window_tukey | 81 ns | 49 ns | 63 ns |
| window_gaussian | 51 ns | 37 ns | 48 ns |
| window_enbw_1024 | 16.14 us | 9.37 us | 11.60 us |
| window_scalloping_1024 | 113.67 us | 56.67 us | 69.13 us |
| biquad_design_peak | 186 ns | 118 ns | 142 ns |
| biquad_response | 277 ns | 189 ns | 224 ns |
| biquad_process_256 | 3.04 us | 1.58 us | 1.92 us |
| fft_twiddles_1024 | 28.85 us | 14.70 us | 5.55 us |
| fft_ifft_1024 | 103.69 us | 82.59 us | 98.92 us |
| rfft_1024 | 31.38 us | 23.36 us | 37.13 us |
| rfft_irfft_1024 | — | — | 60.42 us |
| stft_frame_1024 | 38.73 us | 28.34 us | 34.92 us |
| magnitude_spectrum_513 | 16.03 us | 5.52 us | 6.51 us |
| power_spectrum_513 | 639 ns | 570 ns | 799 ns |
| category_name | 5 ns | 5 ns | 6 ns |
| category_from_str | 886 ns | 162 ns | 189 ns |
| value_integer | 15 ns | 10 ns | 12 ns |
| value_as_f64 | 30 ns | 19 ns | 38 ns |
| sanitize_4096 | 15.59 us | 10.06 us | 11.55 us |
| poly_blep_4096 | 31.96 us | 21.66 us | 26.31 us |
| hypot_4096 | 66.05 us | 22.27 us | 25.26 us |
| sqrt_4096 | 9.51 us | 9.22 us | 10.33 us |
| round_4096 | 33.36 us | 21.68 us | 24.91 us |
| simd_add_4096 | 1.62 us | 1.59 us | 1.82 us |
| simd_mul_4096 | 1.62 us | 1.58 us | 1.83 us |
| simd_sub_4096 | 1.58 us | 1.55 us | 1.81 us |
| simd_mac_4096 | 8.97 us | 7.55 us | 9.42 us |
| simd_div_4096 | 2.43 us | 2.39 us | 2.71 us |
| simd_sqrt_4096 | 4.78 us | 4.58 us | 5.24 us |
| simd_abs_4096 | 1.20 us | 1.18 us | 1.40 us |
| kaiser_fill_1024 | 156.09 us | 88.87 us | 53.42 us |
| kaiser_periodic_fill_1024 | 156.19 us | 88.94 us | 54.08 us |
| addition | 412 ns | 279 ns | 185 ns |
| mixed_ops | 612 ns | 401 ns | 249 ns |
| parentheses | 805 ns | 528 ns | 314 ns |
| division | 407 ns | 283 ns | 183 ns |
| eval_sqrt | 819 ns | 463 ns | 342 ns |
| sin | 857 ns | 556 ns | 427 ns |
| log2 | 851 ns | 514 ns | 362 ns |
| pow | 1.27 us | 871 ns | 706 ns |
| min | 1.02 us | 617 ns | 403 ns |
| lcm | 1.02 us | 678 ns | 478 ns |
| choose | 1.11 us | 715 ns | 517 ns |
| tan | 776 ns | 571 ns | 460 ns |
| mean8 | 2.67 us | 1.63 us | 1.08 us |
| stddev8 | 3.37 us | 2.07 us | 1.60 us |
| mean_ovf | 6.12 us | 4.55 us | 4.57 us |
| factorial170 | 1.78 us | 1.27 us | 1.39 us |
| mixed_ops_funcs | 1.61 us | 1.05 us | 795 ns |
| nested_parens | 2.06 us | 1.29 us | 744 ns |
| trig_chain | 2.00 us | 1.30 us | 991 ns |
| long_addition | 2.03 us | 1.23 us | 726 ns |
| eval_exp | — | 499 ns | 362 ns |
| eval_ln | — | 510 ns | 376 ns |
| eval_log10 | — | 544 ns | 416 ns |
| eval_powf | — | 412 ns | 337 ns |
| eval_asin | — | 573 ns | 473 ns |
| eval_atan | — | 576 ns | 463 ns |
| eval_atan2 | — | 727 ns | 543 ns |
| eval_sinh | — | 9.59 us | 11.45 us |
| eval_tanh | — | 579 ns | 458 ns |
| eval_asinh | — | 13.40 us | 13.17 us |
| eval_acosh | — | 13.54 us | 12.43 us |
| eval_atanh | — | 9.39 us | 10.93 us |
| eval_deg | — | 499 ns | 385 ns |
| eval_rad | — | 490 ns | 375 ns |
| exact_literal | — | 310 ns | 322 ns |
| exact_add | — | 2.72 us | 3.10 us |
| exact_mixed | — | 3.64 us | 4.04 us |
| exact_sqrt | — | 4.38 us | 3.23 us |
| exact_sin | — | 7.00 us | 8.05 us |
| exact_trig | — | 14.30 us | 15.92 us |
| exact_zero | — | 23.32 us | 27.16 us |
| exact_floor | — | 882.82 us | 411.41 us |
| exact_fractions | — | 13.28 us | 15.64 us |
| exact_long_add | — | 7.50 us | 7.90 us |
| sci_add | 502 ns | 332 ns | 214 ns |
| sci_mul | 455 ns | 313 ns | 197 ns |
| lit_long40 | 802 ns | 562 ns | 517 ns |
| lit_near_mid | 1.46 us | 968 ns | 979 ns |
| lit_tie_1e23 | 587 ns | 419 ns | 400 ns |
| lit_sci_const | 526 ns | 378 ns | 352 ns |
| lit_mid_worst | 25.57 us | 19.51 us | 21.14 us |
| tok_simple | 743 ns | 836 ns | 835 ns |
| tok_complex | 1.75 us | 1.47 us | 1.36 us |
| nl_parse_convert | 1.90 us | 975 ns | 1.00 us |
| ccy_http_split | 2.40 us | 898 ns | 1.01 us |
| history_push_full | 34 ns | 22 ns | 26 ns |
| km_to_miles | 328 ns | 156 ns | 137 ns |
| celsius_to_fahr | 307 ns | 160 ns | 178 ns |
| bytes_to_gb | 298 ns | 154 ns | 134 ns |
| bytes_to_gib | 372 ns | 174 ns | 136 ns |
| gb_to_gib_cross | 384 ns | 175 ns | 137 ns |
| same_unit_id | 302 ns | 144 ns | 81 ns |
| exact_symbol | 129 ns | 63 ns | 40 ns |
| by_name | 303 ns | 149 ns | 112 ns |
| case_insensitive | 320 ns | 188 ns | 111 ns |
| plural | 422 ns | 152 ns | 184 ns |
| miss | 154 ns | 93 ns | 171 ns |
| alias_kph | 532 ns | 204 ns | 149 ns |
| mpg_to_l100km | 749 ns | 193 ns | 168 ns |
| density_g_to_kg | 504 ns | 191 ns | 143 ns |
| viscosity_cp_pas | 406 ns | 227 ns | 135 ns |
| lux_to_fc | 363 ns | 155 ns | 134 ns |
| registry_creation | 179.79 us | 74.52 us | 90.34 us |

_Generated by `scripts/bench-history.sh` — Cyrius port benchmarks_
