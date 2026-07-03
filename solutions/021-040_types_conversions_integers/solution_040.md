# Problem 040: _Generic Type Dispatch — Solution

## Answer

**Correct: D)**

`_Generic` selects an association based on the **type of its controlling expression** (C11 §6.5.1.1). The type is determined at compile time using the standard type rules.

1. `type_name(c)` where `c` is `char`: the controlling expression is simply `c`, which has type `char`. No arithmetic is performed, so no integer promotion occurs. `_Generic` uses the **declared type** of the expression — since `c` is `char`, it matches the `char:` association. Output: `char`.

2. `type_name(c + s)` where `c` is `char` and `s` is `short`: the expression `c + s` triggers integer promotion of both operands to `int` (C11 §6.3.1.1), and the result type of `int + int` is `int`. `_Generic` sees `int` and selects the `int:` association. Output: `int`.

3. `type_name(f + 1.0)` where `f` is `float` and `1.0` is a `double` literal: the usual arithmetic conversions (C11 §6.3.1.8) apply. Since `double` has greater rank than `float`, the `float` operand is converted to `double`, and the result type is `double`. `_Generic` matches `double:`. Output: `double`.

The key traps: `_Generic` does NOT apply integer promotion to a standalone variable (`c` stays `char`), but arithmetic operators DO cause promotion. And `1.0` is `double` (not `float`), so `float + double` yields `double`.

## Common LLM Mistakes

1. **Thinking `_Generic(c)` is `int` due to promotion:** `_Generic` uses the type of the controlling expression without performing integer promotion on a bare variable — `c` is `char`, not `int`. Promotion only occurs in the context of arithmetic operations.
2. **Thinking `char + short` produces `short`:** Both `char` and `short` are promoted to `int` before addition, so the result type is `int`, not `short`.
3. **Thinking `float + 1.0` produces `float`:** The literal `1.0` has type `double` (not `float` — that would be `1.0f`). The usual arithmetic conversions promote `float` to `double`, making the result type `double`.

## Key Concepts

- `_Generic` uses the type of its controlling expression as determined at compile time, without applying integer promotion to standalone variables (C11 §6.5.1.1)
- Arithmetic operators cause integer promotion: `char + short` yields `int`, but just `char` alone stays `char`
- Unsuffixed floating-point literals like `1.0` are `double`, not `float` — use `1.0f` for `float`
- `float + double` yields `double` per the usual arithmetic conversions (C11 §6.3.1.8)
