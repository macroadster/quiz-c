# Problem 031: Floating-Point Precision and Equality

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `floating-point`, `precision`, `equality`, `double`

## Problem Statement

The following code performs a series of floating-point arithmetic operations and checks for exact equality. Consider IEEE 754 double-precision semantics:

```c
#include <stdio.h>

int main(void) {
    double a = 0.1 + 0.2;
    double b = 0.3;
    double c = 1.0 / 3.0;
    double d = c + c + c;
    printf("%d %d\n", (a == b), (d == 1.0));
    return 0;
}
```

## Question

What is the output of this program? (Assume IEEE 754 double precision, no excess precision)

## Options

- A) 0 0
- B) 1 1
- C) 0 1
- D) 1 0
