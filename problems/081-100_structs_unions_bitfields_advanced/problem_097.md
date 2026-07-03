# Problem 097: VLA sizeof is Evaluated at Runtime

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `VLA`, `sizeof`, `runtime evaluation`

## Problem Statement

For non-VLA types, `sizeof` is a compile-time constant and its operand is not evaluated. However, when `sizeof` is applied to a variable-length array (VLA), the operand *is* evaluated at runtime (C11 §6.5.3.4p2). This means `sizeof` can have side effects when applied to a VLA type expression.

```c
#include <stdio.h>

int main(void) {
    int n = 5;
    int vla[n];
    
    printf("%zu\n", sizeof(vla));
    
    n = 10;
    printf("%zu\n", sizeof(vla));
    
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`.)

## Options

- A) `20 40` — sizeof reflects the current value of `n`
- B) `20 20` — the VLA's size is fixed at declaration time
- C) Compilation error: sizeof cannot be applied to a VLA
- D) Undefined behavior: modifying `n` after VLA declaration invalidates the array
