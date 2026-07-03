# Problem 053: Comparing Null Pointer to Zero-Address Object

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `null-pointer`, `pointer-comparison`, `null-pointer-constant`, `implementation`

## Problem Statement

A systems programmer on an embedded platform knows that there is a valid hardware register at address 0. They want to create a pointer to it and wonder if comparing it to `NULL` will work as expected. They write the following test code.

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    uintptr_t addr = 0;
    int *p = (int *)addr;
    if (p == NULL) {
        printf("p is null\n");
    } else {
        printf("p is not null\n");
    }

    int *q = (int *)0;
    if (q == NULL) {
        printf("q is null\n");
    } else {
        printf("q is not null\n");
    }
    return 0;
}
```

## Question

What does this program print?

## Options

- A) "p is not null" then "q is null" — converting from an integer variable preserves the bit pattern, while the literal `0` is a null pointer constant
- B) "p is null" then "q is null" — both create null pointers
- C) "p is not null" then "q is not null" — the platform maps address 0, so neither is null
- D) The result for `p` is implementation-defined (converting integer 0 via a variable may or may not produce a null pointer), while `q` is definitely null (integer constant `0` in pointer context is a null pointer constant)
