# Problem 072: Include Guard vs #pragma once and Macro State

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `include-guards`, `multiple-inclusion`, `preprocessor-state`

## Problem Statement

Include guards prevent the body of a header from being processed multiple times, but macros defined *before* the guard are still visible. Consider how the preprocessor state evolves as it processes the following files.

```c
/* counter.h */
#ifndef COUNTER_H
#define COUNTER_H

#ifdef COUNT
#undef COUNT
#endif
#define COUNT 1

#endif /* COUNTER_H */
```

```c
/* main.c */
#include <stdio.h>

#define COUNT 0
#include "counter.h"
#include "counter.h"

int main(void) {
    printf("%d\n", COUNT);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `0`
- B) `1`
- C) `2`
- D) Compilation error: redefinition of `COUNT`
