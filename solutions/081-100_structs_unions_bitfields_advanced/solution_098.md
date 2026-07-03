# Problem 098: VLA in a Typedef and sizeof Side Effects — Solution

## Answer

**Correct: A)**

C11 §6.7.8p3 states: "If the typedef declaration defines a variably modified type, then it has block scope." The key behavior is when the size expression is evaluated.

When `typedef int VLA[n]` is executed (at line where `n = 3`), the typedef captures the VLA type with the size expression evaluated *at that point*. The value of `n` is 3, so `VLA` is equivalent to `int[3]`. This is a variably modified type, and the size is determined when the typedef declaration is reached.

Then `n = 100` changes `n`. But `VLA arr` declares an array using the type `VLA`, which was already determined to be `int[3]`. So `arr` is a 3-element array — `sizeof(arr)` is `3 * 4 = 12`.

For `sizeof(VLA)`: the typedef `VLA` already captured the size at the point of the typedef declaration. `VLA` is `int[3]`, so `sizeof(VLA)` is also `12`. The typedef does *not* re-evaluate `n` — the size was fixed when the typedef was reached.

Output: `12 12`.

## Common LLM Mistakes

1. **Thinking sizeof(VLA) re-evaluates n (C):** This is the most subtle and common mistake. LLMs often believe `sizeof(VLA)` would re-evaluate the size expression using the current value of `n`. In fact, the typedef captured the size when it was declared — `VLA` is equivalent to `int[3]`, not `int[n]` with lazy evaluation.
2. **Thinking both use current n (B):** LLMs may think VLA typedefs are re-evaluated lazily, making both 400. The typedef's size expression is evaluated once, at the point of the typedef declaration.
3. **Thinking VLA typedefs are illegal (D):** C11 explicitly allows typedefs for variably modified types at block scope (C11 §6.7.8p3). This is a valid, well-defined construct.

## Key Concepts

- A typedef for a VLA type evaluates the size expression *at the point of the typedef declaration* (C11 §6.7.8p3).
- Once evaluated, the typedef represents a fixed-size type — it does not re-evaluate the size expression later.
- Variables declared using the VLA typedef have the size that was determined when the typedef was reached.
