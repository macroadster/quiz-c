# Problem 037: Implicit Truncation in Assignment

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `implicit-conversion`, `truncation`, `assignment`, `narrowing`

## Problem Statement

The following code assigns values between integer types of different widths. Trace the value through each narrowing conversion carefully:

```c
#include <stdio.h>

int main(void) {
    unsigned int a = 0xDEADBEEF;
    unsigned short b = a;
    unsigned char c = a;
    signed char d = 0xFF;
    printf("%04X %02X %d\n", b, c, d);
    return 0;
}
```

## Question

What is the output of this program? (Assume `short` = 16 bits, `char` = 8 bits, `char` is signed)

## Options

- A) BEEF EF 255
- B) BEEF EF -1
- C) DEAD DE 255
- D) BEEF EF 127
