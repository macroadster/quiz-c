# Problem 015: Array of Function Pointers and sizeof — Solution

## Answer

**Correct: C)**

The first part (`count=3 sum=6`) is correct and well-defined: the array of function pointers works as expected. However, `sizeof(f1)` is a constraint violation under strict C11.

**Array of function pointers:** `funcs` is an array of 3 function pointers, each of type `int (*)(void)`. On a 64-bit platform, `sizeof(funcs)` = `3 * 8 = 24`, and `sizeof(funcs[0])` = `8` (size of one function pointer). So `count = 24 / 8 = 3`. The loop calls each function and sums the results: `1 + 2 + 3 = 6`. This part is well-defined.

**`sizeof(f1)`:** C11 §6.5.3.4/1 states that the operand of `sizeof` shall not have function type. `f1` is a function designator with type `int(void)` — a function type. Applying `sizeof` to a function type is a constraint violation. With `-pedantic-errors`, GCC will produce an error. With just `-pedantic`, GCC produces a warning and evaluates `sizeof(f1)` as `1` (a GCC extension). Without either flag, GCC silently returns `1`.

The question specifies `-pedantic` (which only warns, not errors), but `-pedantic-errors` would make it a hard error. The option says "constraint violation (compile error with `-pedantic-errors`)" which is the most accurate characterization of the C11 rule.

## Common LLM Mistakes

1. **Thinking `sizeof(f1)` returns the pointer size (selecting A):** LLMs may assume `f1` decays to a function pointer in all contexts. But `sizeof` is one of the few contexts where decay does NOT happen (C11 §6.3.2.1/4 exception). `sizeof` sees the function type itself, and applying `sizeof` to a function type is a constraint violation.
2. **Selecting the GCC extension behavior (selecting B):** While GCC does return `1` for `sizeof(function)` as an extension, this is NOT standard C11. With `-pedantic`, GCC warns; with `-pedantic-errors`, it errors. The question asks about strict C11 with `-pedantic`.
3. **Thinking function pointer arrays are invalid (selecting D):** Arrays of function pointers are perfectly valid in C. The syntax `int (*funcs[])(void)` is correct.

## Key Concepts

- `sizeof` applied to a function type is a constraint violation in C11 (§6.5.3.4/1)
- GCC has a non-standard extension that evaluates `sizeof(function)` as `1` — this is NOT portable C
- `sizeof` does not cause function-to-pointer decay; it sees the raw function type, unlike most other operators
