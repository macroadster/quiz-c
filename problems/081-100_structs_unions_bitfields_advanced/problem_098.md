# Problem 098: VLA in a Typedef and sizeof Side Effects

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `VLA`, `typedef`, `sizeof`, `side effects`

## Problem Statement

A `typedef` for a VLA type captures the size expression at the point of the typedef declaration. When `sizeof` is applied to a VLA type name (as opposed to a VLA object), the size expression in the type is evaluated. This means `sizeof` applied to a VLA type expression can have observable side effects.

```c
#include <stdio.h>

int main(void) {
    int n = 3;
    typedef int VLA[n];
    
    n = 100;
    VLA arr;
    
    printf("%zu\n", sizeof(arr));
    printf("%zu\n", sizeof(VLA));
    
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`.)

## Options

- A) `12 12` — both use the value of `n` at the time the typedef was evaluated
- B) `400 400` — both use the current value of `n`
- C) `12 400` — `arr`'s size was fixed at typedef time, but `sizeof(VLA)` re-evaluates `n`
- D) Compilation error: typedef of VLA type is not allowed
