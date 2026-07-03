# Problem 055: Uninitialized Unsigned Char

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `uninitialized-variable`, `unsigned-char`, `trap-representation`, `indeterminate-value`

## Problem Statement

A programmer has heard that reading an uninitialized variable is undefined behavior. However, they also know that `unsigned char` is guaranteed to have no trap representations and no padding bits. They wonder whether reading an uninitialized `unsigned char` is safe.

```c
#include <stdio.h>

int main(void) {
    unsigned char c;
    printf("%d\n", c);
    return 0;
}
```

## Question

What happens when this code is compiled and executed under C11?

## Options

- A) Undefined behavior — reading any uninitialized automatic variable is always UB regardless of type
- B) Prints an indeterminate but valid value (0–255) — `unsigned char` has no trap representations, so reading it produces an unspecified value but is not UB
- C) Prints 0 — `unsigned char` is zero-initialized by default
- D) Undefined behavior — even though `unsigned char` has no trap representations, the C11 standard still makes it UB because the variable's address was never taken
