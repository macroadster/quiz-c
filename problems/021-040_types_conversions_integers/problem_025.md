# Problem 025: The Classic Signed-Unsigned Comparison

**Difficulty:** ⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `signed-unsigned`, `implicit-conversion`, `comparison`, `usual-arithmetic-conversions`

## Problem Statement

A program uses a mix of signed and unsigned integers in comparisons. Consider this code:

```c
#include <stdio.h>

int main(void) {
    int a = -1;
    unsigned int b = 1;
    int c = a > b;
    int d = a >= 0;
    printf("%d %d\n", c, d);
    return 0;
}
```

## Question

What is the output of this program? (Assume 32-bit `int`, two's complement)

## Options

- A) 0 0
- B) 1 0
- C) 0 1
- D) 1 1
