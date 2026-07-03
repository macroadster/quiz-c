# Problem 007: Strict Aliasing via Union Type-Punning — Solution

## Answer

**Correct: B)**

Method 1 (union type-punning) is well-defined in C11. Method 2 (pointer cast) violates strict aliasing and is undefined behavior.

**Method 1 — Union:** C11 §6.5.2.3 footnote 95 explicitly states: "If the member used to access the contents of a union object is not the same as the member last used to store a value in the object, the appropriate part of the object representation of the value is reinterpreted as an object representation in the new type." While this is a footnote (non-normative), the normative text in C11 §6.5.2.3 combined with C11 §6.2.6.1 supports union type-punning as well-defined, provided the sizes match and no trap representations are involved. `float` and `uint32_t` are both 32-bit, so this is safe.

**Method 2 — Pointer cast:** The expression `*(uint32_t *)&f` accesses a `float` object through a lvalue of type `uint32_t`. C11 §6.5/7 (the strict aliasing rule) only permits access through: the effective type, a compatible type, a signed/unsigned variant, or a character type. `uint32_t` is none of these with respect to `float`, so this is undefined behavior.

## Common LLM Mistakes

1. **Thinking both methods are UB (selecting C):** LLMs trained on C++ rules sometimes apply C++ union rules to C. In C++ (before C++20), reading an inactive union member is UB. In C11, union type-punning is well-defined. `memcpy` is also valid but is not the only option.
2. **Thinking both methods are well-defined (selecting A):** LLMs may ignore the strict aliasing rule entirely or assume that same-size types can always alias each other. The strict aliasing rule is based on type compatibility, not size.
3. **Confusing the C and C++ rules for unions (selecting D):** The claim that "only the last-stored member may be read" is a C++ rule, not a C rule. C11 explicitly permits union type-punning.

## Key Concepts

- Union type-punning is well-defined in C11 (§6.5.2.3, footnote 95) but is UB in C++ (until C++20)
- Pointer-cast type-punning (`*(TypeB *)&typeA_var`) violates the strict aliasing rule (C11 §6.5/7) unless the types are compatible or one is a character type
- Safe alternatives for type-punning: unions (C only) or `memcpy` (both C and C++)
