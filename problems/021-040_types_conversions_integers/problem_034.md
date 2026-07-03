# Problem 034: Const Pointer Permutations

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `const`, `pointer`, `type-qualifiers`, `compilation`

## Problem Statement

The following code declares various pointer types with `const` qualifiers. Some of these assignments produce constraint violations (compilation errors in a conforming implementation). Consider which assignments are valid:

```c
#include <stdio.h>

int main(void) {
    int x = 10;
    const int *p1 = &x;       // pointer to const int
    int *const p2 = &x;       // const pointer to int
    const int *const p3 = &x; // const pointer to const int
    
    *p1 = 20;  // Line A
    p1 = NULL; // Line B
    *p2 = 20;  // Line C
    p2 = NULL; // Line D
    *p3 = 20;  // Line E
    p3 = NULL; // Line F
    
    return 0;
}
```

## Question

Which lines produce compilation errors (constraint violations)?

## Options

- A) Lines A, D, E, F
- B) Lines A, C, D, E, F
- C) Lines A, E only
- D) Lines A, B, D, E, F
