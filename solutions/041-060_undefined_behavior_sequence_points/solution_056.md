# Problem 056: Uninitialized Variable Used Twice — Solution

## Answer

**Correct: C)**

Using the value of an uninitialized `int` variable whose address has never been taken is undefined behavior per C11 §6.3.2.1p2. Since `x` is an automatic variable of type `int`, its address is never taken, and it holds an indeterminate value, any use of `x` triggers UB.

Beyond the formal UB, even if one were to reason about what an optimizing compiler might do: the compiler is not required to assign a consistent value to an uninitialized variable. The variable might be allocated to a register, and that register might be reused between reads. Under UB, the compiler is free to assign any value to each read independently. DR 451 and the C2x working drafts further clarify that indeterminate values can appear to change between reads — they are sometimes called "wobbly" or "unstable" values.

In practice, modern compilers like GCC and Clang can and do produce different values for consecutive reads of the same uninitialized variable under optimization. The compiler might propagate different "don't-care" values through different uses, leading to `a != b` even though both nominally read from `x`. This means the program could print "consistent" or "inconsistent" or crash or do anything else — the behavior is completely undefined.

## Common LLM Mistakes

1. **Choosing "always consistent" (option A):** LLMs reason that the same memory location must yield the same value. This assumes a simple memory model where uninitialized variables have a fixed (if unknown) value. Under UB, compilers make no such guarantee.
2. **Assuming "garbage but stable":** LLMs often accept that the value is unpredictable but assume it's at least stable within a single execution. The concept of "unstable" or "wobbly" values in C means this is not guaranteed.
3. **Calling it "implementation-defined":** Implementation-defined behavior requires the implementation to document its choice. UB has no such requirement — the behavior is completely unconstrained.

## Key Concepts

- Using an indeterminate value from a register-eligible automatic variable is UB (C11 §6.3.2.1p2)
- Indeterminate values can be "unstable" — the same variable may appear to have different values on consecutive reads (DR 451)
- Under UB, the compiler may optimize based on the assumption that UB does not occur, leading to unexpected code transformations
- The concept of "reading the same memory location twice gets the same value" does not apply to UB scenarios
