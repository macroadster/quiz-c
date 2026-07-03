# Problem 018: Alignment Requirements and malloc — Solution

## Answer

**Correct: A)**

`malloc` returns memory suitably aligned for any standard type up to `max_align_t`, so both uses in the code are well-defined for standard types. However, `malloc` does NOT guarantee alignment for over-aligned types (types with alignment requirement stricter than `max_align_t`).

C11 §7.22.3/1 states: "The pointer returned if the allocation succeeds is suitably aligned so that it may be assigned to a pointer to any type of object with a fundamental alignment requirement and then used to access such an object." Fundamental alignment is any alignment supported by the implementation in all contexts, which is `_Alignof(max_align_t)` or less (C11 §6.2.8/2).

For the code in question:
- `struct S` containing `char` and `double` has fundamental alignment (typically 8 bytes for `double`). `malloc` guarantees correct alignment. ✅
- `long double` also has fundamental alignment (typically 8 or 16 bytes). `malloc` guarantees correct alignment. ✅

However, if a type were declared with `_Alignas(64)` (an extended alignment stricter than `max_align_t`), `malloc` would NOT guarantee correct alignment. For such types, `aligned_alloc` (C11 §7.22.3.1) must be used.

## Common LLM Mistakes

1. **Thinking malloc only aligns for char (selecting B):** LLMs sometimes drastically understate `malloc`'s alignment guarantee. `malloc` aligns for ALL standard types with fundamental alignment, not just `char`.
2. **Thinking malloc aligns for everything including over-aligned types (selecting C):** LLMs may overstate the guarantee. `malloc` only guarantees fundamental alignment. Over-aligned types (using `_Alignas` with a value exceeding `_Alignof(max_align_t)`) need `aligned_alloc`.
3. **Calling it "implementation-defined" (selecting D):** `malloc`'s alignment guarantee is NOT implementation-defined — it is specified by C11 §7.22.3/1. The guarantee is for fundamental alignment, which is well-defined.

## Key Concepts

- `malloc` guarantees alignment suitable for any type with fundamental alignment (C11 §7.22.3/1)
- Fundamental alignment means `_Alignof(max_align_t)` or less (C11 §6.2.8/2)
- For over-aligned types (alignment stricter than `max_align_t`), use `aligned_alloc` (C11 §7.22.3.1)
- `max_align_t` (from `<stddef.h>`) represents the maximum fundamental alignment
