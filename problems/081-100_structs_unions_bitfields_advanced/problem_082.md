# Problem 082: Padding in the Presence of Arrays

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `struct padding`, `sizeof`, `array members`

## Problem Statement

Arrays inside structs follow the same alignment rules as their element type, but sizeof the struct must ensure that arrays of the struct work correctly — the struct's total size is rounded up to a multiple of its strictest member alignment. Consider carefully how the presence of an array member interacts with trailing padding.

```c
#include <stdio.h>

struct S {
    int a;
    char b[3];
    int c;
    char d;
};

int main(void) {
    printf("%zu\n", sizeof(struct S));
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`, `alignof(int) == 4`, `sizeof(char) == 1`.)

## Options

- A) 12
- B) 15
- C) 16
- D) 20
