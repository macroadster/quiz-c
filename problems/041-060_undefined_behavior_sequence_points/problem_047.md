# Problem 047: Character Pointer Aliasing Exception

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `strict-aliasing`, `character-type`, `aliasing-exception`, `memcpy`

## Problem Statement

A programmer knows that strict aliasing has an exception for `char*` and `unsigned char*` — they can alias any type. They apply this knowledge to implement their own type-punning of a `double` to examine its bytes. However, they get confused about the directionality of the aliasing rule.

```c
#include <stdio.h>

int main(void) {
    unsigned char buf[sizeof(double)];
    buf[0] = 0x00; buf[1] = 0x00; buf[2] = 0x00; buf[3] = 0x00;
    buf[4] = 0x00; buf[5] = 0x00; buf[6] = 0xF0; buf[7] = 0x3F;

    double *dp = (double *)buf;
    printf("%.1f\n", *dp);
    return 0;
}
```

## Question

What happens when this program is compiled with a strictly conforming C11 compiler?

## Options

- A) Prints `1.0` — the bytes represent IEEE 754 double for 1.0 on little-endian, and `char*` aliasing works both ways
- B) Undefined behavior — the aliasing exception only allows a `char*` to access an object of another type, NOT a `double*` to access a `char` array; plus `buf` may not be properly aligned for `double`
- C) Implementation-defined — the output depends on the byte order
- D) Prints `0.0` — the first four bytes are zero so the double reads as zero
