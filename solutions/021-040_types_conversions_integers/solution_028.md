# Problem 028: INT_MIN Negation — Solution

## Answer

**Correct: D)**

`INT_MIN` on a 32-bit two's complement system is -2147483648. The mathematical negation of this value is +2147483648, but `INT_MAX` is 2147483647. The result +2147483648 is not representable in `int`.

The unary minus operator computes the negation of its (promoted) operand (C11 §6.5.3.3). If the operand is `INT_MIN`, the result cannot be represented as an `int`, which constitutes signed integer overflow. Signed integer overflow is undefined behavior per C11 §6.5/5.

Even though many implementations would produce -2147483648 (wrapping around in two's complement), the C standard does not guarantee this. A conforming compiler may optimize under the assumption that signed overflow never occurs, potentially leading to surprising behavior.

## Common LLM Mistakes

1. **Choosing option C (-2147483648):** LLMs often assume two's complement wrap-around semantics for signed overflow, which is common in practice but is undefined behavior per the standard.
2. **Choosing option A (2147483648):** This value cannot fit in an `int`, so it could not be the result of `-x` where `x` is `int`.
3. **Confusing signed and unsigned overflow:** Unsigned integer overflow wraps around and is well-defined, but signed overflow is UB — LLMs sometimes conflate the two.

## Key Concepts

- Negation of `INT_MIN` is undefined behavior because the result is not representable in `int` (C11 §6.5/5)
- In two's complement, `|INT_MIN|` is one greater than `INT_MAX`, making negation impossible within the type
- Signed integer overflow is undefined behavior in C, unlike unsigned overflow which wraps around
