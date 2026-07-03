# Problem 078: Trigraphs and Source Character Mapping — Solution

## Answer

**Correct: B)**

Translation phase 1 converts trigraph sequences to their single-character equivalents *before* any other processing (C11 §5.1.1.2¶1). The relevant trigraphs are: `??/` → `\`, `??(` → `[`, `??)` → `]`, `??!` → `|`.

**First block:**
```c
// What does this print??/
printf("Surprise!\n");
```
The trigraph `??/` is converted to `\` in phase 1, producing:
```c
// What does this print\
printf("Surprise!\n");
```
Then in phase 2 (line splicing), the `\⏎` joins the lines:
```c
// What does this printprintf("Surprise!\n");
```
This entire line is a `//` comment! The `printf("Surprise!\n");` is commented out and does **not** execute.

**Second block:**
```c
int n = sizeof(arr) / sizeof(arr??(0??));
```
`??(` → `[` and `??)` → `]`, so this becomes:
```c
int n = sizeof(arr) / sizeof(arr[0]);
```
`sizeof(arr)` = 12 (3 ints × 4 bytes), `sizeof(arr[0])` = 4. `n` = **3**. Prints **3**.

**Third block:**
```c
printf("Hello??!\n");
```
`??!` → `|`, so this becomes:
```c
printf("Hello|\n");
```
Prints **Hello|**.

The output is `3` then `Hello|`. No `Surprise!` because that printf was consumed by the comment.

## Common LLM Mistakes

1. **Forgetting that trigraphs apply inside comments:** Trigraph replacement happens in phase 1, before comment recognition in phase 3. The `??/` inside the `//` comment is still converted to `\`, which then triggers line splicing.
2. **Thinking trigraphs only apply outside strings:** Trigraphs are replaced *everywhere* in the source — inside comments, string literals, and any other context. `"Hello??!"` becomes `"Hello|"`.
3. **Not connecting `??/` → `\` → line splice → comment extension:** The chain of three translation phases (trigraph → line splice → comment) is required to understand why `Surprise!` is not printed. LLMs often miss one step in this chain.

## Key Concepts

- Trigraph replacement (phase 1) happens before *everything* else — before line splicing (phase 2) and comment recognition (phase 3)
- Trigraphs are replaced even inside string literals and comments — the replacement is purely character-level
- The `??/` → `\` conversion in a `//` comment creates a line splice that extends the comment to the next line, a classic trigraph gotcha
