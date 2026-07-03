# Problem 011: Pointer Comparison After free() — Solution

## Answer

**Correct: B)**

The program has undefined behavior. After `free(p)`, the value of `p` becomes indeterminate. Using the value of `p` in any way — even without dereferencing — is undefined behavior.

C11 §6.2.4/2 states that the value of a pointer becomes indeterminate when the object it points to reaches the end of its lifetime. `free(p)` ends the lifetime of the allocated object. C11 §J.2 (informative) lists "The value of a pointer that refers to space deallocated by a call to the `free` or `realloc` function is used" as undefined behavior.

This means:
- `p == q`: Uses the indeterminate value of `p` → UB
- `printf("%p", (void *)p)`: Uses the indeterminate value of `p` → UB

The key insight is that the UB is not about *dereferencing* the pointer — it's about *using its value at all*. The pointer variable `p` still exists, but its value is indeterminate after `free`. Even reading the bit pattern of `p` to pass to `printf` or compare with `q` is UB.

## Common LLM Mistakes

1. **Believing "no dereference = no UB" (selecting A):** This is the most common mistake. LLMs reason that since `p` is never dereferenced (`*p` never appears), the program is safe. But using the *value* of a freed pointer is itself UB, not just dereferencing it.
2. **Thinking only the printf is problematic (selecting D):** Some LLMs partially apply the rule — they recognize the `printf` might be an issue but think the comparison is fine. Both operations use the indeterminate value and are UB.
3. **Calling it "implementation-defined" (selecting C):** LLMs may soften "undefined" to "implementation-defined," believing the pointer retains its bit pattern but with unpredictable comparison results. The standard is clear: it's undefined behavior, not implementation-defined.

## Key Concepts

- After `free()`, the value of the pointer becomes indeterminate — *using* it in any way is UB, not just dereferencing (C11 §6.2.4/2, J.2)
- "Using" includes comparison, printing, copying, or any operation that reads the pointer's value
- This is a consequence of the memory model: the implementation may unmap pages, invalidate pointer representations, etc.
