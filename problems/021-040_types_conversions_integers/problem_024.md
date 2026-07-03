# Problem 024: Bitwise NOT on Unsigned Char

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `integer-promotion`, `bitwise-not`, `unsigned-char`, `width`

## Problem Statement

A programmer applies the bitwise NOT operator to an `unsigned char` and checks the result against an expected value. Consider the following code:

```c
#include <stdio.h>

int main(void) {
    unsigned char x = 0;
    if (~x == 0xFF)
        printf("A\n");
    else if (~x == -1)
        printf("B\n");
    else
        printf("C\n");
    return 0;
}
```

## Question

What is the output of this program? (Assume `sizeof(int) == 4`, two's complement)

## Options

- A) A
- B) B
- C) C
- D) Undefined behavior
