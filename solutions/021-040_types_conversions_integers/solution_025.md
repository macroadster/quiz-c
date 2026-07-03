# Problem 025: The Classic Signed-Unsigned Comparison — Solution

## Answer

**Correct: B)**

For the comparison `a > b` where `a` is `int` (-1) and `b` is `unsigned int` (1): the usual arithmetic conversions (C11 §6.3.1.8) convert `a` to `unsigned int`. Converting -1 to `unsigned int` yields `UINT_MAX` (4294967295). So the comparison becomes `4294967295u > 1u`, which is true. Thus `c = 1`.

For the comparison `a >= 0`: both operands are `int` (the literal `0` has type `int`), so no unsigned conversion occurs. The comparison is `-1 >= 0`, which is false. Thus `d = 0`.

The output is `1 0`.

## Common LLM Mistakes

1. **Thinking -1 is less than 1 in unsigned comparison:** LLMs may apply mathematical reasoning (`-1 < 1`) without considering that `a` is converted to a very large unsigned value before the comparison.
2. **Applying unsigned conversion to the second comparison too:** The comparison `a >= 0` involves two `int` values — the literal `0` is `int`, not `unsigned`, so no unsigned conversion happens.
3. **Choosing 0 0:** An LLM that ignores the usual arithmetic conversions entirely would get both comparisons "intuitively correct" from a mathematical perspective but wrong per C semantics.

## Key Concepts

- When comparing `int` to `unsigned int`, the `int` value is converted to `unsigned int` per the usual arithmetic conversions
- A negative `int` converted to `unsigned int` becomes a very large value (wraps modulo `UINT_MAX + 1`)
- Integer literals like `0` have type `int`, not `unsigned int`, so `a >= 0` is a signed comparison
