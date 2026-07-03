# Problem 074: Tentative Definitions and Multiple Definitions

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `tentative-definitions`, `linkage`, `external-definitions`

## Problem Statement

C has a concept of "tentative definitions" for objects with file scope that have no initializer and no storage-class specifier (or with `static`). The rules differ significantly from C++. Consider the following single translation unit.

```c
#include <stdio.h>

int x;
int x;
int x = 5;
int x;

static int y;
static int y;
static int y = 10;

int main(void) {
    printf("%d %d\n", x, y);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Compilation error: `x` and `y` are defined multiple times
- B) Compilation error: `x` is defined multiple times (the `static` declarations of `y` are fine)
- C) Compiles and prints `5 10` — the declarations without initializers are tentative definitions
- D) Compiles and prints `0 0` — the tentative definitions override the initializers
