# Problem 057: Infinite Loop Without Side Effects — Solution

## Answer

**Correct: B)**

C11 §6.8.5p6 states: "An iteration statement whose controlling expression is not a constant expression, that performs no input/output operations, does not access volatile objects, and performs no synchronization or atomic operations, may be assumed by the implementation to terminate."

In this code, `while (!done)` has a controlling expression `!done` that is NOT a constant expression (it reads the variable `done`). The loop body is empty, performing no I/O, no volatile accesses, and no synchronization. Therefore, the compiler is permitted to assume the loop terminates.

If the compiler assumes the loop terminates, and since `done` is never modified within the loop (and is not `volatile`), the compiler can determine that `done` must be zero on entry (otherwise the loop would not execute) and since nothing changes `done` inside the loop, the loop either never executes or never terminates. If the compiler assumes it terminates, it might optimize the loop away entirely, potentially causing the program to print "finished" without ever looping.

Note the distinction from `while (1) {}`: the controlling expression `1` IS a constant expression, so §6.8.5p6 does not apply — `while (1) {}` must loop forever.

## Common LLM Mistakes

1. **Assuming all infinite loops are well-defined:** LLMs often believe infinite loops are always preserved by the compiler. C11 only guarantees preservation of infinite loops whose controlling expression is a constant expression.
2. **Thinking `done` being a global variable protects the loop:** LLMs may reason that a global variable could be modified by another thread or signal handler. But the standard's rule applies regardless — without `volatile`, `_Atomic`, or synchronization, the compiler may assume the loop terminates.
3. **Confusing "undefined behavior" with "may be assumed to terminate":** The standard says the implementation "may assume" the loop terminates. This is subtly different from "undefined behavior" — it gives the compiler a specific optimization permission rather than removing all constraints.

## Key Concepts

- C11 §6.8.5p6 allows compilers to assume termination of loops without I/O, volatile, or synchronization, when the controlling expression is not a constant expression
- `while (1)` is protected (constant expression); `while (!done)` is not (variable-dependent)
- `volatile` prevents the compiler from making assumptions about a variable's stability across iterations
- This rule was added in C11 to enable progress-guarantee-based optimizations
