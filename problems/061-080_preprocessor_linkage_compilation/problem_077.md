# Problem 077: Line Splicing and Comment Removal Order

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `translation-phases`, `line-splicing`, `comments`

## Problem Statement

The C standard defines 8 translation phases (C11 §5.1.1.2). Phase 2 performs line splicing (backslash-newline removal) *before* phase 3 (which converts source into preprocessing tokens, including removing comments). This ordering can produce surprising results. Consider the following code.

```c
#include <stdio.h>

int main(void) {
    int x = 10;
    // This is a comment \
    x = 20;
    printf("%d\n", x);

    int y = 100;
    /* comment */ y = 200;
    printf("%d\n", y);

    int z = 1000;
    /\
/ z = 2000;
    printf("%d\n", z);

    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `20` then `200` then `2000`
- B) `10` then `200` then `2000`
- C) `10` then `200` then `1000`
- D) `20` then `200` then `1000`
