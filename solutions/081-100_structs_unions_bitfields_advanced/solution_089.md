# Problem 089: Bit-field Signedness Surprise — Solution

## Answer

**Correct: B)**

On an implementation where plain `int` bit-fields are signed, `int a : 1` is a 1-bit signed field. A 1-bit signed two's complement integer can represent only two values: 0 and -1. The bit pattern `1` in a 1-bit signed field represents -1, not 1.

When `f.a = 1` is executed, the value 1 is converted to fit in a 1-bit signed field. Since 1 is not representable (only 0 and -1 are), the result is implementation-defined — on two's complement implementations (which is virtually all of them), the stored bit pattern is `1`, which represents -1.

When `f.a` is printed with `%d`, it undergoes integer promotion to `int`, preserving the value -1. So `printf` prints `-1`. Meanwhile, `f.b` is `unsigned int : 1`, which can hold 0 or 1, so it stores and prints `1` correctly.

The comparison `f.a == 1` compares -1 (promoted value of `f.a`) with 1, which is false. So `"not equal"` is printed.

Output: `-1 1` followed by `not equal`.

## Common LLM Mistakes

1. **Assuming `int a : 1` can hold the value 1 (A):** The most common mistake. A 1-bit signed field has range [-1, 0] in two's complement, not [0, 1]. LLMs often confuse bit-field range with unsigned range.
2. **Claiming undefined behavior for overflow (D):** Assigning an out-of-range value to a bit-field is implementation-defined, not undefined behavior (C11 §6.3.1.3p3 — for conversion to signed type, the result is implementation-defined or an implementation-defined signal is raised).
3. **Getting the printf output right but the comparison wrong (C):** Some LLMs correctly compute that `f.a` prints as `-1` after promotion but incorrectly think `f.a == 1` might still succeed due to some special comparison rule. Integer promotion promotes to `int` preserving value, so -1 ≠ 1.

## Key Concepts

- The signedness of a plain `int` bit-field is implementation-defined (C11 §6.7.2.1p10). On GCC/Clang, it is signed.
- A 1-bit signed two's complement field can hold only 0 and -1; storing 1 results in -1 (implementation-defined conversion).
- Bit-field values undergo integer promotion before use in expressions, preserving their (possibly negative) value.
