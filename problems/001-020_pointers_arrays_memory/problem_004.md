# Problem 004: sizeof on Array Parameters

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `array-decay`, `sizeof`, `function-parameters`

## Problem Statement

A programmer expects `sizeof` inside a function to report the size of an array. They pass an array to a function using explicit size notation in the parameter.

```c
#include <stdio.h>

void print_size(int arr[10]) {
    printf("%zu ", sizeof(arr));
}

int main(void) {
    int a[10] = {0};
    printf("%zu ", sizeof(a));
    print_size(a);
    printf("%zu\n", sizeof(&a));
    return 0;
}
```

## Question

On a platform where `sizeof(int) == 4` and `sizeof(int*) == 8`, what is the output?

## Options

- A) 40 8 8
- B) 40 40 40
- C) 40 40 8
- D) 40 8 40
