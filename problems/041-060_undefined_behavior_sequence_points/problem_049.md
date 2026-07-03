# Problem 049: Signed vs Unsigned Negation

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `signed-overflow`, `INT_MIN`, `negation`, `undefined-behavior`

## Problem Statement

A programmer writes a function to compute the absolute value of an integer. They know about the edge case of `INT_MIN` in two's complement, where the absolute value cannot be represented. They attempt to handle all cases.

```c
#include <stdio.h>
#include <limits.h>

int safe_abs(int x) {
    if (x >= 0) return x;
    return -x;
}

int main(void) {
    int val = INT_MIN;
    printf("%d\n", safe_abs(val));
    return 0;
}
```

## Question

What happens when `safe_abs(INT_MIN)` is called?

## Options

- A) Returns `INT_MAX` — the closest representable positive value
- B) Returns a large positive number equal to `INT_MAX + 1` (which equals `INT_MIN` in two's complement, so it prints `INT_MIN`)
- C) Undefined behavior — negating `INT_MIN` overflows signed `int`
- D) Returns 0 — the negation wraps around through zero
