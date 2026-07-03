# Problem 060: Right Shift of Negative Value and Over-Width Shift

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `shift-operators`, `negative-value`, `over-width-shift`, `implementation-defined`

## Problem Statement

A programmer writes two expressions involving shifts: one right-shifts a negative value, and the other shifts by an amount equal to the bit width of the type. They want to know which, if either, is undefined behavior and which is merely implementation-defined.

```c
#include <stdio.h>

int main(void) {
    int a = -1;
    int b = a >> 1;
    printf("b = %d\n", b);

    int c = 1;
    int d = c << 32;
    printf("d = %d\n", d);
    return 0;
}
```

## Question

Assuming `sizeof(int) == 4` (32-bit int), which statement is correct?

## Options

- A) Both expressions are undefined behavior
- B) `a >> 1` is implementation-defined (right-shift of negative value), and `c << 32` is undefined behavior (shift amount equals bit width)
- C) `a >> 1` is undefined behavior (shifting negative values is always UB), and `c << 32` is implementation-defined
- D) `a >> 1` produces `-1` (arithmetic shift) and `c << 32` produces `0` (logical shift) — both are well-defined
