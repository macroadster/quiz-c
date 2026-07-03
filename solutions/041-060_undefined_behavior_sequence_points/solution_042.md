# Problem 042: Function Argument Evaluation Order — Solution

## Answer

**Correct: C)**

The expression `f(x = 3, x * 2)` contains two argument expressions: `x = 3` (which modifies `x`) and `x * 2` (which reads `x`). Under C11 §6.5.2.2p10, the order of evaluation of function arguments is unspecified. More critically, C11 §6.5p2 states that if a side effect on a scalar object is unsequenced relative to a value computation using the value of the same object, the behavior is undefined. The evaluations of different function arguments are unsequenced (not merely indeterminately sequenced) in C11, so the modification of `x` by the assignment `x = 3` is unsequenced relative to the read of `x` in `x * 2`. This is undefined behavior.

Note: In C17, this was changed — function argument evaluations are indeterminately sequenced (meaning they don't interleave, but the order is unspecified). Under C17, the result would be unspecified (either 9 or 13) but not UB. However, under C11, it is UB.

## Common LLM Mistakes

1. **Choosing "implementation-defined":** LLMs often confuse undefined behavior with implementation-defined behavior. The argument evaluation order is unspecified, but the real issue is the unsequenced modification and read of `x`, which is UB under C11.
2. **Assuming left-to-right argument evaluation:** Many LLMs default to assuming arguments are evaluated left-to-right (as in Java), leading them to compute 3 + 6 = 9.
3. **Confusing C11 and C17 semantics:** In C17, function argument evaluations were changed to be indeterminately sequenced, which would make this unspecified but not UB. Under C11, it is UB.

## Key Concepts

- Function argument evaluations are unsequenced in C11 (changed to indeterminately sequenced in C17)
- An unsequenced modification and read of the same scalar object is UB per C11 §6.5p2
- "Implementation-defined" requires the implementation to document a choice; "undefined behavior" imposes no requirements at all
- The comma between function arguments is NOT the comma operator — it does not introduce a sequence point
