# Problem 099: _Alignas and _Alignof Interactions

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `_Alignas`, `_Alignof`, `alignment`, `struct layout`

## Problem Statement

`_Alignas` can request stricter alignment for a struct member or variable, but it cannot request *weaker* alignment than the type's natural requirement. `_Alignof` queries the alignment requirement of a type. When `_Alignas` is used on a struct member, it affects the struct's overall size and alignment.

```c
#include <stdio.h>
#include <stdalign.h>

struct S {
    char a;
    _Alignas(16) int b;
    char c;
};

int main(void) {
    printf("%zu %zu %zu\n", alignof(struct S), sizeof(struct S), 
           offsetof(struct S, b));
    return 0;
}
```

## Question

What is the output? (Assume `sizeof(int) == 4`, `sizeof(char) == 1`.)

## Options

- A) `4 12 4`
- B) `16 32 16`
- C) `16 48 16`
- D) `16 24 16`
