# Problem 026: Unsigned Subtraction in a Loop Guard

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `unsigned-conversion`, `subtraction-underflow`, `loop`, `size_t`

## Problem Statement

A programmer writes a loop to iterate backward over an array. They use `size_t` as the index type. Consider the following code:

```c
#include <stdio.h>
#include <stddef.h>

int main(void) {
    int arr[] = {10, 20, 30};
    size_t n = 3;
    int count = 0;
    for (size_t i = n - 1; i >= 0; i--) {
        count++;
        if (count > 6) {
            printf("infinite\n");
            return 0;
        }
    }
    printf("%d\n", count);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 3
- B) infinite
- C) 0
- D) Undefined behavior
