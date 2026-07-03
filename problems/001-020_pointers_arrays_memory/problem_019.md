# Problem 019: Pointer to Array vs Array of Pointers

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `pointer-to-pointer`, `pointer-to-array`, `array-of-pointers`

## Problem Statement

A programmer works with different multi-level pointer and array declarations, trying to pass a 2D array to a function. They confuse `int (*p)[3]` with `int *p[3]`.

```c
#include <stdio.h>

void func1(int (*p)[3]) {
    printf("%d\n", p[1][2]);
}

void func2(int **p) {
    printf("%d\n", p[1][2]);
}

int main(void) {
    int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
    func1(a);
    func2((int **)a);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Prints 6 twice — both functions access `a[1][2]` correctly
- B) Both calls cause undefined behavior because `a` decays to `int*`, not `int (*)[3]` or `int**`
- C) `func1` prints 6 correctly; `func2` causes undefined behavior because a 2D array is not the same as a pointer-to-pointer
- D) Compile error: cannot convert `int[2][3]` to `int (*)[3]`
