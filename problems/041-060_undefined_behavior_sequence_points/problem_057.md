# Problem 057: Infinite Loop Without Side Effects

**Difficulty:** ⭐⭐⭐⭐
**Category:** Undefined Behavior & Sequence Points
**Tags:** `infinite-loop`, `side-effects`, `undefined-behavior`, `compiler-optimization`

## Problem Statement

A programmer writes a busy-wait loop that polls a non-volatile variable, expecting it to be changed by a signal handler or another thread. They believe a simple infinite loop is always valid in C.

```c
#include <stdio.h>

int done = 0;

int main(void) {
    while (!done) {
        /* busy wait */
    }
    printf("finished\n");
    return 0;
}
```

## Question

Assuming `done` is never modified by a signal handler or another thread, what can an optimizing C11 compiler do with this code?

## Options

- A) The compiler must preserve the infinite loop — infinite loops are always well-defined in C
- B) Undefined behavior — C11 §6.8.5p6 states that an iteration statement whose controlling expression is not a constant expression, performs no I/O, does not access volatile objects, and performs no synchronization or atomic operations, may be assumed by the implementation to terminate
- C) The compiler must preserve the loop because `done` is a global variable that could be modified by a signal
- D) The loop is well-defined because the controlling expression has a side effect (reading a global variable)
