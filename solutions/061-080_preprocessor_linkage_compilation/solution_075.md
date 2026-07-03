# Problem 075: Static vs Extern Linkage Conflict — Solution

## Answer

**Correct: C)**

This tests a subtle rule about the interaction of `static` and `extern` declarations. Per C11 §6.2.2¶4: "For an identifier declared with the storage-class specifier `extern` in a scope in which a prior declaration of that identifier is visible, if the prior declaration specifies internal or external linkage, the linkage of the identifier at the later declaration is the same as the linkage specified at the prior declaration."

In this code:
1. `static int counter = 10;` at file scope declares `counter` with **internal linkage**.
2. Inside `increment()`, `extern int counter;` declares `counter` with `extern`. But since a prior declaration with internal linkage is visible (the `static` declaration at file scope), the `extern` declaration takes on the **same** (internal) linkage.
3. Therefore, the `extern int counter;` inside `increment()` refers to the **same** `counter` as the `static int counter = 10;` at file scope.

Tracing execution:
- `increment()` increments `counter` from 10 to 11.
- `increment()` increments `counter` from 11 to 12.
- `printf("%d\n", counter)` in `main` prints `counter` = **12**.

The output is `12`.

## Common LLM Mistakes

1. **Thinking `extern` always means external linkage:** LLMs often assume that `extern int counter;` inside a function always refers to an externally-linked symbol. But C11 §6.2.2¶4 explicitly states that if a prior declaration with internal linkage is visible, the `extern` declaration inherits that internal linkage.
2. **Predicting a linker error:** LLMs may think that `extern int counter;` creates a reference to an external symbol that doesn't exist, leading to a linker error. In reality, the `extern` declaration finds the prior `static` declaration and refers to the same object.
3. **Predicting a compilation error:** While declaring the same identifier with both `static` and `extern` sounds contradictory, C11 explicitly defines the semantics: `extern` defers to the prior `static` declaration's linkage.

## Key Concepts

- `extern` inside a block scope inherits the linkage of any prior visible declaration of the same identifier (C11 §6.2.2¶4)
- This means `extern int x;` can refer to an internal-linkage (static) object if a `static int x;` is visible at an outer scope
- This rule is unique to C — in C++, declaring something `extern` when it was previously `static` is ill-formed
