# Problem 051: Null Check After Dereference

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `null-pointer`, `dereference`, `compiler-optimization`, `dead-code-elimination`

## Problem Statement

A programmer dereferences a pointer and then checks if it's null, intending to handle the null case gracefully. They expect the null check to protect them. A security researcher argues the compiler can optimize away the check.

```c
#include <stdio.h>

void process(int *p) {
    int val = *p;
    if (p == NULL) {
        printf("null pointer!\n");
        return;
    }
    printf("value = %d\n", val);
}

int main(void) {
    process(NULL);
    return 0;
}
```

## Question

What happens when this code is compiled with `-O2` on a modern compiler?

## Options

- A) Prints "null pointer!" — the null check catches the problem
- B) Segmentation fault — the dereference of NULL on line 4 crashes before reaching the check
- C) The compiler may assume `p` is never NULL (since it was already dereferenced), eliminate the null check entirely, and print garbage or crash — both outcomes stem from UB
- D) Implementation-defined — depends on whether the platform maps address 0
