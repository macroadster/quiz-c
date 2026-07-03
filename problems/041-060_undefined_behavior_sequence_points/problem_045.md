# Problem 045: Type-Punning Through Pointer Cast

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `strict-aliasing`, `type-punning`, `pointer-cast`, `undefined-behavior`

## Problem Statement

A programmer wants to inspect the raw bit pattern of a `float` value by casting its address to an `int*` and dereferencing. They believe this is a common and safe technique since they know `sizeof(float) == sizeof(int)` on their platform.

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    float f = 1.0f;
    uint32_t *p = (uint32_t *)&f;
    uint32_t bits = *p;
    printf("0x%08X\n", bits);
    return 0;
}
```

## Question

What happens when this program is compiled with a strictly conforming C11 compiler?

## Options

- A) Prints `0x3F800000` — the IEEE 754 representation of 1.0f
- B) Prints `0x00000001` — the integer value 1
- C) Undefined behavior — violates strict aliasing by accessing a `float` object through a `uint32_t` lvalue
- D) Implementation-defined — depends on the byte order but is otherwise well-defined
