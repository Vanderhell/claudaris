# Claudaris API reference

The public API contains **46 callable functions** in 46 public headers. The private time-ratio helper is in `src/claudaris_time_ratio_internal.h` and is not part of the public API. The header declaration is authoritative for exact types and semantics.

Every public function below has an enabled direct test. The listed test files invoke the symbol directly; `test_uncovered_api_audit.c` adds seeded arithmetic differential checks and `test_time_ratio_differential.c` checks time conversions against widened exact arithmetic where supported.

## `claudaris_abs_diff_i64_u64`

**Header:** `include/claudaris/arithmetic/abs_diff_i64_u64.h`
**Implementation:** `src/claudaris_abs_diff_i64_u64.c`
**Prototype:** `uint64_t claudaris_abs_diff_i64_u64(int64_t a, int64_t b);`

**Contract:** Return exact |a-b| as uint64 for any signed int64 inputs.


## `claudaris_abs_i64_safe_u64`

**Header:** `include/claudaris/arithmetic/abs_i64_safe_u64.h`
**Implementation:** `src/claudaris_abs_i64_safe_u64.c`
**Prototype:** `uint64_t claudaris_abs_i64_safe_u64(int64_t value);`

**Contract:** Return the exact unsigned magnitude of any int64, including INT64_MIN.


## `claudaris_accumulate_abs_i32`

**Header:** `include/claudaris/arithmetic/accumulate_abs_i32.h`
**Implementation:** `src/claudaris_accumulate_abs_i32.c`
**Prototype:** `bool claudaris_accumulate_abs_i32(int32_t value, uint64_t *accumulator);`

**Contract:** Add the exact magnitude of value to accumulator; overflow leaves it unchanged.


## `claudaris_align_down_u32`

**Header:** `include/claudaris/arithmetic/align_down_u32.h`
**Implementation:** `src/claudaris_align_down_u32.c`
**Prototype:** `bool claudaris_align_down_u32(uint32_t value, uint32_t alignment, uint32_t *aligned);`

**Contract:** Round value down to a multiple of any positive alignment.


## `claudaris_align_up_u32`

**Header:** `include/claudaris/arithmetic/align_up_u32.h`
**Implementation:** `src/claudaris_align_up_u32.c`
**Prototype:** `bool claudaris_align_up_u32(uint32_t value, uint32_t alignment, uint32_t *aligned);`

**Contract:** Round value up to a multiple of any positive alignment.


## `claudaris_ceil_to_multiple_i32`

**Header:** `include/claudaris/arithmetic/ceil_to_multiple_i32.h`
**Implementation:** `src/claudaris_ceil_to_multiple_i32.c`
**Prototype:** `bool claudaris_ceil_to_multiple_i32(int32_t value, int32_t multiple, int32_t *rounded);`

**Contract:** Ceiling to a positive multiple; false on invalid step or result overflow.


## `claudaris_checked_abs_i64`

**Header:** `include/claudaris/arithmetic/checked_abs_i64.h`
**Implementation:** `src/claudaris_checked_abs_i64.c`
**Prototype:** `bool claudaris_checked_abs_i64(int64_t value, int64_t *result);`

**Contract:** Store |value| in result. Return false if result is null or the result is not representable (value == INT64_MIN); on failure, do not write output.


## `claudaris_checked_add_i64`

**Header:** `include/claudaris/arithmetic/checked_add_i64.h`
**Implementation:** `src/claudaris_checked_add_i64.c`
**Prototype:** `bool claudaris_checked_add_i64(int64_t a, int64_t b, int64_t *result);`

**Contract:** Store a+b exactly. False for null output or signed overflow; failure writes nothing to result.


## `claudaris_checked_add_u64`

**Header:** `include/claudaris/arithmetic/checked_add_u64.h`
**Implementation:** `src/claudaris_checked_add_u64.c`
**Prototype:** `bool claudaris_checked_add_u64(uint64_t a, uint64_t b, uint64_t *result);`

