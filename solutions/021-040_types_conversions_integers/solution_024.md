# Problem 024: Bitwise NOT on Unsigned Char — Solution

## Answer

**Correct: B)**

When `~x` is computed, `x` (an `unsigned char` with value 0) is first promoted to `int` via integer promotion (C11 §6.3.1.1). In a 32-bit int system, `x` becomes the `int` value 0 (`0x00000000`). The bitwise NOT `~` then flips all 32 bits, producing `0xFFFFFFFF`, which is the `int` representation of -1 in two's complement.

The first comparison `~x == 0xFF` compares -1 (which is `0xFFFFFFFF` as an int) to 0xFF (which is 255 as an int). These are not equal, so the first branch is not taken.

The second comparison `~x == -1` compares -1 to -1, which is true. So the program prints "B".

The key insight is that `~` does not operate on `unsigned char` — it operates on the promoted `int` type, flipping all 32 bits, not just 8 bits.

## Common LLM Mistakes

1. **Assuming ~x operates on 8 bits:** LLMs often think `~(unsigned char)0` produces `0xFF` (255), forgetting that integer promotion happens before the operator is applied.
2. **Choosing option A:** If the LLM incorrectly believes `~x` produces only an 8-bit result (0xFF), it would expect the first comparison to succeed.
3. **Choosing option C:** An LLM might think `~x` is neither 0xFF nor -1, perhaps confusing the representation or the promotion rules.

## Key Concepts

- Bitwise operators cause integer promotion on their operands before the operation (C11 §6.5.3.3)
- `~` on a promoted `int` flips all bits of the `int`, not just the original type's width
- `0xFFFFFFFF` in 32-bit two's complement `int` is -1, which is not equal to the `int` value 0xFF (255)
