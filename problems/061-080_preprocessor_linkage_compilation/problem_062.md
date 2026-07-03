# Problem 062: Macro Double Evaluation Side Effects

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `macros`, `double-evaluation`, `side-effects`

## Problem Statement

A common pitfall with function-like macros is that arguments may be evaluated more than once. Consider this program carefully, tracing how each macro expansion evaluates its argument(s).

```c
#include <stdio.h>

#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define SQ(x) ((x) * (x))

int main(void) {
    int x = 2;
    int y = 3;
    int m = MAX(x++, y++);
    printf("m=%d x=%d y=%d\n", m, x, y);

    int z = 3;
    int s = SQ(z++);
    printf("s=%d z=%d\n", s, z);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `m=3 x=3 y=4` then `s=9 z=4`
- B) `m=4 x=3 y=5` then `s=12 z=5`
- C) `m=4 x=3 y=5` then `s=9 z=5`
- D) The behavior is undefined
