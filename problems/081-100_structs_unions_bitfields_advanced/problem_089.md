# Problem 089: Bit-field Signedness Surprise

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `bit-fields`, `signedness`, `integer promotion`

## Problem Statement

The signedness of a plain `int` bit-field is implementation-defined per C11 §6.7.2.1p10. This means `int x : 1` may be treated as either signed or unsigned. On most common implementations (GCC, Clang), a plain `int` bit-field is signed. Consider what happens when a 1-bit signed bit-field is assigned the value `1` and then used in an expression.

```c
#include <stdio.h>

struct Flags {
    int a : 1;
    unsigned int b : 1;
};

int main(void) {
    struct Flags f;
    f.a = 1;
    f.b = 1;
    printf("%d %d\n", f.a, f.b);
    if (f.a == 1)
        printf("equal\n");
    else
        printf("not equal\n");
    return 0;
}
```

## Question

What is the output on an implementation where plain `int` bit-fields are signed?

## Options

- A) `1 1` followed by `equal`
- B) `-1 1` followed by `not equal`
- C) `1 1` followed by `not equal`
- D) Undefined behavior: storing value `1` in a 1-bit signed field causes overflow
