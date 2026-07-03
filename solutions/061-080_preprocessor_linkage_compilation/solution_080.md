# Problem 080: _Static_assert and Compile-Time Evaluation — Solution

## Answer

**Correct: B)**

C11 introduced `_Static_assert` (and the convenience macro `static_assert` via `<assert.h>`) for compile-time assertions. The first argument must be an *integer constant expression* (C11 §6.7.10¶3). The question is which of the four assertions qualifies.

1. **`static_assert(sizeof(struct Packet) >= 6, ...)`** — `sizeof` produces an integer constant expression (C11 §6.6¶6). This is valid. With `sizeof(char)=1`, `sizeof(int)=4`, and typical padding, `sizeof(struct Packet)` is 12 (1 byte header + 3 bytes padding + 4 bytes payload + 1 byte footer + 3 bytes padding). `12 >= 6` is true. ✓

2. **`static_assert(sizeof(int) == 4, ...)`** — `sizeof(int)` is an integer constant expression. With `sizeof(int)==4` as given, `4 == 4` is true. ✓

3. **`static_assert(sizeof(n) == sizeof(int), ...)`** — `sizeof(n)` where `n` is a variable name: `sizeof` applied to an expression does not evaluate the expression, and the result is an integer constant expression as long as the operand is not a VLA. Since `n` is `int`, `sizeof(n) == sizeof(int)` is `4 == 4` which is true. This `static_assert` appears inside a function body, which is valid — `_Static_assert` can appear anywhere a declaration can appear (C11 §6.7.10). ✓

4. **`static_assert(limit > 0, ...)`** — `limit` is declared as `const int limit = 100;`. In C (unlike C++), a `const`-qualified variable is **not** an integer constant expression. C11 §6.6¶6 lists what constitutes an integer constant expression: integer constants, character constants, `sizeof` expressions, `_Alignof` expressions, and floating constants cast to integer types. A `const int` variable is none of these. Therefore, `limit > 0` is **not** an integer constant expression, and this `static_assert` is a **constraint violation** requiring a diagnostic. ✗

The compilation fails at Line X because `limit` is not a constant expression in C.

## Common LLM Mistakes

1. **Assuming `const int` is a constant expression in C:** This is the #1 mistake. In C++, `const int x = 100;` is a constant expression, but in C, `const` only means the variable cannot be modified — it does not make it a compile-time constant. LLMs trained on C++ semantics frequently apply C++ rules here.
2. **Thinking `static_assert` cannot appear inside a function:** `_Static_assert` can appear anywhere a declaration is allowed, including inside function bodies and even inside `struct` definitions. LLMs sometimes restrict it to file scope.
3. **Thinking `sizeof` is not valid in `static_assert`:** `sizeof` with a non-VLA operand produces an integer constant expression and is perfectly valid in `_Static_assert`. LLMs may incorrectly reject it.

## Key Concepts

- In C, `const int` variables are **not** integer constant expressions — unlike C++, where `const int x = 10;` is a constant expression
- `_Static_assert` requires an integer constant expression as its first argument (C11 §6.7.10¶3)
- `sizeof` with a non-VLA operand is an integer constant expression (C11 §6.6¶6) and is valid in `_Static_assert`
- `_Static_assert` can appear anywhere a declaration can — at file scope, inside functions, and even inside `struct`/`union` definitions
