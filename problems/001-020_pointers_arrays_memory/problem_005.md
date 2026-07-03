# Problem 005: Array Decay in sizeof vs Ternary

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `array-decay`, `sizeof`, `ternary-operator`

## Problem Statement

This code explores an interaction between `sizeof`, array decay, and the ternary operator. The programmer compares `sizeof` on an array directly versus `sizeof` applied to a ternary expression involving an array.

```c
#include <stdio.h>

int main(void) {
    int a[5] = {1, 2, 3, 4, 5};
    int b[5] = {6, 7, 8, 9, 10};
    printf("%zu\n", sizeof(a));
    printf("%zu\n", sizeof(1 ? a : b));
    return 0;
}
```

## Question

On a platform where `sizeof(int) == 4` and `sizeof(int*) == 8`, what is the output?

## Options

- A) 20 followed by 20
- B) 20 followed by 8
- C) 8 followed by 8
- D) Compile error: ternary operands cannot be arrays
