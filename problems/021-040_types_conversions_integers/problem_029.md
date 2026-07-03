# Problem 029: Unsigned Overflow Semantics

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `unsigned-overflow`, `wrap-around`, `modular-arithmetic`, `well-defined`

## Problem Statement

The following code manipulates unsigned integers near their maximum value. Consider the arithmetic carefully:

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    unsigned int a = UINT_MAX;
    unsigned int b = a + 1;
    unsigned int c = a + a;
    printf("%u %u\n", b, c);
    return 0;
}
```

## Question

What is the output of this program? (Assume 32-bit `unsigned int`)

## Options

- A) Undefined behavior for both additions
- B) 0 4294967294
- C) 0 4294967295
- D) 1 4294967294
