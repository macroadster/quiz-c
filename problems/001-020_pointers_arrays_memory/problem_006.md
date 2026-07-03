# Problem 006: sizeof Applied to Dereferenced Pointer to Array

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `sizeof`, `pointer-to-array`, `array-decay`

## Problem Statement

A programmer creates a pointer to an array and then applies `sizeof` to different expressions involving this pointer. They're confused about when array type information is preserved.

```c
#include <stdio.h>

int main(void) {
    int a[10];
    int (*p)[10] = &a;
    printf("%zu ", sizeof(p));
    printf("%zu ", sizeof(*p));
    printf("%zu\n", sizeof(p[0]));
    return 0;
}
```

## Question

On a platform where `sizeof(int) == 4` and `sizeof(int*) == 8`, what is the output?

## Options

- A) 8 40 4
- B) 8 8 8
- C) 8 4 4
- D) 8 40 40
