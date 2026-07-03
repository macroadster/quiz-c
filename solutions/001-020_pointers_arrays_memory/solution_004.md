# Problem 004: sizeof on Array Parameters — Solution

## Answer

**Correct: A)**

The output is `40 8 8`. Here's the breakdown:

1. `sizeof(a)` in `main`: `a` is declared as `int a[10]`, so `sizeof(a)` is `10 * 4 = 40` bytes. When `sizeof` is applied directly to an array name, the array does NOT decay to a pointer.

2. `sizeof(arr)` in `print_size`: Despite the parameter being declared as `int arr[10]`, C11 §6.7.6.3/7 states that a parameter declared as "array of T" is adjusted to "pointer to T". So `arr` is actually `int*`, and `sizeof(arr)` is `sizeof(int*)` = `8`. The `10` in the declaration is completely ignored — it has no semantic effect.

3. `sizeof(&a)` in `main`: `&a` has type `int (*)[10]` — a pointer to an array of 10 ints. This is still a pointer, so `sizeof(&a)` is `sizeof(int (*)[10])` = `8` (the size of any pointer on this platform).

## Common LLM Mistakes

1. **Believing `int arr[10]` preserves array type in function parameters:** LLMs frequently believe that specifying the size in a function parameter (`int arr[10]`) means the parameter retains its array type. In C, array parameters always decay to pointers (C11 §6.7.6.3/7).
2. **Confusing `sizeof(&a)` with `sizeof(a)`:** LLMs sometimes think `&a` gives the size of the array. `&a` is a pointer-to-array, still a pointer — 8 bytes on a 64-bit platform. The type is `int (*)[10]`, not `int[10]`.
3. **Claiming the output is `40 40 40`:** LLMs that misunderstand both array parameter decay and the `&` operator may select option B, believing array size information is preserved everywhere.

## Key Concepts

- Function parameters declared as arrays are always adjusted to pointers (C11 §6.7.6.3/7) — the size in `int arr[10]` is purely decorative
- `sizeof` applied directly to an array variable yields the total array size (no decay occurs)
- `&array` produces a pointer-to-array type, which is still a pointer and has pointer size
