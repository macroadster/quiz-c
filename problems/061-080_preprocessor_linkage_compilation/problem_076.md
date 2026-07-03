# Problem 076: One Definition Rule Across Translation Units

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `one-definition-rule`, `linkage`, `multiple-translation-units`

## Problem Statement

C's "one external definition" rule (C11 §6.9¶5) states that if an identifier with external linkage is used in an expression, there shall be exactly one external definition in the entire program. Consider the following two translation units compiled and linked together.

```c
/* file1.c */
#include <stdio.h>

int shared = 42;

void print_shared(void) {
    printf("file1: %d\n", shared);
}

/* file2.c */
#include <stdio.h>

int shared = 99;

void print_shared(void);

int main(void) {
    print_shared();
    printf("file2: %d\n", shared);
    return 0;
}
```

Compiled with: `cc -std=c11 -o prog file1.c file2.c`

## Question

What happens?

## Options

- A) Linker error: multiple definitions of `shared`
- B) Compiles and links; prints `file1: 42` then `file2: 99` — each file gets its own copy
- C) Compiles and links; prints `file1: 42` then `file2: 42` — first definition wins
- D) The behavior is undefined per the C standard, but most linkers will produce an error
