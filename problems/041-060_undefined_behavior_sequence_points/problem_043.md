# Problem 043: Chained Pre-Increment in Compound Expression

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `sequence-points`, `pre-increment`, `undefined-behavior`, `C11-sequencing`

## Problem Statement

A programmer familiar with C++11 sequencing rules writes C code that modifies a variable using pre-increment and reads it in the same expression via the `+` operator. In C++11, the assignment-like side effect of `++i` is sequenced before the value computation, but this code is compiled as C11.

```c
#include <stdio.h>

int main(void) {
    int i = 3;
    int j = ++i + ++i;
    printf("%d\n", j);
    return 0;
}
```

## Question

What is the output of this program when compiled as C11?

## Options

- A) 9 — both increments happen first (i becomes 5), then 5 + 5 = 10… no wait: i=4 then i=5, so 4 + 5 = 9
- B) 10 — both increments apply first making i=5, then 5 + 5 = 10
- C) 8 — i increments to 4, used on left side, then 4 + 4 = 8
- D) Undefined behavior — two unsequenced modifications of `i`
