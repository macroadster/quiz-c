# Problem 040: _Generic Type Dispatch

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `_Generic`, `type-dispatch`, `integer-promotion`, `C11`

## Problem Statement

The following code uses C11's `_Generic` to select expressions based on the type of the controlling expression. Pay close attention to how integer promotion and the usual arithmetic conversions interact with `_Generic` type matching:

```c
#include <stdio.h>

#define type_name(x) _Generic((x), \
    char: "char",                   \
    signed char: "signed char",     \
    unsigned char: "unsigned char", \
    short: "short",                 \
    int: "int",                     \
    unsigned int: "unsigned int",   \
    long: "long",                   \
    float: "float",                 \
    double: "double",               \
    default: "other"                \
)

int main(void) {
    char c = 'A';
    short s = 1;
    float f = 1.0f;
    
    printf("%s\n", type_name(c));
    printf("%s\n", type_name(c + s));
    printf("%s\n", type_name(f + 1.0));
    return 0;
}
```

## Question

What is the output of this program? (Assume `char` is a distinct type from `signed char`)

## Options

- A) char, short, float
- B) char, int, float
- C) int, int, float
- D) char, int, double
