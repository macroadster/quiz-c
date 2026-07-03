# Problem 047: Character Pointer Aliasing Exception — Solution

## Answer

**Correct: B)**

This code has undefined behavior for two reasons. First, the strict aliasing rule (C11 §6.5p7) permits a `char*` or `unsigned char*` to access an object of any type — but it does NOT work in reverse. The exception allows character types to *read* any object; it does not allow accessing an array of `unsigned char` through a `double*`. The object `buf` has effective type `unsigned char[8]`, and accessing it through a `double` lvalue is not permitted by the aliasing rules (a `double` is not a character type, not a compatible type, and not an aggregate containing `unsigned char`).

Second, `buf` is a `char` array with no alignment guarantee for `double`. C11 §6.3.2.3p7 states that converting a pointer to a type with stricter alignment requirements results in undefined behavior if the pointer is not suitably aligned. A stack-allocated `unsigned char buf[8]` has alignment of 1 (alignof `unsigned char`), while `double` typically requires alignment of 8. The cast `(double *)buf` may produce a misaligned pointer.

## Common LLM Mistakes

1. **Believing the `char*` aliasing exception is bidirectional:** The most common mistake. The rule says a `char*` may alias *any* type, NOT that *any* type may alias `char`. The exception is one-directional.
2. **Focusing only on alignment and missing the aliasing violation:** Some LLMs correctly identify the alignment problem but miss the strict aliasing violation, or vice versa. Both are independently sufficient to cause UB.
3. **Computing the IEEE 754 value and assuming the code works:** LLMs may correctly compute that the bytes represent 1.0 on little-endian and assume the code is well-defined because the intent is clear. Intent does not affect whether the behavior is defined.

## Key Concepts

- The `char*` aliasing exception (C11 §6.5p7) is asymmetric: `char*` may read any object, but other types may not access `char` arrays through non-character lvalues
- Pointer casts to types with stricter alignment requirements can produce undefined behavior (C11 §6.3.2.3p7)
- The correct way to type-pun bytes into a `double` is `memcpy(&d, buf, sizeof d)`, which avoids both aliasing and alignment issues
- Alignment of stack arrays is only guaranteed to match the element type's alignment
