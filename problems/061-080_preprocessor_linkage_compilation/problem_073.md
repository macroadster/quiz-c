# Problem 073: Header Inclusion and Declaration Visibility

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `header-inclusion`, `declarations`, `linkage`

## Problem Statement

Consider a program split across two translation units (compiled and linked together). The question is about what the C standard requires regarding declarations and whether missing `#include` of a header affects correctness.

```c
/* funcs.h */
int compute(int x);

/* funcs.c */
#include "funcs.h"
int compute(int x) {
    return x * x + 1;
}

/* main.c */
#include <stdio.h>
/* Note: funcs.h is NOT included */

int main(void) {
    int result = compute(5);
    printf("%d\n", result);
    return 0;
}
```

These files are compiled as: `cc -std=c11 -o prog main.c funcs.c`

## Question

What happens?

## Options

- A) Compiles, links, and prints `26` — the linker resolves `compute` across translation units
- B) Compilation error in `main.c`: `compute` is undeclared
- C) C11 requires a visible declaration before calling a function; calling `compute` without a declaration is a constraint violation requiring a diagnostic
- D) Compiles with an implicit `int compute()` declaration (as in C89) and prints `26`
