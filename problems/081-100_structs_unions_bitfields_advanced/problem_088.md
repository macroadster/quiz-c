# Problem 088: Union Size and Alignment with Mixed Members

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `union`, `sizeof`, `alignment`, `padding`

## Problem Statement

The size of a union is at least as large as its largest member, and may include trailing padding to satisfy alignment requirements. When a union contains members of different sizes and alignments, the final size can be surprising.

```c
#include <stdio.h>

union U {
    char bytes[5];
    int n;
    double d;
};

struct S {
    union U u;
    char tag;
};

int main(void) {
    printf("%zu %zu\n", sizeof(union U), sizeof(struct S));
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`, `sizeof(double) == 8`, `alignof(double) == 8`.)

## Options

- A) 5 6
- B) 8 9
- C) 8 16
- D) 8 12
