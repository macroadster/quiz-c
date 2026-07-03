# Problem 039: Ternary Operator Type Conversion

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `implicit-conversion`, `ternary-operator`, `usual-arithmetic-conversions`, `printf`

## Problem Statement

The ternary (conditional) operator applies the usual arithmetic conversions to its second and third operands. Consider the following code:

```c
#include <stdio.h>

int main(void) {
    int flag = 1;
    signed char sc = -1;
    unsigned int ui = 100;
    
    printf("%d\n", sizeof(flag ? sc : ui) == sizeof(unsigned int));
    
    unsigned int result = flag ? sc : ui;
    printf("%u\n", result);
    return 0;
}
```

## Question

What is the output of this program? (Assume `sizeof(int) == 4`)

## Options

- A) 1 then 4294967295
- B) 1 then -1
- C) 0 then -1
- D) 1 then 255
