# Problem 095: Compound Literal Lifetime and Scope — Solution

## Answer

**Correct: B)**

Per C11 §6.5.2.5p5: "If the compound literal occurs outside the body of a function, the object has static storage duration; otherwise, it has automatic storage duration associated with the enclosing block."

The key phrase is "enclosing block." The compound literal `(int[]){10, 20, 30}` appears inside the inner block `{ ... }`. Its lifetime is the automatic storage duration of *that inner block*. When the inner block exits (at `}`), the compound literal's storage is reclaimed.

After the inner block ends, `p` points to a destroyed object — it is a dangling pointer. The `return p` then returns this dangling pointer to `main`, where `q[1]` dereferences it. This is undefined behavior: accessing an object past the end of its lifetime (C11 §6.2.4p2).

Note: if the compound literal had appeared *outside* the inner block (directly in `get_ptr`), its lifetime would extend to the end of `get_ptr`. But `return p` would *still* be UB because the object is local. The inner block makes the UB happen even before the return.

## Common LLM Mistakes

1. **Assuming function-wide lifetime (A):** LLMs commonly think compound literals have automatic storage duration for the entire function, not just the enclosing block. The standard is explicit: "associated with the enclosing block."
2. **Assuming static storage duration (C):** Only compound literals at *file scope* have static storage duration. Compound literals inside function bodies have automatic storage duration.
3. **Thinking the UB is only at the return (D):** The dangling pointer problem begins when the inner block exits, not at the `return`. `p` becomes dangling before `return p` even executes. However, the formal UB occurs at the dereference `q[1]`, not at the creation of the dangling pointer itself.

## Key Concepts

- A compound literal inside a function has automatic storage duration associated with its *enclosing block*, not the entire function (C11 §6.5.2.5p5).
- Leaving the enclosing block destroys the compound literal, and any pointer to it becomes dangling.
- Only compound literals at file scope have static storage duration.
