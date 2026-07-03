# Problem 052: Offsetof-Style Null Pointer Arithmetic — Solution

## Answer

**Correct: B)**

The expression `((type *)0)->member` is formally undefined behavior in C11. The `->` operator is defined as `(*ptr).member` (C11 §6.5.2.3p4), which means `((type *)0)->member` is equivalent to `(*(type *)0).member`. This dereferences a null pointer, which is UB per C11 §6.5.3.2p4.

The fact that `&` is applied to the result does not retroactively make the dereference well-defined. The `&` operator requires an lvalue operand (C11 §6.5.3.2p1), and `((type *)0)->member` produces an lvalue by dereferencing a null pointer. The standard does not have a special rule that combines `&` and `*` into a no-op — they are separate operations, and the dereference is UB regardless of what is done with the result.

Many compilers *do* implement `offsetof` this way internally (using compiler-specific built-ins or extensions that make this pattern safe within their implementation), but user code cannot rely on this. The standard provides the `offsetof` macro in `<stddef.h>` precisely because this pattern is not portably well-defined.

## Common LLM Mistakes

1. **Believing `&` and `->` cancel out:** LLMs often reason that `&(ptr->member)` never "really" dereferences the pointer because the address-of operator undoes the indirection. The C standard does not define a combined `&*` as a special case that avoids the dereference.
2. **Confusing compiler intrinsics with portable C:** Many `offsetof` implementations in standard headers use this exact pattern, but they rely on compiler-specific guarantees, not on standard C semantics.
3. **Assuming "works in practice" means "well-defined":** This pattern works on virtually every compiler, which makes LLMs confident it's defined. But it is formally UB, and the standard `offsetof` macro exists for a reason.

## Key Concepts

- `ptr->member` is defined as `(*ptr).member`, which involves a dereference (C11 §6.5.2.3p4)
- Dereferencing a null pointer is UB regardless of whether the result is immediately used with `&`
- The standard `offsetof` macro from `<stddef.h>` is the correct, portable way to compute member offsets
- Compiler headers may use UB internally with compiler-specific guarantees — user code should not imitate this
