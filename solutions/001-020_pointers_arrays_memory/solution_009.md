# Problem 009: restrict Qualifier Semantics — Solution

## Answer

**Correct: D)**

The program has undefined behavior because `dest` and `src` both point to `arr`, violating the `restrict` contract.

Per C11 §6.7.3.1, if a pointer `P` is declared with `restrict` in a block, then all accesses to the objects it points to must go through `P` (or pointers derived from `P`). When two `restrict`-qualified parameters point to the same object and at least one is used to modify the object, the `restrict` contract is violated.

In this case, `dest` modifies `arr[i]` (via `dest[i] += ...`) and `src` reads `arr[i]` (via `src[i]`) for the same indices. Since both are declared `restrict`, the compiler is permitted to assume they don't alias. The compiler may reorder or vectorize the loop assuming `dest` and `src` point to non-overlapping memory, which could produce incorrect results. The behavior is undefined regardless of what output is actually produced.

## Common LLM Mistakes

1. **Thinking `restrict` is just a hint (selecting C):** LLMs often believe `restrict` is advisory and the compiler can "ignore" it. In fact, `restrict` is a semantic contract — violating it is undefined behavior per C11 §6.7.3.1, not merely a missed optimization opportunity.
2. **Expecting a compile error (selecting B):** The compiler cannot detect `restrict` violations at compile time in general (they depend on runtime aliasing relationships). The program compiles without errors or warnings.
3. **Thinking the `const` on `src` prevents the issue:** LLMs may reason that since `src` is `const int *restrict`, no modification occurs through `src`, so there's no conflict. But the issue is that `dest` modifies objects that `src` also accesses, and both are `restrict`-qualified — the `const` on `src` is irrelevant to the aliasing violation.

## Key Concepts

- `restrict` is a semantic contract, not an optimization hint — violating it causes undefined behavior (C11 §6.7.3.1)
- The `restrict` violation cannot be detected at compile time — the compiler trusts the programmer
- When two `restrict` pointers to the same data are used and at least one modifies the data, the contract is violated regardless of `const` qualifiers