**Contract:** Store a+b exactly. False for null output or overflow; failure is atomic.


## `claudaris_checked_mul_i64`

**Header:** `include/claudaris/arithmetic/checked_mul_i64.h`
**Implementation:** `src/claudaris_checked_mul_i64.c`
**Prototype:** `bool claudaris_checked_mul_i64(int64_t a, int64_t b, int64_t *result);`

**Contract:** Store a b exactly. False on signed overflow or null output; failure leaves output unchanged.


## `claudaris_checked_mul_u64`

**Header:** `include/claudaris/arithmetic/checked_mul_u64.h`
**Implementation:** `src/claudaris_checked_mul_u64.c`
**Prototype:** `bool claudaris_checked_mul_u64(uint64_t a, uint64_t b, uint64_t *result);`

**Contract:** Store a b exactly. False for null output or overflow; failure is atomic.


## `claudaris_checked_neg_i64`

**Header:** `include/claudaris/arithmetic/checked_neg_i64.h`
**Implementation:** `src/claudaris_checked_neg_i64.c`
**Prototype:** `bool claudaris_checked_neg_i64(int64_t value, int64_t *result);`

**Contract:** Store -value exactly; false for null output or INT64_MIN, preserving output.


## `claudaris_checked_shl_i32`

**Header:** `include/claudaris/arithmetic/checked_shl_i32.h`
**Implementation:** `src/claudaris_checked_shl_i32.c`
**Prototype:** `bool claudaris_checked_shl_i32(int32_t value, unsigned shift, int32_t *result);`

**Contract:** Store value 2^shift exactly. False for shift >= 32, int32_t overflow, or null output; failure leaves output unchanged.


## `claudaris_checked_shl_u32`

**Header:** `include/claudaris/arithmetic/checked_shl_u32.h`
**Implementation:** `src/claudaris_checked_shl_u32.c`
**Prototype:** `bool claudaris_checked_shl_u32(uint32_t value, unsigned shift, uint32_t *result);`

**Contract:** Exact uint32_t left shift. False for shift >= 32, discarded high bits, or null output; on failure output is unchanged.


## `claudaris_checked_sub_i64`

**Header:** `include/claudaris/arithmetic/checked_sub_i64.h`
**Implementation:** `src/claudaris_checked_sub_i64.c`
**Prototype:** `bool claudaris_checked_sub_i64(int64_t a, int64_t b, int64_t *result);`

**Contract:** Store a-b exactly. False for null output or signed overflow; failure writes nothing to result.


## `claudaris_checked_sub_u64`

**Header:** `include/claudaris/arithmetic/checked_sub_u64.h`
**Implementation:** `src/claudaris_checked_sub_u64.c`
**Prototype:** `bool claudaris_checked_sub_u64(uint64_t a, uint64_t b, uint64_t *result);`

**Contract:** Store a-b exactly. False for null output or underflow; failure is atomic.


## `claudaris_floor_to_multiple_i32`

**Header:** `include/claudaris/arithmetic/floor_to_multiple_i32.h`
**Implementation:** `src/claudaris_floor_to_multiple_i32.c`
**Prototype:** `bool claudaris_floor_to_multiple_i32(int32_t value, int32_t multiple, int32_t *rounded);`

**Contract:** Floor to a positive multiple; false on invalid step or result overflow.


## `claudaris_fraction_compare_i32`

**Header:** `include/claudaris/arithmetic/fraction_compare_i32.h`
**Implementation:** `src/claudaris_fraction_compare_i32.c`
**Prototype:** `bool claudaris_fraction_compare_i32(int32_t a_num, int32_t a_den, int32_t b_num, int32_t b_den, int *comparison);`

**Contract:** Compare exact fractions; writes -1, 0, or 1. Zero denominator fails.


## `claudaris_is_aligned_u32`

