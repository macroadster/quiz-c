# Problem 061: Macro Operator Precedence Trap

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `macros`, `operator-precedence`, `double-evaluation`

## Problem Statement

Consider the following program that uses a macro to compute a simple expression. Pay careful attention to how the macro is expanded and how C operator precedence applies to the resulting tokens.

```c
#include <stdio.h>

#define SQUARE(x) x * x
#define DOUBLE(x) x + x

int main(void) {
    int a = 3;
    int r1 = SQUARE(a + 1);
    int r2 = 100 / DOUBLE(5);
    int r3 = SQUARE(DOUBLE(2));
    printf("%d %d %d\n", r1, r2, r3);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `16 20 16`
- B) `7 25 8`
- C) `7 15 8`
- D) `7 25 6`
