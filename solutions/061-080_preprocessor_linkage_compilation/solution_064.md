# Problem 064: Recursive Macro Expansion and Blue Paint — Solution

## Answer

**Correct: C)**

The C preprocessor prevents infinite recursion using the "blue paint" rule (C11 §6.10.3.4¶2): when a macro is being expanded and its own name reappears in the resulting replacement, that token is not expanded further.

**Tracing `printf("%d\n", A)`:** The preprocessor sees token `A`. It's a macro, so expand: `A` → `B`. Rescan: `B` is a macro, expand: `B` → `A`. Rescan: `A` is a macro, but `A` is already in the "currently expanding" set (blue-painted), so stop. The final preprocessing token is `A`. After preprocessing, this refers to the variable `int A = 10;`. So this prints **10**.

**Tracing `G(A)`:** First, the argument `A` undergoes macro expansion: `A` → `B` → `A` (blue-painted, stops). The argument is the token `A`. Now substitute into `G(x)` → `F(A + 1)`. The macro `F` is invoked with argument `A + 1`. Inside this argument, `A` is again subject to expansion (fresh expansion context for `F`): `A` → `B` → `A` (blue). Argument: `A + 1`. Substitute into `F(x)` → `A + 1 * 2`. During rescan, `A` → `B` → `A` (blue). Final tokens: `A + 1 * 2`. Due to C operator precedence, this is `A + (1 * 2)` = `10 + 2` = **12**.

The output is `10` then `12`.

## Common LLM Mistakes

1. **Assuming circular macros cause a compilation error:** The C preprocessor explicitly handles self-referential macros through the blue-paint rule — they are not errors, they simply stop expanding when the macro encounters itself.
2. **Thinking `A` expands to variable `B`'s value:** The expansion chain `A → B → A` (blue) terminates at `A`, not `B`. The final token `A` refers to the variable `A` (value 10), not variable `B` (value 20).
3. **Forgetting operator precedence in `F`:** `F(A + 1)` expands to `A + 1 * 2`, and since `*` binds tighter than `+`, this evaluates to `A + 2 = 12`, not `(A + 1) * 2 = 22`. This is the same macro-precedence trap from Problem 061.

## Key Concepts

- The blue-paint rule (C11 §6.10.3.4¶2) prevents infinite macro recursion: a macro name encountered during its own expansion is not expanded further
- Mutually recursive macros (A defined as B, B defined as A) are valid C — they terminate when the blue-paint rule fires
- The macro precedence pitfall compounds: `F(x)` is `x * 2` without parentheses, so `F(A + 1)` is `A + 1 * 2` = `A + 2`, not `(A + 1) * 2`
