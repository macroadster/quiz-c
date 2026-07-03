# Problem 056: Uninitialized Variable Used Twice

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `uninitialized-variable`, `indeterminate-value`, `unstable-value`, `undefined-behavior`

## Problem Statement

A programmer reads an uninitialized variable twice in succession, expecting to get the same garbage value both times. They believe that even if the value is unpredictable, it should at least be consistent within the same execution.

```c
#include <stdio.h>

int main(void) {
    int x;
    int a = x;
    int b = x;
    if (a == b) {
        printf("consistent\n");
    } else {
        printf("inconsistent\n");
    }
    return 0;
}
```

## Question

What can happen when this program is executed?

## Options

- A) Always prints "consistent" — the same memory location is read twice, so the value must be the same
- B) Always prints "inconsistent" — the compiler randomizes reads of uninitialized variables
- C) Undefined behavior — using an uninitialized `int` is UB, and the compiler may give `x` different values on each read (the value can appear to "change" between reads)
- D) Implementation-defined — the value is whatever was on the stack, but it is stable within a single execution
