# Problem 065: Token Pasting to Form Identifiers

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `token-pasting`, `## operator`, `macro-expansion`

## Problem Statement

The `##` (token-pasting) operator concatenates two preprocessing tokens into a single token. An important subtlety is that macro arguments used with `##` are **not** expanded before pasting. Consider the following program.

```c
#include <stdio.h>

#define PASTE(a, b) a ## b
#define XPASTE(a, b) PASTE(a, b)
#define Y 3

int main(void) {
    int x1 = 10, x2 = 20, x3 = 30;
    int xY = 99;

    printf("%d\n", PASTE(x, 1));
    printf("%d\n", PASTE(x, Y));
    printf("%d\n", XPASTE(x, Y));
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `10` then `99` then `30`
- B) `10` then `30` then `30`
- C) `10` then `99` then `99`
- D) `10` then `30` then `99`
