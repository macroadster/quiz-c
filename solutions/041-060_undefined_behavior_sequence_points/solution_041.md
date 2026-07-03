# Problem 041: Array Subscript with Post-Increment — Solution

## Answer

**Correct: D)**

The expression `a[i] + i++` modifies `i` (via post-increment `i++`) and also reads `i` in `a[i]`, where the read in `a[i]` is not for the purpose of determining the value to be stored. Under C11 §6.5p2, if a side effect on a scalar object is unsequenced relative to either a different side effect on the same scalar object or a value computation using the value of the same scalar object, the behavior is undefined. The operands of the `+` operator are unsequenced relative to each other (C11 §6.5p3 — except for a few operators like `&&`, `||`, `?:`, and `,`, the order of evaluation of subexpressions is unspecified and unsequenced). Therefore, the modification of `i` by `i++` is unsequenced relative to the read of `i` in `a[i]`, making this undefined behavior.

## Common LLM Mistakes

1. **Assuming left-to-right evaluation of `+`:** LLMs often assume binary operators evaluate their left operand first. C does not guarantee this; the operands of `+` are unsequenced.
2. **Confusing "unspecified order" with "well-defined either way":** Even if one ordering would give 32 and another 42, the issue is not just unspecified order — it's UB because the modification and non-determining read are unsequenced.
3. **Thinking post-increment defers the modification to after the full expression:** The side effect of `i++` can occur at any point before the next sequence point, not necessarily "after" the value is used.

## Key Concepts

- The operands of most binary operators (including `+`) are unsequenced relative to each other in C11
- A side effect that is unsequenced relative to a value computation on the same object triggers UB (C11 §6.5p2)
- Post-increment modifies the operand as a side effect; the modification can happen at any time before the next sequence point
- The `[]` subscript operator internally involves reading `i`, which counts as a value computation on the same object being modified
