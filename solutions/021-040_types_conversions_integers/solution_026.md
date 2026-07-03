# Problem 026: Unsigned Subtraction in a Loop Guard — Solution

## Answer

**Correct: B)**

The loop guard is `i >= 0`, where `i` has type `size_t` (an unsigned type). An unsigned value is **always** greater than or equal to zero — the comparison `i >= 0` is always true. This creates an infinite loop.

When `i` starts at 2 and decrements: `i` goes 2, 1, 0, and then `i--` causes unsigned wrap-around to `SIZE_MAX` (a very large value like 18446744073709551615 on a 64-bit system). Since `SIZE_MAX >= 0` is still true, the loop continues.

The safety guard `if (count > 6)` catches this infinite loop and prints "infinite" before the loop would run forever. The literal `0` in the comparison `i >= 0` is converted to `size_t` (value 0), and any `size_t` value is always ≥ 0u.

## Common LLM Mistakes

1. **Thinking unsigned decrement past zero terminates the loop:** LLMs may think that when `i` underflows from 0 to SIZE_MAX, the `>= 0` check somehow catches this. But unsigned values can never be negative.
2. **Expecting the output to be 3:** LLMs may mentally trace through i=2,1,0 and think the loop terminates normally after 3 iterations, not realizing that `i--` from 0 wraps around.
3. **Claiming undefined behavior:** Unsigned integer underflow is well-defined in C — it wraps modulo `SIZE_MAX + 1`. The loop is infinite but not UB.

## Key Concepts

- `size_t` is an unsigned type; the comparison `size_t_val >= 0` is always true
- Unsigned integer arithmetic wraps around modulo the maximum value plus one (C11 §6.2.5¶9)
- Backward loops with unsigned counters require alternative termination conditions (e.g., `i < n` with pre-decrement, or `i != SIZE_MAX`)
