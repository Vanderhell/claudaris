# Performance

## ESP32-S3 observations (2026-12-08)

Measured on ESP32-S3 at 240 MHz with Arduino ESP32 core 3.3.10. The harness took 31 samples of 1,000 calls per public API through a volatile function pointer and subtracted a matched no-op call path. The table records the adjusted median cycles per call. A value of zero is below effective timer resolution after subtraction, not zero function cost. Compiler optimization flags were not recorded.

| API | Adjusted median cycles/call |
|---|---:|
| `claudaris_abs_diff_i64_u64` | 10 |
| `claudaris_abs_i64_safe_u64` | 6 |
| `claudaris_accumulate_abs_i32` | 16 |
| `claudaris_align_down_u32` | 9 |
| `claudaris_align_up_u32` | 15 |
| `claudaris_ceil_to_multiple_i32` | 220 |
| `claudaris_checked_abs_i64` | 18 |
| `claudaris_checked_add_i64` | 16 |
| `claudaris_checked_add_u64` | 14 |
| `claudaris_checked_mul_i64` | 225 |
| `claudaris_checked_mul_u64` | 29 |
| `claudaris_checked_neg_i64` | 13 |
| `claudaris_checked_shl_i32` | 27 |
| `claudaris_checked_shl_u32` | 12 |
| `claudaris_checked_sub_i64` | 14 |
| `claudaris_checked_sub_u64` | 11 |
| `claudaris_floor_to_multiple_i32` | 218 |
| `claudaris_fraction_compare_i32` | 49 |
| `claudaris_is_aligned_u32` | 9 |
| `claudaris_lookup_clamped_i32` | 15 |
| `claudaris_mask_range_u64` | 60 |
| `claudaris_nearest_multiple_u32` | 31 |
| `claudaris_offset_range_check_u32` | 7 |
| `claudaris_period_align_u32` | 20 |
| `claudaris_period_floor_u32` | 14 |
| `claudaris_range_center_i32` | 15 |
| `claudaris_range_intersects_i32` | 17 |
| `claudaris_range_shrink_i32` | 25 |
| `claudaris_ratio_between_u32` | 39 |
| `claudaris_ratio_ceil_u32` | 16 |
| `claudaris_ratio_round_even_u32` | 17 |
| `claudaris_round_to_multiple_i32` | 233 |
| `claudaris_saturating_add_i64` | 13 |
| `claudaris_saturating_add_u64` | 12 |
| `claudaris_saturating_cast_i64_i32` | 7 |
| `claudaris_saturating_cast_u64_u32` | 0 |
| `claudaris_saturating_mul_u64` | 17 |
| `claudaris_saturating_sub_i64` | 18 |
| `claudaris_saturating_sub_u64` | 9 |
| `claudaris_size_add_checked_u32` | 6 |
| `claudaris_size_mul_checked_u32` | 7 |
| `claudaris_time_convert_ceil_u64` | 242 |
| `claudaris_time_convert_floor_u64` | 227 |
| `claudaris_time_duration_absdiff_u64` | 7 |
| `claudaris_time_duration_clamp_u64` | 8 |
| `claudaris_time_scale_ratio_u64` | 250 |

These are fixed representative inputs and are not worst-case execution-time guarantees. Isolated flash, static RAM and stack usage were not measured in this Arduino build/map.
