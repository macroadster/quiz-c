# Problem 068: The defined Operator in #if

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `conditional-compilation`, `defined-operator`, `preprocessor`

## Problem Statement

The `defined` operator in `#if` directives is a special preprocessor operator — it is **not** a macro and has specific rules about where and how it can be used. Consider the following translation unit.

```c
#include <stdio.h>

#define HAVE_FEATURE
#define CHECK defined(HAVE_FEATURE)

int main(void) {
#if CHECK
    printf("Feature enabled\n");
#else
    printf("Feature disabled\n");
#endif

#if defined(HAVE_FEATURE)
    printf("Direct check: yes\n");
#else
    printf("Direct check: no\n");
#endif

    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `Feature enabled` then `Direct check: yes`
- B) `Feature disabled` then `Direct check: yes`
- C) The behavior of `#if CHECK` is undefined because `defined` is produced by macro expansion, but in practice most compilers print `Feature enabled` then `Direct check: yes`
- D) Compilation error: `defined` cannot appear in a macro definition
