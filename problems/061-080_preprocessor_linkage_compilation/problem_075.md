# Problem 075: Static vs Extern Linkage Conflict

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `linkage`, `static`, `extern`, `undefined-behavior`

## Problem Statement

When the same identifier is declared with both internal and external linkage within the same translation unit, the C standard has specific rules. Consider the following single translation unit.

```c
#include <stdio.h>

static int counter = 10;

void increment(void) {
    extern int counter;
    counter++;
}

int main(void) {
    increment();
    increment();
    printf("%d\n", counter);
    return 0;
}
```

## Question

What happens?

## Options

- A) Compilation error: `counter` declared both `static` and `extern`
- B) The `extern` declaration inside `increment` refers to a *different* `counter` with external linkage, so the `static counter` in `main` is still `10`, and a linker error occurs
- C) Compiles and prints `12` — the `extern` declaration inside the function refers to the prior `static` declaration, giving it internal linkage
- D) Undefined behavior: the standard says if an identifier with internal linkage is redeclared with `extern` in a nested scope, the behavior is undefined
