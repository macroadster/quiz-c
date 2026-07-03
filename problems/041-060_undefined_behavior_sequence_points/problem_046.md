# Problem 046: Union Type-Punning in C11

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `strict-aliasing`, `union`, `type-punning`, `C11`

## Problem Statement

A programmer uses a union to reinterpret the bit pattern of a `float` as a `uint32_t`. In C++, reading an inactive union member is undefined behavior, but C has different rules. The code is compiled as C11.

```c
#include <stdio.h>
#include <stdint.h>

union float_bits {
    float f;
    uint32_t u;
};

int main(void) {
    union float_bits fb;
    fb.f = 1.0f;
    printf("0x%08X\n", fb.u);
    return 0;
}
```

## Question

What happens when this program is compiled and run as C11 (assuming IEEE 754 floats and `sizeof(float) == sizeof(uint32_t) == 4`)?

## Options

- A) Undefined behavior — reading an inactive union member is always UB in C
- B) Prints `0x3F800000` — union type-punning is well-defined in C11
- C) Implementation-defined — the C standard permits union type-punning but the result depends on implementation
- D) Unspecified behavior — the bytes may be read in any order
