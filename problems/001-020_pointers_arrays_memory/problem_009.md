# Problem 009: restrict Qualifier Semantics

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `restrict`, `aliasing`, `undefined-behavior`

## Problem Statement

A programmer uses `restrict` qualified pointers to promise the compiler that two pointer parameters don't alias. However, they call the function in a way that violates this contract.

```c
#include <stdio.h>

void add(int *restrict dest, const int *restrict src, int n) {
    for (int i = 0; i < n; i++) {
        dest[i] += src[i];
    }
}

int main(void) {
    int arr[4] = {1, 2, 3, 4};
    add(arr, arr, 4);
    printf("%d %d %d %d\n", arr[0], arr[1], arr[2], arr[3]);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Prints `2 4 6 8` — each element is doubled
- B) Compile error: cannot pass the same pointer for two `restrict` parameters
- C) Prints `2 4 6 8` — `restrict` is only a hint and the compiler can ignore it
- D) Undefined behavior because `dest` and `src` both point to `arr`, violating the `restrict` contract
