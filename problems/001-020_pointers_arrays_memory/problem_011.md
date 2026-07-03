# Problem 011: Pointer Comparison After free()

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `dangling-pointer`, `free`, `undefined-behavior`

## Problem Statement

A programmer frees a block of memory and then, without dereferencing the pointer, compares it to another pointer and prints its value. They believe that since they never dereference the freed pointer, the program is safe.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *p = malloc(sizeof(int));
    int *q = p;
    *p = 42;
    free(p);
    
    // No dereference — just comparison and printing
    if (p == q)
        printf("equal\n");
    printf("%p\n", (void *)p);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Well-defined: prints "equal" followed by the address, since `p` is never dereferenced after `free`
- B) Undefined behavior: the comparison `p == q` uses the value of `p` after `free`, and the value of a freed pointer is indeterminate
- C) Implementation-defined: the comparison may or may not evaluate to true, but `printf` of the pointer is well-defined
- D) Undefined behavior only at the `printf` line because `%p` requires a valid pointer
