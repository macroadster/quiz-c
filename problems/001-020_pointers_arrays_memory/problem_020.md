# Problem 020: volatile and Compiler Optimization

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `volatile`, `optimization`, `memory-mapped-io`

## Problem Statement

A programmer uses `volatile` to prevent the compiler from optimizing away repeated reads. They also test whether `volatile` affects the atomicity or ordering of operations.

```c
#include <stdio.h>

int main(void) {
    volatile int x = 10;
    int a = x;
    int b = x;
    
    volatile int *vp = &x;
    int c = *vp + *vp;
    
    int y = 5;
    volatile int *vq = (volatile int *)&y;
    *vq = 20;
    printf("%d\n", y);
    
    printf("%d %d\n", a, b);
    return 0;
}
```

## Question

Which statement is correct about this program?

## Options

- A) The program is well-defined; `a` and `b` must both be 10; `c` must be 20; prints `20` then `10 10`
- B) The program is well-defined; `a` and `b` are both 10, but `c` is unspecified because the two reads of `*vp` in `*vp + *vp` are unsequenced, and each volatile read is a side effect
- C) The program has undefined behavior because accessing `y` through `vq` after writing to it via a volatile-qualified lvalue means the next read of `y` through its non-volatile name is UB
- D) The two reads of `*vp` in `*vp + *vp` are undefined behavior because volatile accesses cannot appear more than once in a single expression
