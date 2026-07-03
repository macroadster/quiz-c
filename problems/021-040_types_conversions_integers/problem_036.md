# Problem 036: Const-Qualified Array Parameter

**Difficulty:** ⭐⭐⭐⭐
**Category:** Types, Conversions & Integer Semantics
**Tags:** `const`, `array-parameter`, `type-qualifiers`, `function-prototype`

## Problem Statement

Consider the interaction between `const` qualifiers and array parameters in function prototypes. C11 introduced the ability to use qualifiers inside `[]` for array parameters:

```c
#include <stdio.h>

void f(int arr[const]) {
    arr = NULL;    // Line A
    arr[0] = 42;   // Line B
}

void g(const int arr[]) {
    arr = NULL;    // Line C
    arr[0] = 42;   // Line D
}

int main(void) {
    int data[] = {1, 2, 3};
    f(data);
    g(data);
    printf("%d\n", data[0]);
    return 0;
}
```

## Question

Which lines produce compilation errors?

## Options

- A) Lines A and D
- B) Lines A and C
- C) Lines B and C
- D) Lines A, B, and D
