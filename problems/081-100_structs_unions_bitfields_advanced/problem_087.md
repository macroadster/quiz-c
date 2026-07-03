# Problem 087: Common Initial Sequence and Union Aliasing

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `union`, `common initial sequence`, `struct aliasing`

## Problem Statement

C11 §6.5.2.3p6 states that if a union contains several structures that share a *common initial sequence*, and if the union object currently contains one of these structures, it is permitted to inspect the common initial part of any of them *anywhere that a declaration of the completed type of the union is visible*. This rule is subtle and its scope is often misunderstood.

```c
#include <stdio.h>

struct Cat {
    int type;
    int legs;
    char *sound;
};

struct Dog {
    int type;
    int legs;
    double weight;
};

union Animal {
    struct Cat c;
    struct Dog d;
};

void print_type(struct Dog *dp) {
    printf("%d\n", dp->type);
}

int main(void) {
    union Animal a;
    a.c.type = 1;
    a.c.legs = 4;
    a.c.sound = "meow";
    print_type(&a.d);
    return 0;
}
```

## Question

Is the call `print_type(&a.d)` well-defined to print `1`?

## Options

- A) Yes — the common initial sequence rule allows this because `type` is in the common initial sequence and the union type is visible in `main`
- B) Yes — the common initial sequence rule applies globally regardless of where the union type is visible
- C) No — the common initial sequence guarantee only applies when the access is through the union itself, not through a pointer to a member; this is undefined behavior
- D) No — `struct Cat` and `struct Dog` do not share a common initial sequence because their third members differ
