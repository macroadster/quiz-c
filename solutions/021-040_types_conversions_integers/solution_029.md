# Problem 029: Unsigned Overflow Semantics — Solution

## Answer

**Correct: B)**

Unsigned integer arithmetic is performed modulo `UINT_MAX + 1` (i.e., modulo 2^32 = 4294967296 for a 32-bit unsigned int). This is well-defined behavior (C11 §6.2.5¶9).

For `b = a + 1`: `UINT_MAX + 1 = 4294967295 + 1 = 4294967296`, which modulo 4294967296 is 0.

For `c = a + a`: `UINT_MAX + UINT_MAX = 4294967295 + 4294967295 = 8589934590`, which modulo 4294967296 is `8589934590 - 4294967296 = 4294967294`. Equivalently, `UINT_MAX + UINT_MAX = 2 * UINT_MAX = 2 * (2^32 - 1) = 2^33 - 2`, and `(2^33 - 2) mod 2^32 = 2^32 - 2 = 4294967294`.

The output is `0 4294967294`.

## Common LLM Mistakes

1. **Choosing option A (undefined behavior):** Unsigned integer overflow is explicitly well-defined in C as modular arithmetic — only signed overflow is UB.
2. **Computing UINT_MAX + UINT_MAX incorrectly:** Some LLMs may compute `2 * UINT_MAX` as `UINT_MAX` (thinking it wraps to 4294967295), but the correct modular result is `UINT_MAX - 1` = 4294967294.
3. **Confusing b as 1 instead of 0:** Some LLMs might forget that `UINT_MAX + 1` wraps to 0, not 1.

## Key Concepts

- Unsigned integer overflow is well-defined in C: arithmetic is performed modulo `UINT_MAX + 1` (C11 §6.2.5¶9)
- `UINT_MAX + 1` wraps to 0 in unsigned arithmetic
- `UINT_MAX + UINT_MAX` wraps to `UINT_MAX - 1` (i.e., 2^N - 2 where N is the bit width)
