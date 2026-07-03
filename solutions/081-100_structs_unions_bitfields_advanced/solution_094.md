# Problem 094: Mixing Designated and Non-Designated Initializers — Solution

## Answer

**Correct: A)**

When designated and non-designated (positional) initializers are mixed, the positional initializer initializes the element *after* the one most recently designated (C11 §6.7.9p17: "each subsequent initializer without a designation initializes the subobject that would be selected by incrementing the designator").

Tracing `{ [2] = 5, 6, 7, [0] = 1, 2 }`:
1. `[2] = 5` — sets `arr[2] = 5`, current position is now index 2.
2. `6` — no designator, so fills next: `arr[3] = 6`, current position is now 3.
3. `7` — fills next: `arr[4] = 7`, current position is now 4.
4. `[0] = 1` — jumps back: sets `arr[0] = 1`, current position is now 0.
5. `2` — fills next: `arr[1] = 2`, current position is now 1.
6. `arr[5]` is not initialized explicitly — zero-initialized.

But we also need to check if `arr[2]` is overridden. The initializers are processed in order, and `arr[2]` was set to 5 at step 1. No later initializer touches `arr[2]`, so it remains 5.

Result: `arr = {1, 2, 5, 6, 7, 0}`.

Output: `1 2 5 6 7 0`.

## Common LLM Mistakes

1. **Thinking the `[0] = 1` jump resets arr[2] (B):** LLMs sometimes think jumping back with a designator clears elements that were already initialized. It does not — previously initialized elements retain their values unless explicitly overridden.
2. **Forgetting that positional initializers follow the designator (C):** After `[0] = 1`, the next positional initializer `2` fills `arr[1]`, not `arr[5]` or some other position. LLMs may lose track of the "current position" after a backward jump.
3. **Processing designators in order of array index (D):** Some LLMs reorder the initializers by index instead of processing them in source order. C11 processes initializers in the order they appear in the source.

## Key Concepts

- Non-designated initializers fill the element following the most recently designated element (C11 §6.7.9p17).
- Designators can jump backward in the array. Previously initialized elements retain their values unless overridden.
- Initializer list processing occurs in source order, not in index order.
