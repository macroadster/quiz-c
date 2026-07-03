# Problem 086: Union Type Punning and Strict Aliasing

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `union`, `type punning`, `strict aliasing`

## Problem Statement

Using unions for type punning — writing one member and reading another — is a topic of much debate. C99/C11 have different rules than C++, and the C standard's position on reading a union member other than the last one stored is nuanced. Consider this attempt to extract the bit representation of a float.

```c
#include <stdio.h>
#include <stdint.h>

union FloatBits {
    float f;
    uint32_t u;
};

int main(void) {
    union FloatBits fb;
    fb.f = 1.0f;
    printf("%u\n", fb.u);
    return 0;
}
```

## Question

According to the C11 standard, what is the status of this program?

## Options

- A) Undefined behavior: reading a union member that was not the last one stored violates strict aliasing
- B) Well-defined: C11 explicitly allows type punning through unions; it prints the bit representation of 1.0f (typically `1065353216`)
- C) Implementation-defined: the bytes are reinterpreted, but the result depends on the representation of float
- D) Unspecified behavior: the value of `fb.u` is unspecified after storing to `fb.f`
