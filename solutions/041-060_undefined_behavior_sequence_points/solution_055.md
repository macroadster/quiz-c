# Problem 055: Uninitialized Unsigned Char — Solution

## Answer

**Correct: B)**

Reading an uninitialized `unsigned char` is NOT undefined behavior in C11. The key is that `unsigned char` is guaranteed to have no trap representations (C11 §6.2.6.1p5: `unsigned char` uses a pure binary representation with no padding bits) and no padding bits. C11 §6.2.6.2p1 guarantees that for unsigned types, all bits participate in the value representation.

The UB rule for uninitialized variables (C11 §6.3.2.1p2) states that using an indeterminate value is UB if the object "could have been declared with the `register` storage class" AND might have a trap representation. Since `unsigned char` has no trap representations, the indeterminate value is guaranteed to be a valid value in the range 0–255 (inclusive). The value is unspecified (you cannot predict which value it will be), but reading it is not UB.

This makes `unsigned char` unique among types: it is the only type for which you can safely read an uninitialized automatic variable (assuming its address has not been taken). For all other types (including `signed char` on exotic platforms, `int`, `float`, etc.), reading an uninitialized variable whose address has never been taken is UB.

## Common LLM Mistakes

1. **Choosing "always UB" (option A):** LLMs overgeneralize the rule about uninitialized variables. The UB rule has a carve-out related to trap representations, and `unsigned char` is explicitly guaranteed to have none.
2. **Choosing option D (UB due to address never taken):** This is the most sophisticated wrong answer. While C11 §6.3.2.1p2 does mention the "register-eligible" condition, the UB only applies when the type *could* have a trap representation. `unsigned char` cannot, so the UB does not apply.
3. **Assuming zero-initialization:** `unsigned char` automatic variables are not zero-initialized. The value is unspecified, meaning it could be any value from 0 to 255.

## Key Concepts

- `unsigned char` is guaranteed to have no trap representations and no padding bits (C11 §6.2.6.1p5, §6.2.6.2p1)
- Reading an uninitialized `unsigned char` produces an unspecified value but is not UB
- For types that may have trap representations, reading an uninitialized register-eligible variable is UB (C11 §6.3.2.1p2)
- `unsigned char` is the only type where reading an uninitialized variable is guaranteed safe
