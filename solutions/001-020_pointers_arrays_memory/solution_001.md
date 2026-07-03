# Problem 001: Pointer Arithmetic Through char* Cast — Solution

## Answer

**Correct: D)**

The program prints `30` followed by `2`. Here's the trace: `p` points to `arr[0]`. The expression `(char *)p + 8` adds 8 bytes to `p`'s address. Since `sizeof(int) == 4`, 8 bytes advances past exactly two `int` elements, landing at `arr[2]` which holds `30`. The cast back to `int*` is valid because the resulting address is correctly aligned and points within the original `int` array. For the pointer subtraction `q - p`, per C11 §6.5.6/9, the result is the difference of the subscripts of the two array elements — `q` points to `arr[2]` and `p` points to `arr[0]`, so the result is `2`, not `8`. Pointer subtraction counts in units of the pointed-to type, not in bytes.

Accessing `int` objects through `char*` casts is explicitly allowed by C11 §6.5/7 (the strict aliasing rule permits `char` type access to any object), and casting back to the original type is well-defined as long as alignment is satisfied.

## Common LLM Mistakes

1. **Confusing byte offset with element offset in pointer subtraction:** LLMs often report `q - p` as `8` because 8 bytes were added, forgetting that pointer subtraction yields the difference in elements of the pointed-to type, not bytes.
2. **Claiming strict aliasing violation:** LLMs sometimes claim that casting between `int*` and `char*` violates strict aliasing. In fact, `char*` is explicitly permitted to alias any type (C11 §6.5/7), and casting back to the original `int*` type to access the original `int` objects is well-defined.
3. **Getting the target element wrong:** Some LLMs compute 8 / 4 = 2 correctly but then claim the result is `arr[2] = 30` while selecting the wrong option that says `20` (off-by-one from `arr[1]`).

## Key Concepts

- Pointer arithmetic through `char*` operates in byte units; adding `N` bytes to a `char*` then casting back to `T*` effectively advances by `N / sizeof(T)` elements
- Pointer subtraction (C11 §6.5.6/9) always yields results in units of the pointed-to type, not bytes
- The strict aliasing rule (C11 §6.5/7) explicitly allows character types (`char`, `unsigned char`, `signed char`) to alias any object type