**Header:** `include/claudaris/arithmetic/is_aligned_u32.h`
**Implementation:** `src/claudaris_is_aligned_u32.c`
**Prototype:** `bool claudaris_is_aligned_u32(uint32_t value, uint32_t alignment);`

**Contract:** Return whether value is divisible by a positive alignment; zero is false.


## `claudaris_lookup_clamped_i32`

**Header:** `include/claudaris/arithmetic/lookup_clamped_i32.h`
**Implementation:** `src/claudaris_lookup_clamped_i32.c`
**Prototype:** `bool claudaris_lookup_clamped_i32(const int32_t *table, size_t count, int32_t index, int32_t *value);`

**Contract:** Return table[clamp(index, 0, count-1)]; invalid arguments leave value unchanged. table must reference count readable elements.


## `claudaris_mask_range_u64`

**Header:** `include/claudaris/arithmetic/mask_range_u64.h`
**Implementation:** `src/claudaris_mask_range_u64.c`
**Prototype:** `bool claudaris_mask_range_u64(uint8_t first_bit, uint8_t last_bit, uint64_t *mask);`

**Contract:** Build a mask for inclusive LSB-zero interval [first_bit,last_bit].


## `claudaris_nearest_multiple_u32`

**Header:** `include/claudaris/arithmetic/nearest_multiple_u32.h`
**Implementation:** `src/claudaris_nearest_multiple_u32.c`
**Prototype:** `bool claudaris_nearest_multiple_u32(uint32_t value, uint32_t multiple, uint32_t *rounded);`

**Contract:** Round to nearest positive multiple; exact ties choose the even multiple index.


## `claudaris_offset_range_check_u32`

**Header:** `include/claudaris/arithmetic/offset_range_check_u32.h`
**Implementation:** `src/claudaris_offset_range_check_u32.c`
**Prototype:** `bool claudaris_offset_range_check_u32(uint32_t offset, uint32_t length, uint32_t capacity);`

**Contract:** Check the half-open span [offset, offset + length) against capacity. An empty span at offset == capacity is valid.


## `claudaris_period_align_u32`

**Header:** `include/claudaris/arithmetic/period_align_u32.h`
**Implementation:** `src/claudaris_period_align_u32.c`
**Prototype:** `bool claudaris_period_align_u32(uint32_t time, uint32_t origin, uint32_t period, uint32_t *aligned);`

**Contract:** First origin + k period at or after time; false on invalid input/overflow.


## `claudaris_period_floor_u32`

**Header:** `include/claudaris/arithmetic/period_floor_u32.h`
**Implementation:** `src/claudaris_period_floor_u32.c`
**Prototype:** `bool claudaris_period_floor_u32(uint32_t time, uint32_t origin, uint32_t period, uint32_t *aligned);`

**Contract:** Greatest origin + k period <= time for k>=0; false when none exists.


## `claudaris_range_center_i32`

**Header:** `include/claudaris/arithmetic/range_center_i32.h`
**Implementation:** `src/claudaris_range_center_i32.c`
**Prototype:** `bool claudaris_range_center_i32(int32_t lower, int32_t upper, int32_t *center);`

**Contract:** Return lower midpoint: lower + floor((upper-lower)/2).


## `claudaris_range_intersects_i32`

**Header:** `include/claudaris/arithmetic/range_intersects_i32.h`
**Implementation:** `src/claudaris_range_intersects_i32.c`
**Prototype:** `bool claudaris_range_intersects_i32(int32_t a_lower, int32_t a_upper, int32_t b_lower, int32_t b_upper);`

**Contract:** Closed interval intersection; either inverted interval yields false.


## `claudaris_range_shrink_i32`

**Header:** `include/claudaris/arithmetic/range_shrink_i32.h`
**Implementation:** `src/claudaris_range_shrink_i32.c`
**Prototype:** `bool claudaris_range_shrink_i32(int32_t lower, int32_t upper, uint32_t amount, int32_t *shrunk_lower, int32_t *shrunk_upper);`

