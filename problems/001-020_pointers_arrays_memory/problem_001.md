# Problem 001: Pointer Arithmetic Through char* Cast

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `pointer-arithmetic`, `casting`, `byte-offset`

## Problem Statement

A programmer uses a `char*` cast to perform byte-level pointer arithmetic on an integer array, then casts back to `int*` and dereferences the result. They also compute the difference between the resulting pointer and the original using pointer subtraction.

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    int arr[5] = {10, 20, 30, 40, 50};
    int *p = arr;
    int *q = (int *)((char *)p + 8);
    printf("%d\n", *q);
    printf("%td\n", q - p);
    return 0;
}
```

## Question

Assuming `sizeof(int) == 4` and `sizeof(char) == 1`, what is the output of this program?

## Options

- A) 30 followed by 8
- B) 20 followed by 2
- C) Undefined behavior because casting between `int*` and `char*` violates strict aliasing
- D) 30 followed by 2
