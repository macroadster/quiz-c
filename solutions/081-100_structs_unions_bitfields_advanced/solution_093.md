# Problem 093: Designated Initializers with Repeated Members — Solution

## Answer

**Correct: B)**

C11 §6.7.9p19 allows a designator to appear multiple times. When it does, the initialization occurs in initializer-list order. Each initializer for a particular subobject overrides any previous initializer for that same subobject. Other subobjects are not affected.

Tracing through the initializer `{ [0] = 10, [1] = 20, [0] = 30, [2] = 40 }`:
1. `[0] = 10` — sets `arr[0] = 10`
2. `[1] = 20` — sets `arr[1] = 20`
3. `[0] = 30` — overrides `arr[0]`, now `arr[0] = 30`
4. `[2] = 40` — sets `arr[2] = 40`
5. `arr[3]` is not explicitly initialized — it is zero-initialized (C11 §6.7.9p21).

Result: `arr = {30, 20, 40, 0}`.

Output: `30 20 40 0`.

## Common LLM Mistakes

1. **Thinking repeated designators cause a compilation error (C):** C11 explicitly allows repeated designators. The last value wins. This is different from some LLMs' expectation that duplicate designators would be flagged.
2. **Thinking the override resets subsequent elements (D):** The override only affects the specifically designated element. `arr[1]` retains its value of 20 from the earlier initializer. There is no "reset" of unrelated elements.
3. **Choosing the first value instead of the last (A):** Some LLMs pick `arr[0] = 10` (the first designator) instead of `arr[0] = 30` (the last). The standard clearly states "the last one wins" — each initializer for a subobject overrides any previous one.

## Key Concepts

- Repeated designators are allowed in C11. The last initializer for a given subobject takes effect (C11 §6.7.9p19).
- Earlier initializer expressions for an overridden subobject may or may not be evaluated — this is unspecified. But the final value is determined by the last initializer.
- Elements without any initializer (implicit or explicit) are zero-initialized.
