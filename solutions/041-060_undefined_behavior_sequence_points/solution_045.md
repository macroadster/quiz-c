# Problem 045: Type-Punning Through Pointer Cast — Solution

## Answer

**Correct: C)**

This code violates the strict aliasing rule. C11 §6.5p7 specifies the types through which an object may have its stored value accessed. An object with effective type `float` may only be accessed through: a `float` lvalue, a qualified version of `float`, a signed/unsigned type corresponding to `float` (there is none), a character type, or an aggregate/union containing one of these types. `uint32_t` (which is typically `unsigned int`) is none of these, so accessing the `float` object `f` through a `uint32_t*` is undefined behavior.

Even though `sizeof(float) == sizeof(uint32_t)` and the programmer's intent is to examine the bit representation, the strict aliasing rule forbids this access. The correct approach is to use `memcpy` (which copies through `unsigned char`, which is always permitted) or a union (which C11 explicitly permits for type-punning).

## Common LLM Mistakes

1. **Assuming pointer casts are safe if sizes match:** LLMs often focus on whether the sizes match and forget about the strict aliasing rule. Equal sizes are necessary but not sufficient for legal type-punning.
2. **Claiming this is implementation-defined due to byte order:** While the bit pattern interpretation is indeed byte-order dependent, the fundamental issue is that the access itself is UB — the program never gets to the point of interpreting bytes.
3. **Confusing common practice with defined behavior:** This pattern works on many compilers (especially with `-fno-strict-aliasing`), leading LLMs to classify it as well-defined based on training data showing this idiom.

## Key Concepts

- The strict aliasing rule (C11 §6.5p7) restricts the types of lvalues through which an object's stored value may be accessed
- `char*` and `unsigned char*` may alias any type, but `uint32_t*` may not alias `float`
- `memcpy` is the standard-conforming way to type-pun between types of equal size
- Union type-punning is explicitly permitted in C11 (unlike C++), as an alternative to `memcpy`
