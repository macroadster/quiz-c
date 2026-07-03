# Problem 015: Array of Function Pointers and sizeof

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `function-pointer`, `array`, `sizeof`

## Problem Statement

A programmer creates an array of function pointers, uses `sizeof` to compute the count, and then iterates. They also try to take the sizeof a function designator itself.

```c
#include <stdio.h>

int f1(void) { return 1; }
int f2(void) { return 2; }
int f3(void) { return 3; }

int main(void) {
    int (*funcs[])(void) = {f1, f2, f3};
    size_t count = sizeof(funcs) / sizeof(funcs[0]);
    
    int sum = 0;
    for (size_t i = 0; i < count; i++)
        sum += funcs[i]();
    
    printf("count=%zu sum=%d\n", count, sum);
    printf("sizeof(f1)=%zu\n", sizeof(f1));
    return 0;
}
```

## Question

What happens when this program is compiled and run (using GCC in C11 strict mode with `-pedantic`)?

## Options

- A) Prints `count=3 sum=6` then `sizeof(f1)=8`
- B) Prints `count=3 sum=6` then `sizeof(f1)=1` — GCC extension
- C) Prints `count=3 sum=6` but `sizeof(f1)` is a constraint violation (compile error with `-pedantic-errors`)
- D) Compile error: cannot create an array of function pointers with `[]` syntax
