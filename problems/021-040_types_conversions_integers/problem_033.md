# Problem 033: Float-to-Int Conversion Overflow

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `floating-point`, `integer-conversion`, `undefined-behavior`, `truncation`

## Problem Statement

The following code converts a floating-point value to an integer. Consider the range limits of `int` carefully:

```c
#include <stdio.h>

int main(void) {
    float f = 3.0e10f;
    int x = (int)f;
    unsigned int y = (unsigned int)f;
    printf("%d %u\n", x, y);
    return 0;
}
```

## Question

What happens when this program is executed? (Assume 32-bit `int`, IEEE 754 float)

## Options

- A) Prints a large positive number and the same unsigned value
- B) Undefined behavior for the cast to `int`; the cast to `unsigned int` is also undefined
- C) Implementation-defined behavior for both casts
- D) Undefined behavior for the cast to `int` only; `unsigned int` cast wraps around
