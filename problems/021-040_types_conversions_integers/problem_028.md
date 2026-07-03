# Problem 028: INT_MIN Negation

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `signed-overflow`, `undefined-behavior`, `INT_MIN`, `negation`

## Problem Statement

A programmer attempts to compute the absolute value of `INT_MIN` manually. Consider the following code. Assume `sizeof(int) == 4` and two's complement.

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    int x = INT_MIN;
    int y = -x;
    printf("%d\n", y);
    return 0;
}
```

## Question

What happens when this program is executed?

## Options

- A) Prints 2147483648
- B) Prints 2147483647
- C) Prints -2147483648
- D) Undefined behavior
