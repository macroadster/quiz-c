# Problem 023: Usual Arithmetic Conversions With Mixed Signs

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `usual-arithmetic-conversions`, `signed-unsigned`, `integer-promotion`, `comparison`

## Problem Statement

The following code performs a division involving mixed signed and unsigned types. Pay close attention to the usual arithmetic conversions and their interaction with negative values. Assume `sizeof(int) == 4` and `sizeof(long) == 8`.

```c
#include <stdio.h>

int main(void) {
    int a = -1;
    unsigned int b = 2;
    long c = a / b;
    printf("%ld\n", c);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 0
- B) -1
- C) 2147483647
- D) Undefined behavior
