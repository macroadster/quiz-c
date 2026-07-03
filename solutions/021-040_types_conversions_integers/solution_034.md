# Problem 034: Const Pointer Permutations — Solution

## Answer

**Correct: A)**

Let's analyze each pointer declaration and each operation:

- `const int *p1` — pointer to const int: the pointed-to value cannot be modified through `p1`, but `p1` itself can be reassigned.
- `int *const p2` — const pointer to int: `p2` itself cannot be reassigned, but the pointed-to value can be modified through `p2`.
- `const int *const p3` — const pointer to const int: neither `p3` nor the pointed-to value can be modified.

Line-by-line analysis:
- **Line A** (`*p1 = 20`): ERROR — `p1` points to `const int`, cannot modify `*p1`.
- **Line B** (`p1 = NULL`): OK — `p1` itself is not const.
- **Line C** (`*p2 = 20`): OK — `p2` points to non-const `int`, can modify `*p2`.
- **Line D** (`p2 = NULL`): ERROR — `p2` is a const pointer, cannot be reassigned.
- **Line E** (`*p3 = 20`): ERROR — `p3` points to `const int`, cannot modify `*p3`.
- **Line F** (`p3 = NULL`): ERROR — `p3` is a const pointer, cannot be reassigned.

Errors are on lines A, D, E, F.

## Common LLM Mistakes

1. **Confusing const pointer vs pointer to const:** LLMs may mix up `const int *` (pointer to const) and `int *const` (const pointer), leading to wrong answers about which operations are permitted.
2. **Thinking Line C is an error:** Since `p2` is `int *const`, some LLMs incorrectly think the `const` applies to the pointed-to value rather than the pointer itself.
3. **Including Line B as an error:** LLMs may think that because `p1` is declared with `const`, the pointer itself cannot be changed — but `const` in `const int *p1` only qualifies the pointed-to type.

## Key Concepts

- `const int *p` (or `int const *p`): the pointed-to value is const; the pointer itself can be reassigned
- `int *const p`: the pointer is const; the pointed-to value can be modified
- `const int *const p`: both the pointer and the pointed-to value are const
