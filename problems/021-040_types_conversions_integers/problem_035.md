# Problem 035: Discarding Const Through Pointer Chains

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `const`, `pointer-to-pointer`, `type-qualifiers`, `constraint-violation`

## Problem Statement

The following code involves assigning between pointer-to-pointer types with different `const` qualifications. C has strict rules about implicit conversions involving qualified pointer types:

```c
#include <stdio.h>

int main(void) {
    const int x = 42;
    const int *p = &x;
    int **pp = (int **)&p;  // Cast away const from pointed-to type
    **pp = 99;
    printf("%d\n", x);
    return 0;
}
```

## Question

What happens when this program is compiled and executed?

## Options

- A) Prints 42 — the compiler optimizes based on `const`
- B) Prints 99 — the value is modified through the pointer chain
- C) Undefined behavior — modifying a `const`-qualified object
- D) Compilation error — cannot cast `const int **` to `int **`
