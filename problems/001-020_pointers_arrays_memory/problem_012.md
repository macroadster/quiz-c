# Problem 012: Address of Stack Variable After Scope Exit

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `dangling-pointer`, `stack`, `lifetime`

## Problem Statement

A programmer returns a pointer to a compound literal from a helper function. They believe compound literals have static storage duration because they look like constants.

```c
#include <stdio.h>

int *get_values(void) {
    return (int[]){10, 20, 30};
}

int main(void) {
    int *p = get_values();
    printf("%d\n", p[1]);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Prints 20 — compound literals have static storage duration
- B) Prints 20 — compound literals are allocated on the heap
- C) Undefined behavior — the compound literal has automatic storage duration associated with the enclosing block of `get_values`, so `p` is a dangling pointer
- D) Compile error — cannot return a compound literal from a function
