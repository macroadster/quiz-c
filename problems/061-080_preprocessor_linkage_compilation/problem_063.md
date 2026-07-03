# Problem 063: Stringification and Macro Expansion Order

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `stringification`, `macro-expansion`, `preprocessor`

## Problem Statement

The `#` (stringification) operator in the C preprocessor converts a macro parameter to a string literal. However, the interaction between `#` and macro expansion order can produce surprising results. Study the following code carefully.

```c
#include <stdio.h>

#define STR(x) #x
#define XSTR(x) STR(x)
#define FOO 42
#define BAR FOO

int main(void) {
    printf("%s\n", STR(FOO));
    printf("%s\n", XSTR(FOO));
    printf("%s\n", STR(BAR));
    printf("%s\n", XSTR(BAR));
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `FOO` then `42` then `BAR` then `42`
- B) `FOO` then `FOO` then `BAR` then `BAR`
- C) `42` then `42` then `42` then `42`
- D) `FOO` then `42` then `BAR` then `FOO`
