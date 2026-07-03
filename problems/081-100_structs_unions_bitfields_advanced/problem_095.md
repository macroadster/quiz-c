# Problem 095: Compound Literal Lifetime and Scope

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `compound literals`, `lifetime`, `scope`

## Problem Statement

A compound literal at file scope has static storage duration. A compound literal inside a function body has automatic storage duration associated with the enclosing block. The address of a compound literal is valid only for the duration of its storage — taking the address of a compound literal in a nested block and using it outside that block is a dangling pointer.

```c
#include <stdio.h>

int *get_ptr(void) {
    int *p;
    {
        p = (int[]){10, 20, 30};
    }
    return p;
}

int main(void) {
    int *q = get_ptr();
    printf("%d\n", q[1]);
    return 0;
}
```

## Question

What is the behavior of this program?

## Options

- A) Prints `20` — the compound literal has the same lifetime as the function
- B) Undefined behavior — the compound literal's lifetime ended when the inner block exited, so `p` is a dangling pointer already at `return p`
- C) Prints `20` — compound literals have static storage duration regardless of scope
- D) Undefined behavior — but only because `get_ptr` returns a pointer to a local; the compound literal itself is fine within the function
