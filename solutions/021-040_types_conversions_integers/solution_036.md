# Problem 036: Const-Qualified Array Parameter — Solution

## Answer

**Correct: A)**

C11 introduced the ability to place type qualifiers inside `[]` for array parameters (C11 §6.7.6.3¶7). The syntax `int arr[const]` is equivalent to `int *const arr` — it means the pointer parameter itself is const, not the elements.

Line-by-line analysis:

- **Line A** (`arr = NULL` in `f`): ERROR — `arr` is declared as `int arr[const]`, equivalent to `int *const arr`. The pointer itself is const and cannot be reassigned.
- **Line B** (`arr[0] = 42` in `f`): OK — the elements are not const; only the pointer is const.
- **Line C** (`arr = NULL` in `g`): OK — `const int arr[]` is equivalent to `const int *arr`. The pointer itself is not const; only the elements are const-qualified.
- **Line D** (`arr[0] = 42` in `g`): ERROR — `arr` is declared as `const int arr[]`, equivalent to `const int *arr`. The elements are const and cannot be modified.

Errors are on Lines A and D.

## Common LLM Mistakes

1. **Confusing `int arr[const]` with `const int arr[]`:** The `const` inside brackets qualifies the pointer, not the elements. `int arr[const]` is `int *const arr`, while `const int arr[]` is `const int *arr`.
2. **Thinking Line C is an error:** LLMs may think `const int arr[]` makes the pointer const, but the `const` applies to the element type, not the pointer parameter.
3. **Not recognizing the `[const]` syntax:** LLMs may think `int arr[const]` is a compilation error, but it is valid C11 syntax for array parameters.

## Key Concepts

- `int arr[const]` in a function parameter is equivalent to `int *const arr` — the pointer is const (C11 §6.7.6.3¶7)
- `const int arr[]` in a function parameter is equivalent to `const int *arr` — the pointed-to elements are const
- Array parameters always decay to pointers; qualifiers inside `[]` apply to the resulting pointer
