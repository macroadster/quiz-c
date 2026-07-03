# Problem 010: Null Pointer Comparison Across Types — Solution

## Answer

**Correct: B)**

The program prints `ABC`. Here's the analysis of each comparison:

1. `p == (int *)0`: Both are null pointers of type `int*`. All null pointers of the same type compare equal. Prints `A`. ✅

2. `(void *)p == (void *)q`: Both `p` and `q` are null pointers. C11 §6.3.2.3/3 guarantees that converting any null pointer to `void*` yields a null `void*`. Two null `void*` pointers compare equal. Prints `B`. ✅

3. `fp == 0`: The integer constant `0` is a null pointer constant (C11 §6.3.2.3/3). Comparing a function pointer to a null pointer constant is well-defined — it checks if `fp` is a null function pointer. Since `fp` was initialized to `0`, this is true. Prints `C`. ✅

4. `(void *)fp == (void *)p`: Converting a function pointer to `void*` is NOT defined by the C standard. C11 §6.3.2.3/1 defines conversions between object pointer types and `void*`, but function pointers are not object pointers. C11 §6.3.2.3 does not define a conversion from function pointer to `void*`. This makes the cast `(void *)fp` a constraint violation or undefined behavior (depending on interpretation). The behavior is not guaranteed. ❌

POSIX defines this conversion, but strict C11 does not.

## Common LLM Mistakes

1. **Thinking all pointer types can convert to `void*` (selecting A):** LLMs commonly assume `void*` is a universal pointer type for ALL pointers. In C11, `void*` only covers object pointers — function pointer to `void*` conversion is not defined by the standard.
2. **Thinking `fp == 0` is invalid (selecting C):** LLMs may confuse comparing a function pointer to a null pointer constant (valid) with comparing a function pointer to `void*` (not portable). The integer `0` as a null pointer constant works with any pointer type, including function pointers.
3. **Confusing POSIX guarantees with C standard guarantees:** POSIX requires function pointers to be convertible to `void*` (for `dlsym`), but this is a POSIX extension, not a C standard requirement.

## Key Concepts

- `void*` in C11 is only defined for object pointer conversions (C11 §6.3.2.3/1) — function pointer to `void*` is NOT defined
- The null pointer constant `0` can be compared to any pointer type, including function pointers (C11 §6.3.2.3/3)
- POSIX extends C by requiring function pointer ↔ `void*` convertibility, but this is not portable C
