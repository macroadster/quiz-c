# Problem 074: Tentative Definitions and Multiple Definitions — Solution

## Answer

**Correct: C)**

C has a concept of "tentative definitions" (C11 §6.9.2¶2) that does not exist in C++. A declaration of an object at file scope that has no initializer and no storage-class specifier other than `static` is a *tentative definition*. Multiple tentative definitions of the same object within the same translation unit are permitted.

The rules for `x`:
- `int x;` — tentative definition (no initializer, no storage class). ✓
- `int x;` — another tentative definition. Permitted. ✓
- `int x = 5;` — external definition (has initializer). This is the *actual* definition. ✓
- `int x;` — tentative definition again. Permitted *even after* the external definition. ✓

At most one external definition (with initializer) is permitted within the translation unit. Since only one `int x = 5;` exists, this is fine. The tentative definitions are essentially "absorbed" by the external definition.

The rules for `y`:
- `static int y;` — tentative definition with internal linkage. ✓
- `static int y;` — another tentative definition. Permitted. ✓
- `static int y = 10;` — external definition with internal linkage. ✓

This follows the same pattern as `x`, just with `static` (internal linkage). The behavior is the same: multiple tentative definitions are permitted, and the one with an initializer becomes the external definition.

The program compiles and prints `5 10`.

## Common LLM Mistakes

1. **Thinking multiple `int x;` at file scope is an error:** LLMs often apply the one-definition rule from C++ or from within-function scope, where multiple `int x;` would be a redeclaration error. At file scope in C, declarations without initializers are tentative definitions and are permitted.
2. **Thinking tentative definitions after an actual definition are errors:** A tentative definition *after* the external definition `int x = 5;` is still valid — it's simply a declaration at that point.
3. **Confusing tentative definitions with multiple initializations:** Only one definition with an initializer is permitted (e.g., `int x = 5; int x = 10;` would be an error). But multiple declarations without initializers (tentative definitions) combined with at most one initializer are valid.

## Key Concepts

- A file-scope declaration without an initializer and without `extern` is a tentative definition (C11 §6.9.2¶2)
- Multiple tentative definitions of the same identifier are permitted within the same translation unit
- If a tentative definition exists but no external definition (no initializer), it acts as if there were a definition with `= 0` at the end of the translation unit
