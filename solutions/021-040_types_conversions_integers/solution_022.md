# Problem 022: Char Arithmetic and Promotion — Solution

## Answer

**Correct: B)**

`sizeof(a)` is 1, because `a` is a `char` and `sizeof(char)` is always 1 by definition (C11 §6.5.3.4). However, `sizeof(a + b)` yields 4 (i.e., `sizeof(int)`) because of integer promotion rules.

When `a + b` appears in an expression, both `char` operands are promoted to `int` before the addition is performed (C11 §6.3.1.1). The `sizeof` operator applied to an expression determines the type that the expression **would** have if evaluated — the result of `char + char` is `int` after promotion. Therefore `sizeof(a + b)` equals `sizeof(int)`, which is 4.

Critically, `sizeof` does not actually evaluate its operand (C11 §6.5.3.4¶2), but it still determines the type of the expression through the normal type rules.

## Common LLM Mistakes

1. **Expecting sizeof to preserve operand types:** LLMs may think `char + char` yields `char`, not understanding that integer promotion means all arithmetic on sub-`int` types produces `int`.
2. **Confusing sizeof with runtime evaluation:** Some LLMs may think `sizeof` evaluates the expression and then measures the result, rather than determining the compile-time type.
3. **Answering 1 2:** LLMs sometimes invent a rule that `char + char` widens to `short` (2 bytes), which is not how integer promotion works — it always goes to `int` at minimum.

## Key Concepts

- `sizeof(char)` is always 1 by definition in C
- Integer promotion converts `char`, `short`, and their signed/unsigned variants to `int` (or `unsigned int`) before arithmetic operations
- `sizeof` on an expression determines the type the expression would have without actually evaluating it
