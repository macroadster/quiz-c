# Problem 044: Comma Operator vs. Function Argument Comma

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `sequence-points`, `comma-operator`, `evaluation-order`, `well-defined`

## Problem Statement

A developer uses the comma operator to sequence modifications to a variable within a single expression. They are careful to use parentheses to ensure the comma acts as a comma operator (introducing a sequence point) rather than as a function argument separator.

```c
#include <stdio.h>

int main(void) {
    int i = 1;
    int j = (i++, i++, i++, i);
    printf("%d\n", j);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 1 — the comma operator returns the original value of `i`
- B) 3 — increments happen but the last expression is the pre-increment value
- C) 4 — three increments (1→2→3→4), then `i` evaluates to 4
- D) Undefined behavior — multiple modifications of `i` without intervening sequence points
