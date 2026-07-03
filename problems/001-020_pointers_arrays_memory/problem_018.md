# Problem 018: Alignment Requirements and malloc

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `malloc`, `alignment`, `max_align_t`

## Problem Statement

A programmer manually adjusts a pointer returned by `malloc` to achieve custom alignment, and also relies on `malloc`'s built-in alignment guarantees.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stddef.h>
#include <stdalign.h>

struct S {
    char c;
    double d;
};

int main(void) {
    void *p = malloc(sizeof(struct S));
    
    // Is this guaranteed to be correctly aligned for struct S?
    struct S *sp = (struct S *)p;
    sp->d = 3.14;
    printf("%.2f\n", sp->d);
    
    // What about over-aligned types?
    void *q = malloc(sizeof(long double) * 10);
    long double *ldp = (long double *)q;
    ldp[0] = 2.718L;
    printf("%.3Lf\n", ldp[0]);
    
    free(p);
    free(q);
    return 0;
}
```

## Question

Which statement is correct about `malloc`'s alignment guarantees in C11?

## Options

- A) `malloc` returns memory aligned for any standard type (up to `max_align_t`), so both uses are well-defined; but `malloc` does NOT guarantee alignment for over-aligned types (those with alignment stricter than `max_align_t`)
- B) `malloc` only guarantees alignment for `char`; the programmer must use `aligned_alloc` for any type wider than `char`
- C) `malloc` guarantees alignment for all types, including over-aligned types specified with `_Alignas`
- D) `malloc`'s alignment is implementation-defined; portable code must always use `aligned_alloc`
