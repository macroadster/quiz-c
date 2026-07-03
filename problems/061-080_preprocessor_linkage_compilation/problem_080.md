# Problem 080: _Static_assert and Compile-Time Evaluation

**Difficulty:** ⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `_Static_assert`, `compile-time`, `constant-expressions`

## Problem Statement

C11 introduced `_Static_assert` (and the macro `static_assert` via `<assert.h>`) for compile-time checks. The first argument must be an integer constant expression. Consider which of the following `_Static_assert` usages are valid.

```c
#include <assert.h>
#include <stddef.h>

struct Packet {
    char header;
    int payload;
    char footer;
};

static_assert(sizeof(struct Packet) >= 6,
              "Packet too small");

static_assert(sizeof(int) == 4,
              "int must be 4 bytes");

void check(int n) {
    static_assert(sizeof(n) == sizeof(int),
                  "unexpected int size");

    const int limit = 100;
    /* Line X: */
    static_assert(limit > 0,
                  "limit must be positive");
}

int main(void) {
    return 0;
}
```

## Question

What happens when this code is compiled (assuming `sizeof(int) == 4`)?

## Options

- A) All four `static_assert` calls succeed; the program compiles and runs
- B) Compilation error at Line X: `limit` is not an integer constant expression even though it is `const int`
- C) Compilation error: `static_assert` cannot appear inside a function body
- D) Compilation error at the first `static_assert`: `sizeof` is not allowed in a `static_assert`
