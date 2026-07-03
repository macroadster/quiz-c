# Problem 073: Header Inclusion and Declaration Visibility — Solution

## Answer

**Correct: C)**

In C11, the implicit function declaration rule from C89/C90 was **removed**. C89 allowed calling a function without a prior declaration, implicitly declaring it as `int func()` (returning `int`, accepting unspecified arguments). C99 and C11 removed this feature: calling a function without a visible declaration is a **constraint violation** requiring a diagnostic (C11 §6.5.2.2¶1 requires that "the expression that denotes the called function shall have type pointer to function," which requires a prior declaration).

In `main.c`, there is no `#include "funcs.h"` and no other declaration of `compute`. When `compute(5)` is called, there is no visible declaration of `compute` in that translation unit. A conforming C11 compiler **must** issue a diagnostic.

Note that the diagnostic is typically a warning (not necessarily a fatal error) in most compilers, and many compilers will still compile the code by falling back to the C89 implicit declaration behavior as an extension. The resulting program would work and print `26`. But the standard requires a diagnostic.

Option A is wrong because it implies no diagnostic is required. Option B is wrong because the standard requires a diagnostic, not necessarily a hard "compilation error." Option D describes the C89 behavior, which was removed in C99/C11.

## Common LLM Mistakes

1. **Assuming C89 implicit declaration still applies:** LLMs trained on older C code may think implicit function declarations are still valid, predicting the code compiles cleanly and prints 26. C99 removed implicit declarations, and C11 maintains this removal.
2. **Thinking the linker alone makes it work:** While the linker can resolve `compute` across translation units, the compiler must first accept the call — and without a declaration, C11 requires a diagnostic.
3. **Confusing "constraint violation" with "compilation error":** A constraint violation in C requires a diagnostic (typically a warning), but does not necessarily prevent successful compilation. Many compilers will warn and then proceed with the implicit declaration as an extension.

## Key Concepts

- C11 requires a visible declaration before any function call (C11 §6.5.2.2¶1) — implicit function declarations were removed in C99
- A constraint violation requires a diagnostic, but the standard does not specify whether it must be a warning or an error — compilers may choose
- Header files provide the mechanism for sharing declarations across translation units, but the language constraint is about visibility, not about `#include` per se
