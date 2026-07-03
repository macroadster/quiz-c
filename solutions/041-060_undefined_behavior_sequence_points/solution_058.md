# Problem 058: Constant-Expression Infinite Loop — Solution

## Answer

**Correct: B)**

C11 §6.8.5p6 draws a critical distinction between loops whose controlling expression IS a constant expression and those whose controlling expression is NOT. The rule states that a loop whose controlling expression is **not** a constant expression, and which performs no I/O, volatile accesses, or synchronization, **may be assumed by the implementation to terminate**. Conversely, a loop whose controlling expression IS a constant expression (like `while(1)`) is NOT subject to this assumption.

For `loop_b`: `while (always_true)` uses a non-constant controlling expression (the variable `always_true`). The loop body has no side effects, no I/O, no volatile accesses. Therefore, the compiler MAY assume this loop terminates. Since `always_true` is never modified inside the loop, the compiler might optimize the entire loop away, causing execution to fall through to `printf("after loop_b\n")`.

For `loop_a`: `while (1)` uses the constant expression `1`. The §6.8.5p6 rule does NOT apply. The compiler must preserve this infinite loop. Execution never reaches `printf("after loop_a\n")`.

So the observable behavior can be: `loop_b` is called, its loop is optimized away, "after loop_b" is printed, then `loop_a` is called and loops forever.

## Common LLM Mistakes

1. **Choosing "both loop forever" (option A):** LLMs often treat `while(always_true)` and `while(1)` identically since `always_true` is always 1. The standard explicitly distinguishes between constant and non-constant controlling expressions.
2. **Choosing "both optimized away" (option C):** LLMs may over-apply the optimization rule. `while(1)` uses a constant expression and is explicitly excluded from the assumption-of-termination rule.
3. **Not understanding what "constant expression" means in this context:** `always_true` is a non-const variable. Even though its value is provably always 1, it is not a constant expression as defined by the C standard (C11 §6.6). The compiler's abstract rule applies at the language level, not the value level.

## Key Concepts

- C11 §6.8.5p6 only applies to loops with non-constant controlling expressions
- `while (1)` is a constant-expression loop and must be preserved as an infinite loop
- `while (variable)` is not a constant-expression loop, even if the variable is provably always nonzero
- The distinction between "constant expression" (a syntactic/semantic property) and "constant value" (a runtime property) is critical
