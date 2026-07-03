# Problem 048: Signed Overflow in Loop Bound Optimization

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `signed-overflow`, `compiler-optimization`, `undefined-behavior`, `loop-optimization`

## Problem Statement

A programmer writes a loop that iterates through an array using a signed counter. They add an overflow check inside the loop, reasoning that the check will catch any problem before it causes harm. The code is compiled with optimizations enabled.

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    int sum = 0;
    for (int i = 0; i < INT_MAX; i++) {
        sum += 2;
        if (sum < 0) {
            printf("overflow detected\n");
            break;
        }
    }
    printf("sum = %d\n", sum);
    return 0;
}
```

## Question

What is the likely behavior when compiled with `-O2` on a modern optimizing compiler?

## Options

- A) Eventually prints "overflow detected" followed by the overflowed `sum` value
- B) Prints a very large positive number as `sum` — the loop completes normally
- C) The compiler may remove the overflow check entirely and the loop may never terminate, because signed overflow is UB and the compiler can assume `sum` never goes negative
- D) Implementation-defined — the result depends on the integer representation (two's complement vs. ones' complement)
