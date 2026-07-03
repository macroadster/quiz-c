# Problem 006: sizeof Applied to Dereferenced Pointer to Array — Solution

## Answer

**Correct: D)**

The output is `8 40 40`. Here's the breakdown:

1. `sizeof(p)`: `p` has type `int (*)[10]` — a pointer to an array of 10 ints. It is a pointer, so its size is `8` on this platform.

2. `sizeof(*p)`: Dereferencing `p` yields an expression of type `int[10]` — an array of 10 ints. `sizeof` applied to an array yields the total array size: `10 * 4 = 40`. Note that `sizeof` does not evaluate its operand, and `sizeof` on an array does not cause decay (C11 §6.3.2.1/3).

3. `sizeof(p[0])`: The subscript operator `p[0]` is defined as `*(p + 0)`, which is `*p`. So `p[0]` has the same type as `*p`, which is `int[10]`. Therefore `sizeof(p[0])` is also `40`.

The key insight is that `p[0]` does NOT yield a single `int` — it yields the entire array `int[10]`, because `p` is a pointer-to-array, not a pointer-to-int.

## Common LLM Mistakes

1. **Thinking `p[0]` gives a single int:** LLMs frequently confuse `int (*p)[10]` (pointer to array of 10 ints) with `int *p` (pointer to int). When `p` is `int (*)[10]`, `p[0]` is `*p` which has type `int[10]`, not `int`.
2. **Selecting "8 40 4":** This comes from the mistake of thinking `p[0]` is equivalent to accessing the first element of the array. It actually accesses the first (and only) array that `p` points to.
3. **Thinking `sizeof(*p)` causes a dereference/decay:** LLMs may worry that `*p` will cause the array to decay to a pointer. But `sizeof` is an exception — it does not evaluate its operand, and arrays don't decay inside `sizeof`.

## Key Concepts

- `int (*p)[N]` is a pointer to an array of N ints — distinct from `int *p` (pointer to a single int)
- `p[0]` when `p` is `int (*)[N]` yields an expression of type `int[N]`, not `int`
- `sizeof` does not evaluate its operand and does not trigger array-to-pointer decay (C11 §6.3.2.1/3)
