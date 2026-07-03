# Problem 005: Array Decay in sizeof vs Ternary — Solution

## Answer

**Correct: B)**

The output is `20` followed by `8`. 

For `sizeof(a)`: When `sizeof` is applied directly to an array name, the array does not decay — `sizeof(a)` is `5 * 4 = 20`.

For `sizeof(1 ? a : b)`: The ternary operator (`?:`) is an expression context in which arrays decay to pointers. Per C11 §6.5.15/3 and §6.3.2.1/3, when arrays appear as operands of most operators (including `?:`), they decay to pointers to their first elements. The type of `1 ? a : b` is therefore `int*`, not `int[5]`. So `sizeof(1 ? a : b)` evaluates to `sizeof(int*)` = `8`.

Note that `sizeof` itself does NOT cause array decay — `sizeof` is one of the explicit exceptions listed in C11 §6.3.2.1/3 (along with `&` and string literal initialization). However, the `sizeof` here is applied to the *result* of the ternary expression, which has already decayed.

## Common LLM Mistakes

1. **Believing sizeof prevents decay in subexpressions:** LLMs often reason that since `sizeof` doesn't evaluate its operand and doesn't cause decay, the arrays inside the ternary also won't decay. But the decay happens because of the ternary operator, not because of `sizeof`. The type of the entire ternary expression is `int*`.
2. **Selecting "20 20":** LLMs may think that since the ternary is inside `sizeof` and `sizeof` doesn't evaluate, no decay occurs. But type determination still happens — the type of the ternary expression is computed even though the expression is not evaluated.
3. **Selecting "compile error":** Some LLMs think arrays cannot be ternary operands. They can — they simply decay to pointers first, and the ternary result has pointer type.

## Key Concepts

- `sizeof` is an exception to array-to-pointer decay, but this only applies to the *direct* operand of `sizeof` (C11 §6.3.2.1/3)
- The ternary operator causes its array operands to decay to pointers (C11 §6.5.15)
- Even inside an unevaluated `sizeof`, the *type* of subexpressions is still fully determined — arrays in ternary operands decay for type purposes
