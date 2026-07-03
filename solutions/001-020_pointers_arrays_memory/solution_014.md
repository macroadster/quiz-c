# Problem 014: Casting Between Function Pointer Types — Solution

## Answer

**Correct: B)**

`result1 = 7` is well-defined, but the second call has undefined behavior.

**First call — cast-and-cast-back:** C11 §6.3.2.3/8 states: "A pointer to a function of one type may be converted to a pointer to a function of another type and back again; the result shall compare equal to the original pointer." This means casting `fp` to `void (*)(void)` and then back to `int (*)(int, int)` yields the original function pointer. Calling through `fp2` is equivalent to calling `add(3, 4)`, which returns `7`. This is well-defined.

**Second call — calling through incompatible type:** The expression `((int (*)(int))fp)(10)` calls `add` through a function pointer of type `int (*)(int)` — a function taking one `int` argument. But `add` expects two `int` arguments. C11 §6.5.2.2/9 states: "If the function is defined with a type that is not compatible with the type (of the expression) pointed to by the expression that denotes the called function, the behavior is undefined." The types `int(int, int)` and `int(int)` are not compatible (they have different numbers of parameters), so this call is undefined behavior.

## Common LLM Mistakes

1. **Thinking all function pointer casts are UB (selecting A):** LLMs may over-apply the strict aliasing concept to function pointers. C11 §6.3.2.3/8 explicitly guarantees that casting to any function pointer type and back is safe. The UB only occurs if you *call* through an incompatible type.
2. **Thinking both calls work (selecting C):** LLMs may assume that calling a two-parameter function with one argument simply passes garbage for the second parameter. While this might work on some ABIs, it is undefined behavior per the standard.
3. **Expecting a compile error (selecting D):** Casts between function pointer types are syntactically valid and compile without error. The issue is a runtime semantic one, not a syntactic problem.

## Key Concepts

- Casting between function pointer types is always valid; casting back yields the original pointer (C11 §6.3.2.3/8)
- Calling a function through a pointer of incompatible type is undefined behavior (C11 §6.5.2.2/9)
- Two function types are compatible only if they have compatible return types and the same number and types of parameters (C11 §6.7.6.3/15)
