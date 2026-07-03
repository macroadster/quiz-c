# Problem 091: Bit-field Promotion and Arithmetic

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `bit-fields`, `integer promotion`, `arithmetic`

## Problem Statement

When bit-fields participate in arithmetic expressions, they undergo integer promotion. The promotion rules for bit-fields are specified in C11 §6.3.1.1p2: if an `int` can represent all values of the bit-field, it is promoted to `int`; otherwise to `unsigned int`. This can produce unexpected results when combined with unsigned bit-fields wider than `int`.

```c
#include <stdio.h>

struct S {
    unsigned int x : 16;
    unsigned int y : 16;
};

int main(void) {
    struct S s = { .x = 50000, .y = 50000 };
    
    // Both x and y are unsigned 16-bit fields
    // After integer promotion, what type do they have?
    int result = (s.x * s.y) / s.x;
    printf("%d\n", result);
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`, 32-bit `int`.)

## Options

- A) 50000
- B) -15536
- C) An unpredictable value due to signed overflow (undefined behavior)
- D) 0
