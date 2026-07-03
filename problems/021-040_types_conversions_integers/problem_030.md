# Problem 030: Signed Overflow in Shift Expression

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `signed-overflow`, `left-shift`, `undefined-behavior`, `bit-shift`

## Problem Statement

The following code performs left-shift operations on signed and unsigned integers. Recall the rules for shifting in C11. Assume `sizeof(int) == 4`.

```c
#include <stdio.h>

int main(void) {
    int a = 1;
    int b = a << 31;
    unsigned int c = 1u;
    unsigned int d = c << 31;
    printf("%d %u\n", b, d);
    return 0;
}
```

## Question

What happens when this program is executed under C11?

## Options

- A) Prints -2147483648 2147483648
- B) Undefined behavior due to `a << 31`
- C) Prints 2147483648 2147483648
- D) Implementation-defined behavior for `a << 31`
