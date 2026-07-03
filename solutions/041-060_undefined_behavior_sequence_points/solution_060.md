# Problem 060: Right Shift of Negative Value and Over-Width Shift — Solution

## Answer

**Correct: B)**

These two shift expressions have different categories of behavior:

**`a >> 1` where `a = -1` (right-shift of negative value):** C11 §6.5.7p5 states: "If `E1` has a signed type and a negative value, the resulting value is implementation-defined." This means right-shifting a negative value is NOT undefined behavior — it is implementation-defined. The implementation must document whether it performs arithmetic shift (preserving the sign bit, giving `-1`) or logical shift (filling with zeros, giving `INT_MAX`). Most implementations perform arithmetic shift, so `a >> 1` typically yields `-1`, but the standard does not mandate this.

**`c << 32` where `c = 1` and `sizeof(int) == 4`:** C11 §6.5.7p3 states: "If the value of the right operand is negative or is greater than or equal to the width of the promoted left operand, the behavior is undefined." Since `int` is 32 bits wide, shifting by 32 (which equals the width) is undefined behavior. Note: the rule says "greater than or equal to" — shifting by exactly the bit width is UB, not just shifting by more than the width.

## Common LLM Mistakes

1. **Choosing "both are UB" (option A):** LLMs often treat all shifts of negative/signed values as UB. Right-shifting a negative value is implementation-defined, not UB. The distinction matters: implementation-defined behavior must be documented; UB has no constraints.
2. **Choosing option D (both well-defined):** LLMs may assume arithmetic shift is standard behavior and that shifting by the bit width produces zero. Neither assumption is correct under the C standard.
3. **Getting the direction of the asymmetry backwards (option C):** Some LLMs confuse which operation is UB and which is implementation-defined. Right-shift of negative = impl-defined; over-width shift = UB.

## Key Concepts

- Right-shifting a negative value is implementation-defined (C11 §6.5.7p5), not UB
- Shifting by an amount ≥ the bit width of the type is UB (C11 §6.5.7p3), using "greater than or equal to"
- Arithmetic right shift (sign-extending) is the common implementation but not mandated by the standard
- The shift amount check (≥ width → UB) applies to both left and right shifts
