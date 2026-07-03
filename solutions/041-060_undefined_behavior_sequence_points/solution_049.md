# Problem 049: Signed vs Unsigned Negation — Solution

## Answer

**Correct: C)**

Negating `INT_MIN` is undefined behavior. In two's complement with 32-bit int, `INT_MIN` is `-2147483648` and `INT_MAX` is `2147483647`. The mathematical result of `-INT_MIN` is `2147483648`, which exceeds `INT_MAX` and cannot be represented as a signed `int`. Since signed integer overflow is undefined behavior in C11 (§6.5p5), the expression `-x` when `x == INT_MIN` triggers UB.

The function `safe_abs` is not actually safe: when `x` is `INT_MIN`, it takes the `else` branch (since `INT_MIN < 0`) and computes `-INT_MIN`, which is UB. The fact that on most two's complement machines this would "wrap" to `INT_MIN` itself is irrelevant — the compiler is not obligated to produce that result, and an optimizing compiler may transform this code in unexpected ways. A truly safe absolute value function must explicitly check for `INT_MIN` before negating, or use unsigned arithmetic.

## Common LLM Mistakes

1. **Choosing option B (wraps to INT_MIN):** LLMs often reason in two's complement and produce the "expected" wrap-around result. While this is what happens on many machines at `-O0`, it is UB and optimizing compilers may not preserve this behavior.
2. **Thinking `-x` is defined because the function checks `x >= 0` first:** The check doesn't help for `INT_MIN`; it correctly identifies `INT_MIN` as negative but then negates it, causing UB.
3. **Answering INT_MAX (option A):** Some LLMs think the compiler clamps the result. No such clamping is required; the behavior is simply undefined.

## Key Concepts

- `-INT_MIN` overflows signed `int` in two's complement and is undefined behavior (C11 §6.5p5)
- The asymmetry of two's complement: `|INT_MIN| > INT_MAX`, so negation cannot be represented
- Compiler optimizations may assume negation of `int` never overflows, potentially removing "impossible" branches
- Safe absolute value requires either an explicit `INT_MIN` check or casting to unsigned first
