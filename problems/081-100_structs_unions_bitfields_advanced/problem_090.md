# Problem 090: Bit-field Width Exceeding Type Width

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `bit-fields`, `width constraint`, `compilation error`

## Problem Statement

C11 §6.7.2.1p4 constrains the width of a bit-field: it shall not exceed the width of the type specified. But what constitutes "the width of the type" can be subtler than it first appears, especially when considering types like `_Bool`.

```c
#include <stdio.h>

struct S {
    unsigned int x : 33;
    _Bool        y : 1;
};

int main(void) {
    struct S s = { .x = 42, .y = 1 };
    printf("%u %d\n", s.x, s.y);
    return 0;
}
```

## Question

What happens when this program is compiled? (Assume `sizeof(int) == 4`, i.e., 32-bit `int`.)

## Options

- A) Compiles and prints `42 1`
- B) Compilation error: bit-field `x` width 33 exceeds width of type `unsigned int` (32 bits)
- C) Compilation error: only `int`, `unsigned int`, and `_Bool` are allowed as bit-field types
- D) Compiles but `x` is silently truncated to 32 bits, printing `42 1`
