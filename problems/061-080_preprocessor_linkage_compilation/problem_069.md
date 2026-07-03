# Problem 069: Undefined Identifiers in #if Expressions

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `conditional-compilation`, `#if`, `preprocessor-arithmetic`

## Problem Statement

When the preprocessor evaluates a `#if` expression, all macro replacements are performed first. Any remaining identifiers (that are not `defined`) are then replaced. The behavior of this replacement is specified by the C standard. Consider the following code.

```c
#include <stdio.h>

#define A 5

int main(void) {
#if A + B > 4
    printf("yes\n");
#else
    printf("no\n");
#endif

#if UNDEFINED_MACRO
    printf("defined\n");
#else
    printf("undefined\n");
#endif

#if A - 10 > 0
    printf("positive\n");
#else
    printf("nonpositive\n");
#endif

    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) Compilation error: `B` is not defined
- B) `yes` then `undefined` then `nonpositive`
- C) `no` then `undefined` then `nonpositive`
- D) `yes` then `undefined` then `positive`
