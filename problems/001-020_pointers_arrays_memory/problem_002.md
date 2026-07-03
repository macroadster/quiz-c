# Problem 002: One-Past-the-End Pointer Subtraction

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `pointer-arithmetic`, `one-past-end`, `pointer-subtraction`

## Problem Statement

This code forms a one-past-the-end pointer and uses pointer subtraction in an expression that also involves an intermediate computation.

```c
#include <stdio.h>

int main(void) {
    int a[4] = {1, 2, 3, 4};
    int *p = a + 4;
    int *q = a + 1;
    ptrdiff_t d1 = p - q;
    ptrdiff_t d2 = (a + 4) - a;
    int *r = p - 2;
    printf("%td %td %d\n", d1, d2, *r);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 3 4 3
- B) Undefined behavior because `a + 4` dereferences past the end of the array
- C) 3 4 4
- D) Undefined behavior because pointer arithmetic creates a pointer beyond the array bounds
