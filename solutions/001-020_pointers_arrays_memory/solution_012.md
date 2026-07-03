# Problem 012: Address of Stack Variable After Scope Exit — Solution

## Answer

**Correct: C)**

The program has undefined behavior because the compound literal `(int[]){10, 20, 30}` has automatic storage duration associated with the enclosing block of the function `get_values`. When `get_values` returns, the compound literal's lifetime ends, and `p` becomes a dangling pointer.

Per C11 §6.5.2.5/5: "If the compound literal occurs outside the body of a function, the object has static storage duration; otherwise, it has automatic storage duration associated with the enclosing block." The compound literal in `get_values` is inside a function body, so it has automatic storage duration — it lives on the stack and is destroyed when the function returns.

This is a common misconception because compound literals *look* like constants (they use braces and literal values), leading programmers to assume they have static storage duration. But the storage duration depends solely on whether they appear at file scope or block scope.

## Common LLM Mistakes

1. **Thinking compound literals have static storage duration (selecting A):** LLMs often assume compound literals are like string literals, which do have static storage duration. But compound literals at block scope have automatic storage duration (C11 §6.5.2.5/5).
2. **Thinking compound literals are heap-allocated (selecting B):** LLMs may confuse compound literals with `malloc`-based allocation. Compound literals are not dynamically allocated — at block scope they are automatic (stack), at file scope they are static.
3. **Expecting a compile error (selecting D):** There is nothing syntactically or semantically wrong with returning a pointer to a compound literal — the code compiles fine. The problem is a runtime issue (dangling pointer), not a compile-time error.

## Key Concepts

- Compound literals at block scope have automatic storage duration (C11 §6.5.2.5/5) — they are destroyed when their enclosing block exits
- Compound literals at file scope have static storage duration
- Returning a pointer to a block-scope compound literal creates a dangling pointer, just like returning `&local_var`
