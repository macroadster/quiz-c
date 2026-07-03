# Problem 021: The Unsigned Short Multiplication Trap

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `integer-promotion`, `unsigned-short`, `signed-overflow`, `undefined-behavior`

## Problem Statement

A programmer wants to compute the product of two `unsigned short` values and store the result in an `unsigned long long`. They add an explicit cast to be safe. Consider the following code:

```c
#include <stdio.h>

int main(void) {
    unsigned short a = 50000;
    unsigned short b = 50000;
    unsigned long long result = (unsigned long long)(a * b);
    printf("%llu\n", result);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 2500000000
- B) Undefined behavior
- C) 0
- D) Compilation error