**Contract:** Symmetrically shrink a closed range; crossing endpoints fails.


## `claudaris_ratio_between_u32`

**Header:** `include/claudaris/arithmetic/ratio_between_u32.h`
**Implementation:** `src/claudaris_ratio_between_u32.c`
**Prototype:** `bool claudaris_ratio_between_u32(uint32_t numerator, uint32_t denominator, uint32_t lower_num, uint32_t lower_den, uint32_t upper_num, uint32_t upper_den, bool *is_between);`

**Contract:** Test inclusive ratio bounds. Invalid/zero denominators return false status.


## `claudaris_ratio_ceil_u32`

**Header:** `include/claudaris/arithmetic/ratio_ceil_u32.h`
**Implementation:** `src/claudaris_ratio_ceil_u32.c`
**Prototype:** `bool claudaris_ratio_ceil_u32(uint32_t numerator, uint32_t denominator, uint32_t *quotient);`

**Contract:** Return ceil(numerator/denominator). Zero denominator fails unchanged.


## `claudaris_ratio_round_even_u32`

**Header:** `include/claudaris/arithmetic/ratio_round_even_u32.h`
**Implementation:** `src/claudaris_ratio_round_even_u32.c`
**Prototype:** `bool claudaris_ratio_round_even_u32(uint32_t numerator, uint32_t denominator, uint32_t *rounded);`

**Contract:** Round numerator/denominator to nearest integer, ties to even.


## `claudaris_round_to_multiple_i32`

**Header:** `include/claudaris/arithmetic/round_to_multiple_i32.h`
**Implementation:** `src/claudaris_round_to_multiple_i32.c`
**Prototype:** `bool claudaris_round_to_multiple_i32(int32_t value, int32_t multiple, int32_t *rounded);`

**Contract:** Nearest positive multiple, ties to even; false on invalid step/overflow.


## `claudaris_saturating_add_i64`

**Header:** `include/claudaris/arithmetic/saturating_add_i64.h`
**Implementation:** `src/claudaris_saturating_add_i64.c`
**Prototype:** `int64_t claudaris_saturating_add_i64(int64_t a, int64_t b);`

**Contract:** Return a+b clipped to INT64_MIN..INT64_MAX without signed overflow.


## `claudaris_saturating_add_u64`

**Header:** `include/claudaris/arithmetic/saturating_add_u64.h`
**Implementation:** `src/claudaris_saturating_add_u64.c`
**Prototype:** `uint64_t claudaris_saturating_add_u64(uint64_t a, uint64_t b);`

**Contract:** Return min(a+b, UINT64_MAX) without wrapping.


## `claudaris_saturating_cast_i64_i32`

**Header:** `include/claudaris/arithmetic/saturating_cast_i64_i32.h`
**Implementation:** `src/claudaris_saturating_cast_i64_i32.c`
**Prototype:** `int32_t claudaris_saturating_cast_i64_i32(int64_t value);`

**Contract:** Clamp value to the int32_t range and return it.


## `claudaris_saturating_cast_u64_u32`

**Header:** `include/claudaris/arithmetic/saturating_cast_u64_u32.h`
**Implementation:** `src/claudaris_saturating_cast_u64_u32.c`
**Prototype:** `uint32_t claudaris_saturating_cast_u64_u32(uint64_t value);`

**Contract:** Clamp value to UINT32_MAX and return it.


## `claudaris_saturating_mul_u64`

**Header:** `include/claudaris/arithmetic/saturating_mul_u64.h`
**Implementation:** `src/claudaris_saturating_mul_u64.c`
**Prototype:** `uint64_t claudaris_saturating_mul_u64(uint64_t a, uint64_t b);`

**Contract:** Return min(a b, UINT64_MAX) without wrapping.


## `claudaris_saturating_sub_i64`

