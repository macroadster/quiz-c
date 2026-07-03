# Problem 058: Constant-Expression Infinite Loop

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `infinite-loop`, `constant-expression`, `side-effects`, `C11-semantics`

## Problem Statement

A programmer writes two versions of an infinite loop — one using `while(1)` and one using a variable that's always true. They expect both to behave identically: loop forever. They are compiled as C11 with high optimization.

```c
#include <stdio.h>

void loop_a(void) {
    while (1) { }
    printf("after loop_a\n");
}

void loop_b(void) {
    int always_true = 1;
    while (always_true) { }
    printf("after loop_b\n");
}

int main(void) {
    loop_b();
    loop_a();
    return 0;
}
```

## Question

What is the observable behavior according to C11?

## Options

- A) Both loops run forever — neither function's `printf` is ever reached
- B) `loop_b` may be optimized to fall through to its `printf` (printing "after loop_b"), then `loop_a` loops forever — because `while(1)` uses a constant expression and must loop, but `while(always_true)` does not and may be assumed to terminate
- C) Both loops may be optimized away — the compiler can assume any side-effect-free loop terminates
- D) Neither loop can be optimized away — the controlling expressions are non-zero, which the compiler must respect
