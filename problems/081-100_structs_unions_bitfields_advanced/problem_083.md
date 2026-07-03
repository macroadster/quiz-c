# Problem 083: Zero-Width Bit-field and Struct Layout

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `struct layout`, `zero-width bit-field`, `alignment`

## Problem Statement

C allows a special unnamed bit-field with width zero, which forces alignment of the *next* bit-field to the boundary of the bit-field's declared type. This is commonly used to control packing, but its effect on `sizeof` is subtle and often misunderstood.

```c
#include <stdio.h>

struct X {
    unsigned int a : 5;
    unsigned int   : 0;
    unsigned int b : 3;
};

struct Y {
    unsigned int a : 5;
    unsigned int b : 3;
};

int main(void) {
    printf("%zu %zu\n", sizeof(struct X), sizeof(struct Y));
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`.)

## Options

- A) 4 4
- B) 8 4
- C) 8 8
- D) 4 1
