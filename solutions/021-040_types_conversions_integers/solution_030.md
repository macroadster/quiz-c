# Problem 030: Signed Overflow in Shift Expression — Solution

## Answer

**Correct: B)**

In C11, the left-shift operator `E1 << E2` for signed types has specific rules (C11 §6.5.7¶4): if `E1` has a signed type and nonnegative value, and `E1 × 2^E2` is representable in the result type, the result is `E1 × 2^E2`. Otherwise, the behavior is undefined.

For `a << 31` where `a = 1` (type `int`, 32-bit): the mathematical result is `1 × 2^31 = 2147483648`. Since `INT_MAX = 2147483647`, the value 2147483648 is **not representable** in `int`. Therefore, `a << 31` is undefined behavior under C11.

Note: C23 (N3096) changed this rule — in C23, left-shifting a 1 into the sign bit is well-defined. But under C11, it is UB.

For `c << 31` where `c = 1u` (type `unsigned int`): `1u << 31` is `2147483648u`, which is representable in `unsigned int`. This is well-defined.

## Common LLM Mistakes

1. **Thinking `1 << 31` is well-defined in C11:** Many LLMs incorrectly apply C23 rules or assume two's complement guarantees make this safe. Under C11, shifting into the sign bit is UB for signed integers.
2. **Choosing option A:** LLMs may produce the "expected" output of `-2147483648 2147483648` by reasoning about the bit pattern rather than the standard's rules.
3. **Confusing implementation-defined with undefined:** Right-shifting a negative value is implementation-defined, but left-shifting into the sign bit is undefined — these are different rules.

## Key Concepts

- In C11, `E1 << E2` is UB if `E1` is signed and `E1 × 2^E2` is not representable in the result type (C11 §6.5.7¶4)
- Left-shifting an `unsigned int` is well-defined as long as the shift count is less than the bit width
- C23 changed this rule: `1 << 31` is well-defined in C23 for two's complement, producing the most negative int value
