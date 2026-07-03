# Problem 070: #if Arithmetic and Signed/Unsigned Semantics

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `conditional-compilation`, `preprocessor-arithmetic`, `integer-types`

## Problem Statement

Preprocessor `#if` arithmetic has its own type rules that differ from C expression evaluation. Per C11 §6.10.1, all signed integer arithmetic in `#if` expressions is performed using `intmax_t`, and all unsigned arithmetic using `uintmax_t`. Consider the following carefully.

```c
#include <stdio.h>

#define X 0xFFFFFFFF

int main(void) {
#if X > 0
    printf("A\n");
#else
    printf("B\n");
#endif

#if X > -1
    printf("C\n");
#else
    printf("D\n");
#endif

#if X + 1 == 0
    printf("E\n");
#else
    printf("F\n");
#endif

    return 0;
}
```

Assume `intmax_t` is 64-bit (`long long`).

## Question

What is the output of this program?

## Options

- A) `A` then `C` then `F`
- B) `A` then `D` then `F`
- C) `A` then `C` then `E`
- D) `B` then `D` then `E`
