# Problem 064: Recursive Macro Expansion and Blue Paint

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Preprocessor, Linkage & Compilation Model
**Tags:** `macros`, `recursive-expansion`, `self-referential-macros`

## Problem Statement

The C preprocessor has a rule that prevents infinite recursion: when a macro is being expanded, any occurrence of that macro's own name within the resulting token sequence is "painted blue" and not expanded again (C11 §6.10.3.4¶2). This applies transitively through chains of mutual recursion. Consider how this rule interacts with the following code.

```c
#include <stdio.h>

#define A B
#define B A

#define F(x) x * 2
#define G(x) F(x + 1)

int main(void) {
    int A = 10;
    int B = 20;
    printf("%d\n", A);
    printf("%d\n", G(A));
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) `10` then `22`
- B) `20` then `42`
- C) `10` then `12`
- D) Compilation error: recursive macro definition
