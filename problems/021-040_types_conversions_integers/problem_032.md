# Problem 032: NaN Comparisons

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `floating-point`, `NaN`, `comparison`, `IEEE-754`

## Problem Statement

The following code exercises the comparison behavior of NaN (Not a Number) values. Consider IEEE 754 semantics:

```c
#include <stdio.h>
#include <math.h>

int main(void) {
    double nan_val = NAN;
    int a = (nan_val == nan_val);
    int b = (nan_val != nan_val);
    int c = (nan_val < 0.0);
    int d = (nan_val >= 0.0);
    printf("%d%d%d%d\n", a, b, c, d);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 0100
- B) 0110
- C) 1000
- D) 0101
