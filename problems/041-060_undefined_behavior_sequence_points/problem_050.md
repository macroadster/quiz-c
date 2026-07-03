# Problem 050: Integer Promotion and Unsigned Arithmetic Surprise

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `signed-overflow`, `integer-promotion`, `unsigned-arithmetic`, `well-defined`

## Problem Statement

A programmer works with `unsigned short` values and multiplies them, expecting unsigned (wrapping) arithmetic. However, they don't account for integer promotion rules.

```c
#include <stdio.h>

int main(void) {
    unsigned short a = 50000;
    unsigned short b = 50000;
    unsigned int result = a * b;
    printf("%u\n", result);
    return 0;
}
```

## Question

Assuming `sizeof(short) == 2` and `sizeof(int) == 4`, what happens when this code is executed?

## Options

- A) Prints `2500000000` — the correct mathematical result fits in `unsigned int`
- B) Prints a wrapped value — unsigned multiplication wraps modulo 2^32
- C) Undefined behavior — `a` and `b` are promoted to `signed int` before multiplication, and 50000 × 50000 = 2,500,000,000 overflows `signed int` (max 2,147,483,647)
- D) Prints `2500000000` — unsigned short promotes to unsigned int, so unsigned multiplication applies
