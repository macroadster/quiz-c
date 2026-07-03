# Problem 032: NaN Comparisons — Solution

## Answer

**Correct: A)**

Under IEEE 754, NaN (Not a Number) has a unique property: **all comparisons involving NaN return false**, except for the not-equal operator (`!=`), which returns true. This is defined in IEEE 754 §5.11.

- `nan_val == nan_val` → false (0): NaN is not equal to itself.
- `nan_val != nan_val` → true (1): NaN is not equal to anything, including itself.
- `nan_val < 0.0` → false (0): NaN is unordered with respect to all values.
- `nan_val >= 0.0` → false (0): NaN is unordered, so it is neither greater than, equal to, nor less than any value.

The output is `0100`.

Note that `nan_val < 0.0` and `nan_val >= 0.0` are both false — these are not complementary when NaN is involved, which violates the usual trichotomy of real numbers.

## Common LLM Mistakes

1. **Thinking < and >= are complementary:** LLMs often assume that if `x < 0` is false, then `x >= 0` must be true. With NaN, both can be false because NaN is unordered.
2. **Getting nan != nan wrong:** Some LLMs may think `!=` also returns false for NaN, but `!=` is the one comparison that returns true when NaN is involved.
3. **Choosing 0110:** LLMs may incorrectly think `nan < 0.0` is true because NaN might be treated as a negative value or similar misconception.

## Key Concepts

- NaN compared with any value (including itself) using `==`, `<`, `<=`, `>`, `>=` always returns false
- `NaN != NaN` is the one exception — it returns true
- IEEE 754 comparisons with NaN are "unordered" — the standard trichotomy (less, equal, greater) does not hold
