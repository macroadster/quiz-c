# Problem 096: Compound Literals are Lvalues

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `compound literals`, `lvalue`, `modifiability`

## Problem Statement

Compound literals in C (unlike C++) are lvalues, meaning they can be modified unless the type is `const`-qualified. This allows some surprising patterns, such as taking the address of a compound literal or modifying it in-place.

```c
#include <stdio.h>

struct Pair { int a, b; };

void swap(struct Pair *p) {
    int tmp = p->a;
    p->a = p->b;
    p->b = tmp;
}

int main(void) {
    swap(&(struct Pair){3, 7});
    
    struct Pair *p = &(struct Pair){10, 20};
    p->a = 99;
    printf("%d %d\n", p->a, p->b);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) Compilation error: cannot take the address of a compound literal
- B) Compilation error: compound literals are not modifiable lvalues
- C) `99 20`
- D) Undefined behavior: compound literals are rvalues in C11
