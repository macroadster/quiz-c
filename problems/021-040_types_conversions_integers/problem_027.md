# Problem 027: Signed-Unsigned Conversion Across Widths

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `signed-unsigned`, `implicit-conversion`, `comparison`, `long-long`

## Problem Statement

The following code mixes a negative signed value with a large unsigned value in an expression. Trace the usual arithmetic conversions carefully. Assume `sizeof(int) == 4`, `sizeof(unsigned long long) == 8`.

```c
#include <stdio.h>

int main(void) {
    int x = -1;
    unsigned int y = 1;
    
    if (x < y)
        printf("less ");
    else
        printf("not_less ");
    
    if ((long long)x < (long long)y)
        printf("less\n");
    else
        printf("not_less\n");
    
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) less less
- B) not_less less
- C) less not_less
- D) not_less not_less
