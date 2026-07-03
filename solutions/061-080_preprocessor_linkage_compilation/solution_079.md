# Problem 079: Inline Functions and External Definitions in C — Solution

## Answer

**Correct: B)**

C11's `inline` semantics (§6.7.4¶6–7) differ significantly from C++. In C, a function definition with `inline` but without `extern` is an *inline definition*. An inline definition does **not** provide an external definition for the function. If any translation unit calls the function using the external name, an external definition must exist somewhere in the program.

Tracing through the code:

**`helper.h`** contains `inline int square(int x) { return x * x; }`. When included in a translation unit, this provides an *inline definition*. Per C11 §6.7.4¶7: "For a function with external linkage, the following restrictions apply: ... An inline definition of a function with external linkage shall not contain a definition of a modifiable object with static or thread storage duration, ... An inline definition does not provide an external definition for the function."

**`main.c`** includes `helper.h`, getting the inline definition of `square`. When `square(7)` is called, the compiler may choose to inline the call (using the inline definition) or emit an external reference. At `-O0`, the compiler typically does **not** inline and emits an external reference to `square`.

**`helper.c`** includes `helper.h` and then declares `extern inline int square(int x);`. Per C11 §6.7.4¶7: "If all of the file scope declarations for a function in a translation unit include the `inline` function specifier without `extern`, then the definition in that translation unit is an inline definition." The `extern inline` declaration in `helper.c` means not all declarations use `inline` without `extern`, so this translation unit provides an **external definition** of `square`.

Therefore, `helper.c` provides the required external definition, and `main.c`'s call to `square(7)` is resolved by the linker. The program compiles, links, and prints **49**.

## Common LLM Mistakes

1. **Applying C++ `inline` semantics:** In C++, `inline` functions in headers provide definitions that satisfy the ODR across all translation units. In C, `inline` without `extern` does *not* provide an external definition — this is the most common confusion.
2. **Thinking `extern inline` is invalid in C:** `extern inline` is perfectly valid in C11. It's the mechanism used to provide an external definition for a function that has an inline definition in a header.
3. **Thinking the inline definition alone is sufficient:** At `-O0` or when the compiler chooses not to inline, an external reference to `square` is emitted. Without `helper.c` providing the external definition, a linker error would occur.

## Key Concepts

- In C, `inline` without `extern` provides only an inline definition, not an external definition (C11 §6.7.4¶7)
- `extern inline` in C provides the external definition for a function whose inline definition exists in a header
- This is the opposite of C++, where `inline` in a header is sufficient for all translation units — the C model requires explicit `extern inline` in exactly one translation unit
