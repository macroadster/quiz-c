# Problem 035: Discarding Const Through Pointer Chains — Solution

## Answer

**Correct: C)**

The variable `x` is declared as `const int x = 42`, meaning it is a genuinely const-qualified object. The code uses a cast `(int **)&p` to work around the type system and ultimately writes through `**pp = 99` to the location of `x`.

Per C11 §6.7.3¶6: "If an attempt is made to modify an object defined with a const-qualified type through use of an lvalue with non-const-qualified type, the behavior is undefined."

The key distinction is that `x` is **defined** as `const int`. Even though the cast compiles and the pointer chain allows the write to proceed syntactically, the actual modification of a const-qualified object is undefined behavior. The compiler is entitled to place `x` in read-only memory, cache the value 42, or do anything else.

This is different from the case where a non-const object is accessed through a `const int *` pointer — removing the `const` in that case and modifying the object is well-defined because the underlying object was not declared const.

## Common LLM Mistakes

1. **Choosing A (prints 42):** LLMs may correctly identify that the compiler can optimize based on `const` but label this as "the compiler optimizes" rather than recognizing it as UB — the answer is UB, not a guaranteed print of 42.
2. **Choosing B (prints 99):** LLMs may think the cast successfully defeats const-correctness, but modifying a const-qualified object is UB regardless of how you obtain a writable pointer to it.
3. **Choosing D (compilation error):** The cast `(int **)&p` is allowed by C — explicit casts between pointer types are permitted. The error is at runtime (UB), not at compile time.

## Key Concepts

- Modifying an object defined with `const` is undefined behavior, regardless of how you obtain a non-const pointer to it (C11 §6.7.3¶6)
- Explicit pointer casts can circumvent type-system checks at compile time, but the resulting access may still be UB
- The distinction between "pointer to const" (access restriction) and "const object" (storage property) is crucial
