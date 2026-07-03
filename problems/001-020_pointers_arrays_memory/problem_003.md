# Problem 003: Pointer Arithmetic Past Array Bounds

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `pointer-arithmetic`, `undefined-behavior`, `out-of-bounds`

## Problem Statement

A programmer forms a pointer that goes two elements past the end of an array, then subtracts to bring it back within range before dereferencing. They believe this is safe because the final pointer is within bounds.

```c
#include <stdio.h>

int main(void) {
    int a[5] = {10, 20, 30, 40, 50};
    int *p = a + 5;       // one past the end — legal
    int *q = p + 1;       // two past the end
    int *r = q - 3;       // back to a[3]?
    printf("%d\n", *r);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Prints 40 because `r` points to `a[3]`
- B) Prints 30 because `r` points to `a[2]`
- C) Undefined behavior because `q = p + 1` forms a pointer more than one element past the end of the array
- D) Undefined behavior only if `r` is actually dereferenced, but forming `q` is legal
