# Problem 054: Uninitialized Variable as Its Own Initializer — Solution

## Answer

**Correct: C)**

The declaration `int x = x;` is syntactically valid in C — the variable `x` comes into scope at the point of its declarator (C11 §6.2.1p7), so `x` on the right-hand side refers to the variable being declared. However, at that point, `x` holds an indeterminate value.

Using an indeterminate value is undefined behavior under C11 in this context. C11 §6.3.2.1p2 states that if an lvalue designates an object of automatic storage duration that could have been declared with the `register` storage class (i.e., its address has never been taken), and that object is uninitialized, the behavior is undefined. Since `x` is an automatic variable whose address is never taken, and it holds an indeterminate value when read, reading it is UB.

Furthermore, even on platforms where `int` has no trap representations, the C11 rules still apply — the "address never taken" condition is sufficient for UB regardless of trap representations. This rule (sometimes called the "register-eligible" rule) was added to C11 to allow compilers to keep uninitialized variables in registers that might contain values from other types (like NaN-valued floating-point registers), which could trap.

## Common LLM Mistakes

1. **Choosing "indeterminate but well-defined" (option B):** LLMs often reason that since `int` has no trap representations on most platforms, reading an indeterminate value simply gives garbage but isn't UB. C11's "address never taken" rule makes it UB regardless.
2. **Expecting a compilation error:** The syntax `int x = x;` is valid C — the variable is in scope at the point of its initializer. Some compilers warn about this, but it is not a constraint violation.
3. **Assuming zero-initialization:** Some LLMs confuse automatic variables with static or global variables, which are zero-initialized. Automatic variables in `main` are not zero-initialized.

## Key Concepts

- Variables come into scope at the declarator, so `int x = x;` is syntactically valid (C11 §6.2.1p7)
- Reading an uninitialized automatic variable whose address has never been taken is UB (C11 §6.3.2.1p2)
- The "register-eligible" rule applies even when the type has no trap representations
- Only objects with static or thread-local storage duration are zero-initialized by default
