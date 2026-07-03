# Problem 097: VLA sizeof is Evaluated at Runtime — Solution

## Answer

**Correct: B)**

While `sizeof` applied to a VLA *type expression* is evaluated at runtime (C11 §6.5.3.4p2), `sizeof` applied to a VLA *object* (a declared VLA variable) returns the size that was determined at the point of the VLA's declaration.

When `int vla[n]` is declared, `n` is 5, so `vla` is created as a 5-element array. The size of `vla` is fixed at declaration time: `5 * sizeof(int) = 20` bytes.

Later, `n = 10` changes the variable `n`, but this does *not* change the size of `vla`. The VLA was already created with 5 elements. `sizeof(vla)` still returns 20.

This is because `sizeof` on a VLA *object* refers to the actual array that was allocated, whose size was determined when the declaration was reached. Changing `n` after the declaration does not retroactively resize the array.

Output: `20 20`.

## Common LLM Mistakes

1. **Thinking sizeof reflects the current value of n (A):** The most common mistake. LLMs conflate the size of the VLA *object* (fixed at declaration) with a VLA *type expression* involving `n`. The object's size does not change when `n` changes.
2. **Thinking sizeof on VLAs is a compile-time error (C):** `sizeof` is perfectly valid on VLAs. The key distinction is that `sizeof` on a VLA type expression evaluates at runtime, but `sizeof` on a VLA object returns the size determined at declaration time.
3. **Thinking modifying n is UB (D):** There is nothing wrong with modifying `n` after the VLA declaration. The VLA's size was captured at declaration time. `n` is just a regular `int` variable — changing it has no effect on the already-created VLA.

## Key Concepts

- A VLA's size is determined at the point of its declaration and does not change afterward (C11 §6.7.6.2p5).
- `sizeof` applied to a VLA object returns the size fixed at declaration time, even if the variable used in the size expression has since changed.
- `sizeof` on a VLA *type expression* (not an object) evaluates the expression at runtime, which is a different scenario.
