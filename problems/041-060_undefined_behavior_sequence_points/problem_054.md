# Problem 054: Uninitialized Variable as Its Own Initializer

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `uninitialized-variable`, `indeterminate-value`, `undefined-behavior`, `self-initialization`

## Problem Statement

A programmer writes a peculiar declaration where a variable is initialized with its own value. They reason that at the point of initialization, the variable already exists (its storage is allocated), so this should read whatever value happens to be in memory. They believe this is equivalent to leaving the variable uninitialized.

```c
#include <stdio.h>

int main(void) {
    int x = x;
    printf("%d\n", x);
    return 0;
}
```

## Question

What happens when this code is compiled and executed?

## Options

- A) Prints 0 — local variables in `main` are zero-initialized
- B) Prints an indeterminate (garbage) value — well-defined but unpredictable, since `x`'s storage holds whatever was on the stack
- C) Undefined behavior — `x` has an indeterminate value whose address has never been taken, so using it is UB; additionally, if the platform has trap representations for `int`, it could trap
- D) Compilation error — a variable cannot reference itself in its own initializer
