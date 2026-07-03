# Problem 010: Null Pointer Comparison Across Types

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `null-pointer`, `comparison`, `function-pointer`

## Problem Statement

A programmer compares various null pointers to test whether null pointers of different types are equal. They also involve a function pointer null comparison.

```c
#include <stdio.h>

int main(void) {
    int *p = 0;
    char *q = 0;
    void (*fp)(void) = 0;
    
    if (p == (int *)0)
        printf("A");
    if ((void *)p == (void *)q)
        printf("B");
    if (fp == 0)
        printf("C");
    if ((void *)fp == (void *)p)
        printf("D");
    
    printf("\n");
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) ABCD
- B) ABC — the comparison `(void *)fp == (void *)p` is undefined because converting a function pointer to `void*` is not defined by the C standard
- C) AB — comparing function pointers with `== 0` is not valid
- D) ABC — the cast `(void *)fp` triggers a compile error
