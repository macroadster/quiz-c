# Problem 048: Signed Overflow in Loop Bound Optimization — Solution

## Answer

**Correct: C)**

Signed integer overflow is undefined behavior in C11 (§6.5p5: "If an exceptional condition occurs during the evaluation of an expression, the behavior is undefined"). An optimizing compiler is permitted to assume that undefined behavior never occurs, which means it can assume that `sum` (a signed `int`) never overflows. Since `sum` starts at 0 and is only incremented by 2, the compiler may reason that `sum` is always non-negative, and therefore the check `sum < 0` is always false. Under this reasoning, the compiler can:

1. Eliminate the `if (sum < 0)` branch entirely (dead code elimination)
2. Potentially determine that the loop cannot terminate through the `break` path
3. Transform the loop in other unpredictable ways

In practice, compilers like GCC and Clang with `-O2` will indeed remove the overflow check. Since `sum += 2` will overflow before `i` reaches `INT_MAX`, and the overflow is UB, the program's behavior is entirely undefined — it may loop forever, crash, produce garbage output, or anything else.

## Common LLM Mistakes

1. **Believing the overflow check protects against UB:** LLMs reason that the check `sum < 0` catches the overflow before "harm" occurs. But UB is not a runtime event — the compiler can assume it doesn't happen *at compile time*, removing the check before the program ever runs.
2. **Thinking two's complement guarantees wrapping:** Many LLMs know that modern hardware uses two's complement and assume signed overflow wraps predictably. The C standard does not guarantee this, and compilers exploit this freedom aggressively.
3. **Answering "implementation-defined" based on integer representation:** C11 mandates two's complement as of C23, but even under C11 where other representations are theoretically possible, signed overflow is UB regardless of representation.

## Key Concepts

- Signed integer overflow is undefined behavior in C11 (§6.5p5)
- Compilers exploit UB at compile time: they assume it never happens and optimize accordingly
- An overflow check *after* the overflow occurs is too late — the UB has already been triggered
- Use unsigned types for wrapping arithmetic, or check for overflow *before* the operation
