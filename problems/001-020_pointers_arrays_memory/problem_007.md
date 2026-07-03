# Problem 007: Strict Aliasing via Union Type-Punning

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `strict-aliasing`, `type-punning`, `union`

## Problem Statement

A programmer wants to inspect the bit representation of a float. They write two versions: one using a union, and one using a pointer cast. They believe both are equivalent.

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    float f = 1.0f;
    
    // Method 1: union type-punning
    union { float f; uint32_t u; } u1;
    u1.f = f;
    uint32_t bits1 = u1.u;
    
    // Method 2: pointer cast
    uint32_t bits2 = *(uint32_t *)&f;
    
    printf("%s\n", bits1 == bits2 ? "equal" : "not equal");
    return 0;
}
```

## Question

Which statement is correct about this program under C11?

## Options

- A) Both methods are well-defined; it prints "equal"
- B) Method 1 (union) is well-defined in C11; Method 2 (pointer cast) violates strict aliasing and is undefined behavior
- C) Both methods are undefined behavior — you must use `memcpy` for type-punning
- D) Method 2 (pointer cast) is well-defined because `uint32_t` and `float` have the same size; Method 1 (union) is undefined because only the last-stored member may be read
