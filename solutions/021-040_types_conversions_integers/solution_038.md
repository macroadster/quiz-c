# Problem 038: Boolean Conversion Subtleties — Solution

## Answer

**Correct: B)**

C11 §6.3.1.2 defines conversion to `_Bool`: "When any scalar value is converted to _Bool, the result is 0 if the value compares equal to 0; otherwise, the result is 1."

This is NOT a truncation — it's a comparison against zero. Any nonzero value converts to 1, and only zero converts to 0.

- `bool a = 42`: 42 ≠ 0, so `a = 1`.
- `bool b = 0.5`: 0.5 ≠ 0, so `b = 1`. This is a floating-point comparison — 0.5 is nonzero.
- `bool c = -1`: -1 ≠ 0, so `c = 1`.
- `(bool)256`: 256 ≠ 0, so the result is 1. Then `int d = 1`.

The output is `1 1 1 1`.

The critical subtlety is with `bool b = 0.5`: if `_Bool` conversion worked by truncation (like integer narrowing), `0.5` would truncate to 0 and then `b` would be 0. But `_Bool` conversion uses the "compare to zero" rule, not truncation.

## Common LLM Mistakes

1. **Thinking 0.5 truncates to 0:** LLMs may apply integer truncation rules to `_Bool`, producing 0 for `(bool)0.5`. But `_Bool` conversion is special — it checks for nonzero, not truncation.
2. **Thinking 256 truncates to 0:** If `_Bool` is 1-bit or 8-bit, LLMs might think 256 truncates to 0. But `_Bool` conversion always yields 0 or 1 based on whether the value is zero.
3. **Confusing _Bool with bit truncation:** Some LLMs think `_Bool` stores values by taking the least significant bit, which would make `(bool)256 = 0` since bit 0 of 256 is 0.

## Key Concepts

- Conversion to `_Bool` is defined as: result is 0 if the source value compares equal to 0; otherwise 1 (C11 §6.3.1.2)
- `_Bool` conversion is NOT truncation — it's a zero-test
- Floating-point values like 0.5 convert to `_Bool` 1 because they are nonzero
