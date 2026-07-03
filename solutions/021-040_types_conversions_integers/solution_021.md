# Problem 021: The Unsigned Short Multiplication Trap — Solution

## Answer

**Correct: B)**

The expression `a * b` involves two `unsigned short` operands. Before the multiplication is performed, integer promotion (C11 §6.3.1.1) converts both operands to `int`, since `int` can represent all values of `unsigned short` (assuming 16-bit `unsigned short` and 32-bit `int`). The multiplication `50000 * 50000 = 2,500,000,000` is then performed in type `int`. However, `INT_MAX` for a 32-bit two's complement `int` is 2,147,483,647, so 2,500,000,000 exceeds the range. This constitutes signed integer overflow, which is undefined behavior per C11 §6.5/5.

The cast `(unsigned long long)(a * b)` comes **after** the multiplication, so it does not prevent the UB — the damage is done before the cast is applied. To avoid UB, one would need to cast **before** multiplying: `(unsigned long long)a * b`.

## Common LLM Mistakes

1. **Thinking unsigned short arithmetic stays unsigned:** LLMs often forget that integer promotion converts `unsigned short` to `int` (not `unsigned int`), making the multiplication a signed operation susceptible to overflow UB.
2. **Believing the explicit cast prevents overflow:** The cast to `unsigned long long` is applied to the result of the already-overflowed expression; it's too late to help.
3. **Choosing option A (2500000000):** LLMs may compute the mathematical result and assume it just works, ignoring that `int` multiplication overflows.

## Key Concepts

- Integer promotion converts `unsigned short` to `int` (not `unsigned int`) when `int` can represent all values of the source type (C11 §6.3.1.1)
- Signed integer overflow is undefined behavior in C (C11 §6.5/5)
- A cast on the result of an expression does not retroactively change the type of the sub-expression's computation
