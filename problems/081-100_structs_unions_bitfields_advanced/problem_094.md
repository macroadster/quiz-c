# Problem 094: Mixing Designated and Non-Designated Initializers

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `designated initializers`, `initialization order`, `arrays`

## Problem Statement

When designated and non-designated (positional) initializers are mixed, the non-designated initializer fills the element *after* the one most recently designated. This can lead to surprising results when designators jump around in the array.

```c
#include <stdio.h>

int main(void) {
    int arr[6] = { [2] = 5, 6, 7, [0] = 1, 2 };
    for (int i = 0; i < 6; i++)
        printf("%d ", arr[i]);
    printf("\n");
    return 0;
}
```

## Question

What is the output?

## Options

- A) `1 2 5 6 7 0`
- B) `1 2 0 6 7 0`
- C) `1 2 5 6 0 0`
- D) `5 6 7 1 2 0`
