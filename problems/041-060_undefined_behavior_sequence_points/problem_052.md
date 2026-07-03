# Problem 052: Offsetof-Style Null Pointer Arithmetic

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `null-pointer`, `pointer-arithmetic`, `offsetof`, `undefined-behavior`

## Problem Statement

A programmer writes a hand-rolled `offsetof` macro that casts a null pointer to a struct pointer, accesses a member, and takes its address. They reason that since they never actually dereference the null pointer (only computing an address), the behavior should be well-defined.

```c
#include <stdio.h>

struct S {
    int a;
    double b;
    char c;
};

#define MY_OFFSETOF(type, member) \
    ((size_t)&(((type *)0)->member))

int main(void) {
    printf("offset of b: %zu\n", MY_OFFSETOF(struct S, b));
    printf("offset of c: %zu\n", MY_OFFSETOF(struct S, c));
    return 0;
}
```

## Question

Is this code well-defined in C11?

## Options

- A) Well-defined — the `&` and `->` cancel out, so no actual dereference occurs
- B) Undefined behavior — `((type *)0)->member` dereferences a null pointer, even though `&` is applied to the result; use the standard `offsetof` macro instead
- C) Implementation-defined — this is the common implementation of `offsetof` and works on all conforming implementations
- D) Well-defined only if the struct has no padding — otherwise the pointer arithmetic is invalid
