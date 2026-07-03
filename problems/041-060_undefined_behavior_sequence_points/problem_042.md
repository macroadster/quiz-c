# Problem 042: Function Argument Evaluation Order

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `sequence-points`, `function-arguments`, `evaluation-order`, `indeterminately-sequenced`

## Problem Statement

A developer relies on function arguments being evaluated left-to-right and writes code that modifies a variable in one argument while reading it in another. They believe the C standard guarantees some ordering between function argument evaluations.

```c
#include <stdio.h>

int f(int a, int b) {
    return a + b;
}

int main(void) {
    int x = 5;
    int result = f(x = 3, x * 2);
    printf("%d\n", result);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 13 — x=3 first, then x*2 gives 6, result = 3 + 6 = 9… wait, 13: x*2 first gives 10, then x=3, result = 3 + 10
- B) 9 — x=3 evaluated first, then x*2 = 6, so 3 + 6 = 9
- C) Undefined behavior — unsequenced modification and access of `x` in function arguments
- D) Implementation-defined — argument evaluation order is implementation-defined
