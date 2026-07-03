# Problem 059: Left Shift of Signed Integer — Solution

## Answer

**Correct: C)**

Left-shifting a signed integer is governed by C11 §6.5.7p4, which states: "The result of `E1 << E2` is `E1` left-shifted `E2` bit positions... If `E1` has a signed type and nonnegative value, and `E1 × 2^E2` is representable in the result type, then that is the resulting value; **otherwise, the behavior is undefined.**"

In this code, `x = 1` (signed, nonnegative). The expression `1 << 31` computes `1 × 2^31 = 2,147,483,648`. The result type is `signed int` (since `x` is `int`), and `INT_MAX` for a 32-bit signed int is `2,147,483,647`. Since `2,147,483,648 > INT_MAX`, the result is not representable in `signed int`, so the behavior is undefined.

Notably, `1 << 31` would shift the 1-bit into the sign bit position. C11 specifically makes this UB for signed integers. This was a deliberate choice — the behavior of shifting into or past the sign bit is not merely implementation-defined; it is undefined.

**Important note:** C23 (N3096) changed this rule. In C23, left shift of signed integers is defined in terms of the corresponding unsigned type, so `1 << 31` would be well-defined and produce the int value corresponding to `2^31` (i.e., `INT_MIN` on two's complement, which C23 mandates). But under C11, it remains UB.

## Common LLM Mistakes

1. **Choosing option A (prints INT_MIN):** LLMs often know the two's complement bit pattern and produce the "practical" answer. While `1 << 31` often produces `INT_MIN` in practice, this is UB under C11 and the compiler is not obligated to produce this result.
2. **Confusing C11 with C23 rules:** C23 changed the signed left-shift rules to match unsigned semantics. LLMs trained on recent material may apply C23 rules to a C11 question.
3. **Thinking left-shift is always well-defined if the shift count is valid:** The shift count (31) is valid (0 ≤ 31 < 32), but the result exceeding the representable range of the signed type is what triggers UB.

## Key Concepts

- In C11, left-shifting a signed value where the mathematical result exceeds the type's range is UB (§6.5.7p4)
- Shifting into or past the sign bit of a signed integer is UB in C11
- C23 changed this rule: signed left shift is now defined in terms of unsigned arithmetic
- The shift amount being within range [0, width-1) is necessary but not sufficient; the result must also be representable
