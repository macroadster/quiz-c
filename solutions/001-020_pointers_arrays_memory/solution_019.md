# Problem 019: Pointer to Array vs Array of Pointers — Solution

## Answer

**Correct: C)**

`func1` prints `6` correctly. `func2` causes undefined behavior because a 2D array is not the same as a pointer-to-pointer.

**`func1(a)`:** A 2D array `int a[2][3]` decays to a pointer to its first element, which is `int (*)[3]` — a pointer to an array of 3 ints. This matches the parameter type of `func1`. Inside `func1`, `p[1][2]` is computed as: `p[1]` advances by one `int[3]` (12 bytes) to point to the second row, then `[2]` accesses the third element. `a[1][2]` = `6`. This is well-defined.

**`func2((int **)a)`:** The cast `(int **)a` reinterprets the address of the 2D array as an `int**`. Inside `func2`, `p[1][2]` is evaluated as: first, `p[1]` reads an `int*` from the address `(int**)a + 1`, which is 8 bytes past `a`. But `a` contains actual `int` values (`{1, 2, 3, 4, 5, 6}`), not pointers! On a system with `sizeof(int*) == 8`, `p[1]` reads bytes 8–15 of the array, interpreting the integer values `3` and `4` (or `4` and `5` depending on byte offset) as a memory address. Dereferencing this garbage "address" with `[2]` is undefined behavior — likely a segfault.

The fundamental issue is that `int[2][3]` is a contiguous block of 6 ints, while `int**` expects an array of pointers, each pointing to a separate row. These have completely different memory layouts.

## Common LLM Mistakes

1. **Thinking 2D arrays and pointer-to-pointer are interchangeable (selecting A):** This is the most common C misconception. `int a[2][3]` is a contiguous block of 6 ints; `int**` expects an array of pointers. They have fundamentally different memory layouts.
2. **Thinking both cause UB (selecting B):** LLMs may incorrectly believe that a 2D array decays to `int*`, not `int (*)[3]`. A 2D array `int a[M][N]` decays to `int (*)[N]` — a pointer to an array of N ints — which is exactly what `func1` expects.
3. **Expecting a compile error (selecting D):** The conversion from `int[2][3]` to `int (*)[3]` is implicit and valid. The decay is automatic per C11 §6.3.2.1/3.

## Key Concepts

- A 2D array `int a[M][N]` decays to `int (*)[N]` (pointer to array of N ints), NOT to `int**`
- `int**` and `int (*)[N]` have completely different memory layouts — `int**` expects a level of indirection (array of pointers), while `int (*)[N]` expects contiguous rows
- Casting a 2D array to `int**` and indexing through it reinterprets data values as pointer values — undefined behavior
