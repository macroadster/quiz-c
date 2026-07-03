# Problem 061: Macro Operator Precedence Trap — Solution

## Answer

**Correct: B)**

The macro `SQUARE(x)` expands to `x * x` (without parentheses), and `DOUBLE(x)` expands to `x + x` (without parentheses). This means the expanded expressions are subject to C's operator precedence rules applied to the raw token substitution, not to the "intended" meaning.

- `SQUARE(a + 1)` expands to `a + 1 * 1 + a` which is `a + (1*1) + a` = `3 + 1 + 3` = **7** (not `(a+1)*(a+1)` = 16).
- `100 / DOUBLE(5)` expands to `100 / 5 + 5` which is `(100/5) + 5` = `20 + 5` = **25** (not `100 / (5+5)` = 10).
- `SQUARE(DOUBLE(2))` expands to `DOUBLE(2) * DOUBLE(2)` → `2 + 2 * 2 + 2` → `2 + (2*2) + 2` = `2 + 4 + 2` = **8** (not `(2+2)*(2+2)` = 16).

The output is `7 25 8`.

## Common LLM Mistakes

1. **Assuming macros respect mathematical grouping:** LLMs often mentally "parenthesize" macro arguments as if the macro were a function, computing `SQUARE(a+1)` as `(a+1)*(a+1) = 16` instead of the raw text substitution `a+1*1+a = 7`.
2. **Forgetting precedence in division context:** The expansion `100 / 5 + 5` is often misread as `100 / (5+5)` because the intent of `DOUBLE` seems obvious, but text substitution doesn't create grouping.
3. **Mis-tracing nested macro expansion:** `SQUARE(DOUBLE(2))` requires expanding both macros and then applying precedence to the flat expression `2 + 2 * 2 + 2`, which LLMs frequently compute as `4 * 4 = 16`.

## Key Concepts

- Macros perform textual substitution, not semantic evaluation — no implicit parenthesization occurs
- C operator precedence applies to the tokens *after* macro expansion, not to the "intended" macro semantics
- Properly written macros should parenthesize both the entire body and each parameter: `#define SQUARE(x) ((x) * (x))`
