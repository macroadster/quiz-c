# Problem 070: #if Arithmetic and Signed/Unsigned Semantics — Solution

## Answer

**Correct: B)**

The key is determining the type of `0xFFFFFFFF` in preprocessor arithmetic. Per C11 §6.4.4.1¶5, an unsuffixed hexadecimal constant is typed as the first type in the list `int`, `unsigned int`, `long int`, `unsigned long int`, `long long int`, `unsigned long long int` that can represent its value. Since `0xFFFFFFFF` = 4294967295, which exceeds `INT_MAX` (2147483647 for 32-bit int), it becomes `unsigned int`. In preprocessor arithmetic (C11 §6.10.1¶4), all unsigned types act as `uintmax_t`, so `X` has value 4294967295 with unsigned type.

- `#if X > 0`: `X` is `uintmax_t` 4294967295, and `0` is signed. By the usual arithmetic conversions, the signed `0` is converted to `uintmax_t` (still 0). `4294967295 > 0` is **true**. Prints **A**.

- `#if X > -1`: `-1` has signed type `intmax_t`. By the usual arithmetic conversions (C11 §6.3.1.8), when comparing `uintmax_t` and `intmax_t` (same rank), the signed operand is converted to `uintmax_t`. `-1` converted to `uintmax_t` becomes `2^64 - 1` = 18446744073709551615. Now `4294967295 > 18446744073709551615` is **false**. Prints **D**.

- `#if X + 1 == 0`: `X` is `uintmax_t` 4294967295. `1` is signed, converted to `uintmax_t` → 1. `4294967295 + 1 = 4294967296` (no wrap because `uintmax_t` is 64-bit). `4294967296 == 0` is **false**. Prints **F**.

Output: `A` then `D` then `F`.

## Common LLM Mistakes

1. **Treating `0xFFFFFFFF` as signed -1:** LLMs may think `0xFFFFFFFF` is -1 in two's complement. But for unsuffixed hex constants, C tries unsigned types when the value exceeds the signed type's range, so it becomes `unsigned int` with value 4294967295, not -1.
2. **Forgetting signed-to-unsigned conversion in mixed comparisons:** When comparing `uintmax_t` X with `intmax_t` -1, the signed operand is converted to unsigned. `-1` as `uintmax_t` becomes `2^64 - 1`, a huge value, making `X > -1` counterintuitively false.
3. **Assuming `X + 1` wraps to zero:** In 32-bit unsigned arithmetic, `0xFFFFFFFF + 1` wraps to `0`. But in preprocessor arithmetic, `X` is `uintmax_t` (64-bit unsigned), so `4294967295 + 1 = 4294967296`, which does not wrap.

## Key Concepts

- Preprocessor integer constants follow the same typing rules as C proper (C11 §6.4.4.1), then are widened to `intmax_t`/`uintmax_t`
- The usual arithmetic conversions apply in `#if` expressions: mixing `uintmax_t` and `intmax_t` converts the signed value to unsigned, potentially turning small negative numbers into very large positive values
- All preprocessor arithmetic uses at least 64-bit width (`intmax_t` is at least `long long`), so 32-bit wrapping behavior does not occur
