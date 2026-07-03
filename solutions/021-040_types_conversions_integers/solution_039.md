# Problem 039: Ternary Operator Type Conversion — Solution

## Answer

**Correct: A)**

The conditional (ternary) operator `?:` applies the usual arithmetic conversions to its second and third operands to determine the common type of the expression (C11 §6.5.15¶5).

For `flag ? sc : ui`: the operands `sc` (type `signed char`) and `ui` (type `unsigned int`) undergo the usual arithmetic conversions. First, `signed char` is promoted to `int` via integer promotion. Then `int` vs `unsigned int` — since they have the same rank and `int` cannot represent all values of `unsigned int`, both are converted to `unsigned int`. The type of the entire ternary expression is `unsigned int`.

Therefore `sizeof(flag ? sc : ui) == sizeof(unsigned int)` is true (1), and `printf` outputs `1`.

For `result = flag ? sc : ui`: since `flag` is 1 (truthy), the expression evaluates `sc`, but the **type** of the result is `unsigned int` (determined by the usual arithmetic conversions of the 2nd and 3rd operands). `sc` is -1, which is first promoted to `int` (-1), then converted to `unsigned int`: `(unsigned int)(-1) = 4294967295`. So `result = 4294967295`.

The output is `1` then `4294967295`.

## Common LLM Mistakes

1. **Thinking the ternary returns the type of the selected branch:** LLMs may think that since `flag` is true, the result type is `signed char` (the type of `sc`). But the type is always the common type of both branches.
2. **Expecting -1 or 255:** LLMs might think the value is -1 (forgetting unsigned conversion) or 255 (incorrectly applying truncation to 8-bit char range).
3. **Forgetting integer promotion of signed char:** Before the usual arithmetic conversions, `signed char` is promoted to `int` (not directly to `unsigned int`), though the final result type is the same.

## Key Concepts

- The conditional operator applies usual arithmetic conversions to its 2nd and 3rd operands to determine the result type (C11 §6.5.15)
- The result type is the common type regardless of which branch is actually selected at runtime
- `signed char` → `int` → `unsigned int` promotion chain means `-1` becomes `UINT_MAX` (4294967295)
