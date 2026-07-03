# Problem 033: Float-to-Int Conversion Overflow — Solution

## Answer

**Correct: B)**

`3.0e10f` is 30,000,000,000 (30 billion). The maximum value of a 32-bit `int` is 2,147,483,647, and the maximum value of a 32-bit `unsigned int` is 4,294,967,295. Since 30 billion exceeds both ranges, both conversions are problematic.

Per C11 §6.3.1.4¶1, when a finite floating-point value is converted to an integer type and the value (after truncation toward zero) cannot be represented in the integer type, the behavior is **undefined**. This applies to both `int` and `unsigned int` — the standard does not distinguish between signed and unsigned destinations for this rule. The value 30,000,000,000 exceeds `INT_MAX` (UB for `int` conversion) and also exceeds `UINT_MAX` (UB for `unsigned int` conversion).

This is different from integer-to-unsigned conversion, which wraps around modulo `UINT_MAX + 1`. The float-to-integer conversion rule does not provide modular wrap-around for unsigned types.

## Common LLM Mistakes

1. **Thinking unsigned int conversion wraps around:** LLMs often apply the integer-to-unsigned modular arithmetic rule (C11 §6.3.1.3) to float-to-unsigned conversion, but C11 §6.3.1.4 defines a separate rule for floating-to-integer conversion that specifies UB when the value is out of range.
2. **Only flagging the signed conversion as UB:** LLMs may correctly identify UB for the `int` cast but incorrectly assume the `unsigned int` cast is well-defined with wrap-around.
3. **Claiming implementation-defined behavior:** Float-to-integer overflow is undefined, not implementation-defined — this is a common confusion.

## Key Concepts

- Converting a floating-point value to an integer type is UB if the truncated value is not representable (C11 §6.3.1.4¶1)
- This UB applies to both signed and unsigned integer destinations — float-to-unsigned does NOT wrap around
- Integer-to-unsigned conversion (modular wrap) and float-to-unsigned conversion have different rules
