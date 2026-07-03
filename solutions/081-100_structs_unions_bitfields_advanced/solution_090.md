# Problem 090: Bit-field Width Exceeding Type Width — Solution

## Answer

**Correct: B)**

C11 §6.7.2.1p4 states: "The expression that specifies the width of a bit-field shall be an integer constant expression with a nonnegative value that does not exceed the width of an object of the type that would be specified were the colon and expression omitted."

For `unsigned int x : 33`, the type `unsigned int` has a width of 32 bits (since `sizeof(int) == 4`). A width of 33 exceeds this, which is a constraint violation. A conforming compiler must issue a diagnostic. In practice, GCC and Clang produce an error like "width of bit-field 'x' (33 bits) exceeds the width of its type (32 bits)."

The `_Bool y : 1` part is fine — `_Bool` can have a bit-field width of 0 or 1.

## Common LLM Mistakes

1. **Thinking the width is silently truncated (D):** LLMs sometimes assume the compiler quietly clamps the width. The standard makes this a constraint violation, so a diagnostic (error) is required. There is no silent truncation.
2. **Focusing on allowed types (C):** While C11 only guarantees `_Bool`, `signed int`, and `unsigned int` as bit-field types (other types are implementation-defined), the issue here is specifically the width exceeding the type width, not the choice of type.
3. **Thinking it compiles successfully (A):** LLMs may not verify the width constraint and assume any reasonable-looking bit-field declaration compiles. The constraint is strict: width ≤ number of bits in the type.

## Key Concepts

- Bit-field width must not exceed the width of the underlying type (C11 §6.7.2.1p4). This is a constraint, so violating it requires a diagnostic.
- The "width of the type" for `unsigned int` is `CHAR_BIT * sizeof(unsigned int)`, typically 32 bits.
- C11 guarantees `_Bool`, `signed int`, and `unsigned int` as valid bit-field types. Support for other types (e.g., `char`, `long`) is implementation-defined.
