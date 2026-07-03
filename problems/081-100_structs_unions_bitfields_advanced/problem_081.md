# Problem 081: The Nested Alignment Trap

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `struct padding`, `nested structs`, `alignment`

## Problem Statement

When a struct contains another struct as a member, the inner struct's alignment requirement propagates to the outer struct. This can produce surprising sizeof results, especially when small types surround a member with a strict alignment requirement. Consider how padding is inserted both *before* and *after* members to satisfy alignment.

```c
#include <stdio.h>

struct Inner {
    char a;
    double b;
};

struct Outer {
    char c;
    struct Inner d;
    char e;
};

int main(void) {
    printf("%zu %zu\n", sizeof(struct Inner), sizeof(struct Outer));
    return 0;
}
```

## Question

What is the output of this program? (Assume `sizeof(double) == 8`, `alignof(double) == 8`, `sizeof(char) == 1`.)

## Options

- A) 9 11
- B) 16 24
- C) 16 32
- D) 16 18
