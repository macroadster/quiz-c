# Problem 059: Left Shift of Signed Integer

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `shift-operators`, `signed-integer`, `undefined-behavior`, `bit-manipulation`

## Problem Statement

A programmer uses a left shift to compute a power of two. They store the result in a 32-bit signed integer, and the shift amount causes the result to exceed `INT_MAX`. They believe that left shift on signed integers works the same as on unsigned integers (modular arithmetic).

```c
#include <stdio.h>

int main(void) {
    int x = 1;
    int y = x << 31;
    printf("%d\n", y);
    return 0;
}
```

## Question

What is the behavior of this program under C11?

## Options

- A) Prints `-2147483648` (INT_MIN) — the bit pattern 0x80000000 is interpreted as a negative number in two's complement
- B) Prints `2147483648` — the mathematical result of 2^31
- C) Undefined behavior — in C11, left-shifting a 1 into or past the sign bit of a signed integer is undefined behavior (C11 §6.5.7p4)
- D) Implementation-defined — the result depends on the signed integer representation
