# Problem 092: Designated Initializer Evaluation Order

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `designated initializers`, `side effects`, `unspecified behavior`

## Problem Statement

C11 §6.7.9p23 states that the evaluations of the initialization list expressions are indeterminately sequenced with respect to one another. This means that using side effects (like `++`) in multiple initializer expressions produces unspecified behavior, though not undefined behavior — the side effects all occur, but in an unspecified order.

```c
#include <stdio.h>

int counter = 0;

int next(void) {
    return ++counter;
}

struct Point {
    int x, y, z;
};

int main(void) {
    struct Point p = { .z = next(), .x = next(), .y = next() };
    printf("%d %d %d\n", p.x, p.y, p.z);
    // Is it guaranteed that counter == 3 here?
    printf("%d\n", counter);
    return 0;
}
```

## Question

What can be said about this program's behavior?

## Options

- A) Well-defined: prints `2 3 1` and then `3` — designated initializers are evaluated in the order they appear in the source
- B) Unspecified: `counter` will be `3` after initialization, but the values of `p.x`, `p.y`, `p.z` could be any permutation of `1, 2, 3`
- C) Undefined behavior: side effects in initializer expressions make the program UB
- D) Well-defined: prints `1 2 3` and then `3` — designated initializers are evaluated in member declaration order
