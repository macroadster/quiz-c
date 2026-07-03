# Problem 067: Token Pasting with Empty Arguments

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `token-pasting`, `## operator`, `empty-arguments`

## Problem Statement

The behavior of the `##` operator when one of the operands is a macro parameter that expands to nothing (an empty argument) is a subtle corner case. In C99/C11, a function-like macro invocation may have an empty argument for a parameter. Consider what happens in the following code.

```c
#include <stdio.h>

#define CONCAT(a, b) a ## b
#define MAKE(prefix, num) prefix ## num

int main(void) {
    int x = 5;
    int xy = 10;
    int y = 20;

    printf("%d\n", MAKE(x, y));
    printf("%d\n", MAKE(, y));
    printf("%d\n", MAKE(x, ));
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `10` then `20` then `5`
- B) `10` then compilation error on `MAKE(, y)` — empty arguments with `##` are undefined
- C) Compilation error on all three lines — `##` requires non-empty operands
- D) `10` then `20` then `5` on most implementations, but the behavior when `##` has a placemarker operand is implementation-defined
