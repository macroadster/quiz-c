# Problem 078: Trigraphs and Source Character Mapping

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `translation-phases`, `trigraphs`, `source-encoding`

## Problem Statement

Translation phase 1 converts trigraph sequences to their single-character equivalents. This happens before *anything* else — before line splicing, before comment recognition, before any preprocessing. Consider the following code (assuming a compiler that supports trigraphs, e.g., `gcc -trigraphs` or C11 implementations required to support them).

```c
#include <stdio.h>

int main(void) {
    // What does this print??/
    printf("Surprise!\n");

    int arr[] = { 1, 2, 3 };
    int n = sizeof(arr) / sizeof(arr??(0??));
    printf("%d\n", n);

    printf("Hello??!\n");

    return 0;
}
```

Note: `??/` is the trigraph for `\`, `??(` for `[`, `??)` for `]`, and `??!` for `|`.

## Question

What is the output when compiled with trigraphs enabled?

## Options

- A) `Surprise!` then `3` then `Hello??!`
- B) `3` then `Hello|`
- C) `Surprise!` then `3` then `Hello|`
- D) `3` then `Hello!`
