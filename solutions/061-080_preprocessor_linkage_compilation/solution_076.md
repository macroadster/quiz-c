# Problem 076: One Definition Rule Across Translation Units — Solution

## Answer

**Correct: A)**

Both `file1.c` and `file2.c` contain a definition of `shared` at file scope with an initializer (`int shared = 42;` and `int shared = 99;`). Both have external linkage (no `static` qualifier). This is a violation of the one external definition rule (C11 §6.9¶5): "If an identifier declared with external linkage is used in an expression... there shall be exactly one external definition for the identifier in the entire program."

However, this is *not* undefined behavior in the typical sense — it's a constraint that the linker enforces. Per C11 §6.9¶5, this is a "shall" requirement outside of a constraint section, making violations undefined behavior from the standard's perspective. In practice:

- Most linkers (GNU `ld`, LLVM `lld`, MSVC link) will produce a **multiple definition error** when two translation units both define the same symbol with initializers. This is the standard linker behavior.

- The "common symbol" extension (where tentative definitions are merged) only applies to tentative definitions (without initializers), not to definitions with initializers. Since both `shared = 42` and `shared = 99` have initializers, they are *not* tentative definitions and cannot be merged.

The most likely outcome is a linker error reporting multiple definitions of `shared`.

## Common LLM Mistakes

1. **Thinking each file gets its own copy:** Without `static`, both `shared` variables have external linkage and refer to the same symbol. LLMs may confuse file scope with static/private scope.
2. **Confusing tentative definitions with initialized definitions:** The "common symbol" linker behavior (merging multiple definitions) only applies to tentative definitions without initializers. With explicit initializers, most linkers reject multiple definitions.
3. **Thinking the standard specifies "linker error" as a category:** The C standard doesn't distinguish between compilation errors and linker errors — it simply says the behavior is undefined when the one-definition rule is violated. The linker error is a quality-of-implementation behavior, not mandated by the standard.

## Key Concepts

- The C standard requires exactly one external definition for each identifier with external linkage that is used (C11 §6.9¶5)
- Definitions with initializers at file scope are external definitions, not tentative definitions — they cannot be merged by the linker's "common" mechanism
- Most linkers will produce a multiple definition error for initialized external definitions, though the standard simply calls it undefined behavior
