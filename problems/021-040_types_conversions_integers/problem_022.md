# Problem 022: Char Arithmetic and Promotion

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `integer-promotion`, `char`, `sizeof`, `usual-arithmetic-conversions`

## Problem Statement

A developer uses `sizeof` on an arithmetic expression involving `char` operands. Consider this code on a platform where `sizeof(int) == 4`:

```c
#include <stdio.h>

int main(void) {
    char a = 1, b = 2;
    printf("%zu %zu\n", sizeof(a), sizeof(a + b));
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 1 1
- B) 1 4
- C) 4 4
- D) 1 2
