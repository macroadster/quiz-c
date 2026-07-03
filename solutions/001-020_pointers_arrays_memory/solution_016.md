# Problem 016: malloc(0) and realloc Semantics — Solution

## Answer

**Correct: C)**

`malloc(0)` returns either NULL or a unique pointer (implementation-defined), and `realloc(q, 0)` has implementation-defined behavior in C11.

**`malloc(0)`:** C11 §7.22.3/1 states: "If the size of the space requested is zero, the behavior is implementation-defined: either a null pointer is returned to indicate an error, or the behavior is as if the size were some nonzero value, except that the returned pointer shall not be used to access an object." So `malloc(0)` may return NULL or a unique non-null pointer — it's up to the implementation.

**`realloc(NULL, sizeof(int))`:** C11 §7.22.3.5/3 states: "If `ptr` is a null pointer, the `realloc` function behaves like the `malloc` function for the specified size." So `realloc(NULL, sizeof(int))` is equivalent to `malloc(sizeof(int))` — well-defined.

**`realloc(q, 0)`:** In C11, `realloc(ptr, 0)` when `ptr` is non-null has implementation-defined behavior per §7.22.3/1. The old object may or may not be deallocated, and the function may return NULL or a unique pointer. (Note: C23/C2x changed this — `realloc(ptr, 0)` with non-null `ptr` is now defined to have undefined behavior. But under C11, it's implementation-defined.)

## Common LLM Mistakes

1. **Claiming `malloc(0)` is UB (selecting B):** LLMs sometimes think zero-size allocation is undefined. It's implementation-defined, not undefined — both NULL and non-null returns are valid.
2. **Claiming `malloc(0)` must return non-null and `realloc(q, 0)` always returns NULL (selecting D):** LLMs may over-specify the behavior. `malloc(0)` *may* return NULL or non-null. `realloc(q, 0)` does not always return NULL — the behavior is implementation-defined.
3. **Confusing "implementation-defined" with "undefined":** These are distinct concepts in C. Implementation-defined means the implementation must document a consistent choice; undefined means anything can happen.

## Key Concepts

- `malloc(0)` has implementation-defined behavior — it may return NULL or a unique non-null pointer (C11 §7.22.3/1)
- `realloc(NULL, n)` is equivalent to `malloc(n)` (C11 §7.22.3.5/3)
- `realloc(ptr, 0)` for non-null `ptr` is implementation-defined in C11 (this changed in C23 to be undefined behavior)
