# Problem 050: Integer Promotion and Unsigned Arithmetic Surprise — Solution

## Answer

**Correct: C)**

This is undefined behavior due to integer promotion rules. When `unsigned short` values are used in an arithmetic expression, they undergo integer promotion (C11 §6.3.1.1p2). Since the range of `unsigned short` (0 to 65535 for 16-bit) can be fully represented by `signed int` (range approximately ±2 billion for 32-bit), both `a` and `b` are promoted to `signed int`, NOT to `unsigned int`.

The multiplication is therefore performed as `(signed int)50000 * (signed int)50000 = 2,500,000,000`. However, the maximum value of a 32-bit signed int is `2,147,483,647` (INT_MAX). Since `2,500,000,000 > 2,147,483,647`, the multiplication overflows `signed int`, which is undefined behavior (C11 §6.5p5).

This is a particularly insidious trap: the programmer used `unsigned short` variables expecting unsigned arithmetic, but integer promotion converts them to `signed int`. The assignment to `unsigned int result` doesn't help because the UB occurs *during* the multiplication, before the assignment.

## Common LLM Mistakes

1. **Assuming unsigned types stay unsigned through promotions:** LLMs often think `unsigned short * unsigned short` yields an `unsigned` result. Integer promotion rules promote `unsigned short` to `signed int` (not `unsigned int`) when `int` can represent all values of `unsigned short`.
2. **Choosing option D (promotes to unsigned int):** This is the most attractive wrong answer. `unsigned short` promotes to `signed int`, not `unsigned int`, because the signed type can represent all values of the unsigned type.
3. **Focusing on the assignment target type:** The target `unsigned int result` is irrelevant because the overflow UB occurs in the multiplication expression, before the result is converted for assignment.

## Key Concepts

- Integer promotion converts `unsigned short` to `signed int` when `int` can represent all `unsigned short` values (C11 §6.3.1.1p2)
- The promotion target is `signed int`, not `unsigned int`, which means signed overflow rules apply
- UB in an expression occurs at the point of the expression, not at the point of assignment
- To force unsigned arithmetic, explicitly cast: `(unsigned int)a * (unsigned int)b`
