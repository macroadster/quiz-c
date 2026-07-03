# Problem 085: Flexible Array Member Constraints — Solution

## Answer

**Correct: B)**

C11 §6.7.2.1p3 specifies a constraint: "A structure or union shall not contain a member with incomplete or function type... except that the last member of a structure with more than one named member may have incomplete array type." Separately, §6.7.2.1p3 also states: "a structure that contains a flexible array member... shall not be a member of another structure or union."

`struct Flex` has a flexible array member `items[]`. `struct Wrapper` contains `struct Flex f` as a member. This violates the constraint in §6.7.2.1p3, so a conforming compiler must issue a diagnostic. GCC and Clang both produce an error like "invalid use of structure with flexible array member."

## Common LLM Mistakes

1. **Thinking it compiles and works:** LLMs often focus on whether the runtime access is valid and overlook the constraint that a struct with a FAM cannot be embedded in another struct. This leads to answer A.
2. **Confusing constraint violation with UB:** Some LLMs know something is wrong but describe it as undefined behavior (C) rather than a compilation error. Constraint violations require a diagnostic — they are typically compilation errors, not silent runtime issues.
3. **Inventing a dynamic-allocation requirement:** Answer D's claim that FAM structs "must be dynamically allocated" is not a C standard rule. The standard only forbids embedding them in other aggregates and using them in certain contexts.

## Key Concepts

- A struct with a FAM cannot be a member of another struct or a member of a union (C11 §6.7.2.1p3).
- A struct with a FAM cannot be used as an array element.
- These are *constraint* violations, meaning the compiler must issue a diagnostic — in practice, a compilation error.
