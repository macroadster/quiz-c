# Problem 079: Inline Functions and External Definitions in C

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `inline`, `linkage`, `external-definition`, `C-vs-C++`

## Problem Statement

C11's `inline` semantics differ significantly from C++. In C, a function defined as `inline` in a header without `extern` provides an *inline definition* that does not serve as an external definition — a separate external definition must exist somewhere. Consider the following two translation units.

```c
/* helper.h */
#ifndef HELPER_H
#define HELPER_H
inline int square(int x) {
    return x * x;
}
#endif

/* main.c */
#include <stdio.h>
#include "helper.h"

int main(void) {
    printf("%d\n", square(7));
    return 0;
}

/* helper.c */
#include "helper.h"
extern inline int square(int x);
```

Compiled with: `cc -std=c11 -O0 -o prog main.c helper.c`

## Question

What happens?

## Options

- A) Linker error: `square` is undefined — `inline` without `extern` in the header does not produce an external definition, and `main.c` does not provide one
- B) Compiles, links, and prints `49` — `helper.c` provides the required external definition with `extern inline`
- C) Compilation error: you cannot use `extern inline` in C
- D) Compiles, links, and prints `49` — the `inline` definition in the header is sufficient as an external definition in C11
