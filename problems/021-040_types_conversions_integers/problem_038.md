# Problem 038: Boolean Conversion Subtleties

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `implicit-conversion`, `_Bool`, `stdbool`, `truncation`

## Problem Statement

The following code uses `_Bool` (via `<stdbool.h>`) with various values. Remember that conversion to `_Bool` follows special rules in C11:

```c
#include <stdio.h>
#include <stdbool.h>

int main(void) {
    bool a = 42;
    bool b = 0.5;
    bool c = -1;
    int d = (bool)256;
    printf("%d %d %d %d\n", a, b, c, d);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 42 0 -1 0
- B) 1 1 1 1
- C) 1 0 1 0
- D) 1 1 1 0
