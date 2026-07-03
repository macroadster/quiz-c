# Problem 093: Designated Initializers with Repeated Members

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `designated initializers`, `repeated designation`, `partial initialization`

## Problem Statement

C11 allows a designator to appear more than once in an initializer list. When a designator is repeated, the last one wins for the value, but earlier initializer expressions may or may not be evaluated. C11 §6.7.9p19 states that the initialization shall occur in the order of the initializer list, with each initializer overriding any prior value for the same subobject.

```c
#include <stdio.h>

int main(void) {
    int arr[4] = { [0] = 10, [1] = 20, [0] = 30, [2] = 40 };
    printf("%d %d %d %d\n", arr[0], arr[1], arr[2], arr[3]);
    return 0;
}
```

## Question

What is the output?

## Options

- A) `10 20 40 0`
- B) `30 20 40 0`
- C) `10 20 0 0` — the second `[0]` designator causes a compilation error
- D) `30 0 40 0` — overriding `[0]` resets all subsequent undesignated elements
