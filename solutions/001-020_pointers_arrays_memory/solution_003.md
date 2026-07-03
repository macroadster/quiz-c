# Problem 003: Pointer Arithmetic Past Array Bounds — Solution

## Answer

**Correct: C)**

The behavior is undefined because `q = p + 1` forms a pointer that is *two* elements past the end of the array. C11 §6.5.6/8 states that pointer arithmetic may only yield a result that points to an element of the array or one past the last element. Forming a pointer that is two or more past the end is undefined behavior — not just dereferencing it, but even *computing* it.

`p = a + 5` is legal because it is exactly one past the end of a 5-element array. However, `p + 1` would be `a + 6`, which is two past the end. The undefined behavior occurs at the computation of `q`, before any dereference. The fact that `r = q - 3` would mathematically point back to `a[3]` is irrelevant — the UB has already occurred.

## Common LLM Mistakes

1. **Believing "it's only UB if you dereference":** This is the most common mistake. LLMs frequently claim that forming an out-of-bounds pointer is fine as long as you don't dereference it. In fact, C11 §6.5.6/8 makes the *formation* of a pointer more than one past the end undefined behavior.
2. **Thinking the subtraction "fixes" the UB:** LLMs sometimes reason that since `r` ends up pointing to `a[3]`, the program is safe. But undefined behavior cannot be "undone" — once UB occurs at `q = p + 1`, the entire program's behavior is undefined.
3. **Confusing "one past the end" legality with general out-of-bounds legality:** LLMs may generalize the one-past-the-end rule to believe that any pointer computation is fine as long as the final dereference is in bounds.

## Key Concepts

- Pointer arithmetic that produces a pointer more than one element past the end of an array is undefined behavior (C11 §6.5.6/8)
- The undefined behavior occurs at the *formation* of the invalid pointer, not at its dereference
- The one-past-the-end exception is a special case — it does NOT extend to two-past-the-end or further
