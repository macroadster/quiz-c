# Problem 091: Bit-field Promotion and Arithmetic — Solution

## Answer

**Correct: C)**

Both `s.x` and `s.y` are `unsigned int : 16` bit-fields. Per C11 §6.3.1.1p2, integer promotion rules for bit-fields state: "If an `int` can represent all values of the original type (as restricted by the width, for a bit-field), the value is converted to an `int`."

A 16-bit unsigned field has values 0–65535. Since `int` (32-bit) can represent all these values, both `s.x` and `s.y` are promoted to `int` (signed), *not* `unsigned int`.

Now: `s.x * s.y` becomes `(int)50000 * (int)50000 = 2,500,000,000`. But the maximum value of a 32-bit signed `int` is 2,147,483,647. The multiplication overflows signed `int`, which is undefined behavior per C11 §6.5p5.

Since the multiplication produces undefined behavior, the entire expression `(s.x * s.y) / s.x` has undefined behavior. The result is unpredictable.

## Common LLM Mistakes

1. **Assuming unsigned arithmetic (A):** LLMs often assume that `unsigned int` bit-fields remain unsigned after promotion. But the promotion rule promotes to *signed* `int` when `int` can represent all values of the bit-field. A 16-bit unsigned field fits in 32-bit signed `int`, so promotion is to `int`.
2. **Computing the wrong overflow result (B):** Some LLMs recognize the overflow but attempt to compute a specific wrapped value as if signed overflow has defined wrapping semantics. Signed integer overflow is UB — there is no "correct wrapped result."
3. **Thinking promotion preserves unsigned (D):** LLMs may think `unsigned int : 16` promotes to `unsigned int`. The promotion rules are based on whether all values of the bit-field *fit* in `int`, not on the declared type's signedness.

## Key Concepts

- Bit-field integer promotion follows C11 §6.3.1.1p2: promote to `int` if `int` can represent all values of the bit-field, otherwise to `unsigned int`.
- An `unsigned int : 16` bit-field (values 0–65535) is promoted to *signed* `int`, not `unsigned int`, because `int` can represent all those values.
- Signed integer overflow is undefined behavior (C11 §6.5p5), even when the original values were from unsigned bit-fields.