**Header:** `include/claudaris/arithmetic/saturating_sub_i64.h`
**Implementation:** `src/claudaris_saturating_sub_i64.c`
**Prototype:** `int64_t claudaris_saturating_sub_i64(int64_t a, int64_t b);`

**Contract:** Return a-b clipped to INT64_MIN..INT64_MAX without signed overflow.


## `claudaris_saturating_sub_u64`

**Header:** `include/claudaris/arithmetic/saturating_sub_u64.h`
**Implementation:** `src/claudaris_saturating_sub_u64.c`
**Prototype:** `uint64_t claudaris_saturating_sub_u64(uint64_t a, uint64_t b);`

**Contract:** Return max(a-b, 0) without unsigned underflow.


## `claudaris_size_add_checked_u32`

**Header:** `include/claudaris/arithmetic/size_add_checked_u32.h`
**Implementation:** `src/claudaris_size_add_checked_u32.c`
**Prototype:** `bool claudaris_size_add_checked_u32(uint32_t a, uint32_t b, uint32_t *sum);`

**Contract:** Add two uint32 size/count values. False for null output or overflow; on failure, leave sum unchanged.


## `claudaris_size_mul_checked_u32`

**Header:** `include/claudaris/arithmetic/size_mul_checked_u32.h`
**Implementation:** `src/claudaris_size_mul_checked_u32.c`
**Prototype:** `bool claudaris_size_mul_checked_u32(uint32_t a, uint32_t b, uint32_t *product);`

**Contract:** Multiply two uint32 size/count values. False for null output or overflow; on failure, leave product unchanged.


## `claudaris_time_convert_ceil_u64`

**Header:** `include/claudaris/arithmetic/time_convert_ceil_u64.h`
**Implementation:** `src/claudaris_time_convert_ceil_u64.c`
**Prototype:** `bool claudaris_time_convert_ceil_u64(uint64_t value, uint64_t numerator, uint64_t denominator, uint64_t *result);`

**Contract:** Store ceil(value numerator/denominator). False on zero denominator, null output, or uint64 result overflow; failure preserves output.


## `claudaris_time_convert_floor_u64`

**Header:** `include/claudaris/arithmetic/time_convert_floor_u64.h`
**Implementation:** `src/claudaris_time_convert_floor_u64.c`
**Prototype:** `bool claudaris_time_convert_floor_u64(uint64_t value, uint64_t numerator, uint64_t denominator, uint64_t *result);`

**Contract:** Store floor(value numerator/denominator). False on zero denominator, null output, or uint64 result overflow; failure preserves output.


## `claudaris_time_duration_absdiff_u64`

**Header:** `include/claudaris/arithmetic/time_duration_absdiff_u64.h`
**Implementation:** `src/claudaris_time_duration_absdiff_u64.c`
**Prototype:** `uint64_t claudaris_time_duration_absdiff_u64(uint64_t a, uint64_t b);`

**Contract:** Return ordinary unsigned magnitude |a-b|; this is not modular wrap math.


## `claudaris_time_duration_clamp_u64`

**Header:** `include/claudaris/arithmetic/time_duration_clamp_u64.h`
**Implementation:** `src/claudaris_time_duration_clamp_u64.c`
**Prototype:** `bool claudaris_time_duration_clamp_u64(uint64_t duration, uint64_t lower, uint64_t upper, uint64_t *result);`

**Contract:** Clamp duration to inclusive [lower, upper]. False for invalid bounds or null output; failure leaves result unchanged.


## `claudaris_time_scale_ratio_u64`

**Header:** `include/claudaris/arithmetic/time_scale_ratio_u64.h`
**Implementation:** `src/claudaris_time_scale_ratio_u64.c`
**Prototype:** `bool claudaris_time_scale_ratio_u64(uint64_t value, uint64_t numerator, uint64_t denominator, uint64_t *result);`

**Contract:** Store nearest-even(value numerator / denominator). False for zero denominator, null output, or uint64 result overflow; failure preserves it.
