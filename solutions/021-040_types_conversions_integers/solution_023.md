# Problem 023: Usual Arithmetic Conversions With Mixed Signs — Solution

## Answer

**Correct: C)**

The division `a / b` involves a signed `int` operand `a` (-1) and an `unsigned int` operand `b` (2). Per the usual arithmetic conversions (C11 §6.3.1.8), when an `int` and `unsigned int` are combined, the `int` is converted to `unsigned int`.

Converting -1 to `unsigned int` yields `UINT_MAX` (4294967295 on a 32-bit system), because the conversion is defined as adding `UINT_MAX + 1` until the value is in range (C11 §6.3.1.3¶2). The division then becomes `4294967295u / 2u = 2147483647u`.

This unsigned result (2147483647) is then assigned to `long c`. Since 2147483647 is well within the range of a 64-bit `long`, the value is preserved exactly. The output is `2147483647`.

## Common LLM Mistakes

1. **Expecting signed division semantics:** LLMs commonly apply `(-1) / 2 = 0` (signed truncation toward zero), forgetting that the usual arithmetic conversions convert `a` to `unsigned int` first.
2. **Thinking long prevents the unsigned conversion:** The assignment to `long c` happens after the division is already computed in `unsigned int` — the `long` type of `c` does not affect the type of `a / b`.
3. **Claiming undefined behavior:** This is fully well-defined — unsigned conversion is defined, unsigned division is defined, and the result fits in `long`.

## Key Concepts

- The usual arithmetic conversions convert a signed type to its unsigned counterpart when both have the same rank (C11 §6.3.1.8)
- Converting a negative value to unsigned is well-defined: the result is reduced modulo `UTYPE_MAX + 1` (C11 §6.3.1.3)
- The type of a binary expression is determined by the operands, not by the variable the result is assigned to
