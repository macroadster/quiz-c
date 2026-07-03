# Problem 041: Array Subscript with Post-Increment

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `sequence-points`, `post-increment`, `array-subscript`, `unsequenced-modification`

## Problem Statement

A programmer wants to access an array element at position `i` and add the current value of `i` to it, then advance `i` for later use. They combine these into a single expression using the post-increment operator, assuming left-to-right evaluation of the `+` operator.

```c
#include <stdio.h>

int main(void) {
    int a[] = {10, 20, 30, 40, 50};
    int i = 2;
    int x = a[i] + i++;
    printf("%d\n", x);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 32 — evaluates as a[2] + 2 = 30 + 2
- B) 33 — evaluates as a[2] + 3 = 30 + 3
- C) 42 — evaluates as a[3] + 2 = 40 + 2
- D) Undefined behavior
