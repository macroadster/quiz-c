# Problem 084: Sizeof a Struct with a Flexible Array Member

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `flexible array member`, `sizeof`, `struct layout`

## Problem Statement

C99 introduced flexible array members (FAMs) — an incomplete array as the last member of a struct with more than one named member. The C standard specifies precisely how `sizeof` interacts with a struct containing a FAM: the FAM itself is *not* counted, but trailing padding may or may not be included.

```c
#include <stdio.h>

struct A {
    int n;
    double data[];
};

struct B {
    int n;
    double data[0]; // Non-standard GCC extension
};

struct C {
    int n;
    double data[1];
};

int main(void) {
    printf("%zu %zu %zu\n", sizeof(struct A), sizeof(struct B), sizeof(struct C));
    return 0;
}
```

## Question

What does a typical C11-conforming compiler (e.g., GCC on x86-64 Linux) output? (Assume `sizeof(int) == 4`, `sizeof(double) == 8`, `alignof(double) == 8`.)

## Options

- A) 4 4 12
- B) 8 8 16
- C) 8 4 16
- D) 12 12 12
