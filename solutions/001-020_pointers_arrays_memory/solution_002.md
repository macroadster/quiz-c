# Problem 002: One-Past-the-End Pointer Subtraction — Solution

## Answer

**Correct: A)**

The program prints `3 4 3`. Let's trace through:

- `p = a + 4`: This forms a one-past-the-end pointer, which is legal per C11 §6.5.6/8. It must not be dereferenced, but it can participate in pointer arithmetic and comparison.
- `q = a + 1`: Points to `a[1]`.
- `d1 = p - q`: The difference between `a + 4` and `a + 1` is `3` (C11 §6.5.6/9). Both pointers point into (or one-past-the-end of) the same array, so this subtraction is well-defined.
- `d2 = (a + 4) - a`: The difference is `4`.
- `r = p - 2`: This is `(a + 4) - 2 = a + 2`, which points to `a[2]`. The value `a[2]` is `3`.
- `*r` dereferences `a + 2`, yielding `3`.

The one-past-the-end pointer `a + 4` is never dereferenced — it is only used in arithmetic and subtraction, both of which are perfectly legal.

## Common LLM Mistakes

1. **Thinking `a + 4` is out of bounds or UB:** LLMs sometimes confuse "one past the end" (legal to form, per C11 §6.5.6/8) with "out of bounds" (illegal). The one-past-the-end pointer is a special case that is explicitly permitted.
2. **Confusing the value at `a[2]` with `a[3]`:** When computing `p - 2` where `p = a + 4`, some LLMs get `a[3] = 4` instead of correctly getting `a[2] = 3`, leading them to select option C.
3. **Claiming pointer subtraction with one-past-the-end is UB:** Some LLMs believe that pointer subtraction requires both pointers to point to actual elements of the array, but C11 §6.5.6/9 explicitly permits one-past-the-end pointers in subtraction.

## Key Concepts

- A pointer to one past the last element of an array is valid to form and use in arithmetic/comparison, but must not be dereferenced (C11 §6.5.6/8)
- Pointer subtraction between two pointers into the same array (or one past the end) yields the difference in element indices (C11 §6.5.6/9)
- Subtracting from a one-past-the-end pointer to get back into the array yields a valid, dereferenceable pointer
