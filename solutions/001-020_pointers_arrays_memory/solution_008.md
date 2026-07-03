# Problem 008: Strict Aliasing with char* Access — Solution

## Answer

**Correct: C)**

The `unsigned char*` access is well-defined and prints `byte 0: 0x04` (little-endian, least significant byte first). The `short*` access violates strict aliasing and is undefined behavior.

**`unsigned char*` access:** C11 §6.5/7 explicitly permits accessing any object through a character type (`char`, `unsigned char`, `signed char`). This is the "character type exception" to the strict aliasing rule. Reading `cp[0]` gives the first byte of `x`, which on a little-endian system is `0x04` (the least significant byte of `0x01020304`).

**`short*` access:** The effective type of the object at `&x` is `int`. The strict aliasing rule (C11 §6.5/7) permits access through: the effective type (`int`), a compatible type, a signed/unsigned variant of the effective type (`unsigned int`), or a character type. `short` is none of these — it is a different type entirely. Despite being a smaller integer type, `short` does not have a special aliasing privilege. Therefore `*(short *)&x` is undefined behavior.

## Common LLM Mistakes

1. **Thinking all integer types can alias each other:** LLMs often assume that since `short` and `int` are both integer types, they can alias freely. The strict aliasing rule only permits access through compatible types or signed/unsigned variants of the *same* type, not any integer type.
2. **Selecting "both are well-defined" (option A):** LLMs may conflate the character type exception with a general "smaller types can view larger types" rule. Only character types (`char`, `unsigned char`, `signed char`) have this privilege.
3. **Selecting "both are UB" (option D):** Some LLMs may over-apply the strict aliasing rule and forget the explicit character type exception. `unsigned char*` access is always safe.

## Key Concepts

- The strict aliasing rule (C11 §6.5/7) permits access through character types (`char`, `unsigned char`, `signed char`) to any object
- `short` and `int` are NOT compatible types and are not signed/unsigned variants of each other — casting `int*` to `short*` and dereferencing violates strict aliasing
- The strict aliasing rule is about type compatibility, not size relationships between types
