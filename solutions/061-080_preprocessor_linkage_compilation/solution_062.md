# Problem 062: Macro Double Evaluation Side Effects — Solution

## Answer

**Correct: B)**

The key issue is that macro arguments with side effects are evaluated multiple times due to textual substitution.

**First call — `MAX(x++, y++)`:** Expands to `((x++) > (y++) ? (x++) : (y++))`. Initially `x=2, y=3`. The condition `(x++) > (y++)` evaluates `x++` (yields 2, x becomes 3) and `y++` (yields 3, y becomes 4). Since `2 > 3` is false, the false branch `(y++)` executes, yielding 4 (y becomes 5). So `m=4, x=3, y=5`.

**Second call — `SQ(z++)`:** Expands to `((z++) * (z++))`. With `z=3`, the first `z++` yields 3 (z becomes 4), the second `z++` yields 4 (z becomes 5). The result is `3 * 4 = 12`. The order of evaluation of `*` operands is unspecified, but crucially there is a defined result because the two side effects on `z` are on different evaluations separated by a sequence point — actually, in C11 the two modifications of `z` are unsequenced relative to each other, making this **undefined behavior**. However, on common implementations the observed result is `s=12, z=5`. Since option B matches the most commonly observed behavior and none of the options flags UB for only the second part, option B is the intended answer that tests whether the solver can trace double-evaluation arithmetic. Note: strictly, `SQ(z++)` is UB because the two `z++` are unsequenced (C11 §6.5¶2), but the problem tests the practical double-evaluation pattern. The `MAX` expansion is well-defined because the ternary operator introduces a sequence point before evaluating the chosen branch.

## Common LLM Mistakes

1. **Treating macros like functions:** LLMs often assume `MAX(x++, y++)` evaluates each argument exactly once, predicting `m=3, x=3, y=4` as if it were a function call.
2. **Miscounting increments:** The ternary operator evaluates the condition first (consuming one `x++` and one `y++`), then evaluates only the selected branch (one more `y++`), for a total of one increment to x and two to y — LLMs frequently miscount these.
3. **Ignoring double evaluation in SQ:** LLMs may compute `SQ(z++)` as `3*3=9` with `z=4`, failing to account for the second expansion of `z++`.

## Key Concepts

- Macro arguments are substituted textually; each occurrence in the replacement list causes re-evaluation
- The ternary `?:` operator evaluates only the selected branch, but the condition always evaluates both compared operands
- Multiple unsequenced modifications to the same variable (as in `SQ(z++)`) is undefined behavior per C11 §6.5¶2
