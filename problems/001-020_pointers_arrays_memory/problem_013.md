# Problem 013: Function Pointer Declaration and Calling

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `function-pointer`, `declaration-syntax`, `calling-convention`

## Problem Statement

A programmer explores different syntactic forms for declaring, assigning, and calling through function pointers in C. They test whether the address-of operator and the dereference operator are required.

```c
#include <stdio.h>

int square(int x) { return x * x; }

int main(void) {
    int (*fp1)(int) = square;
    int (*fp2)(int) = &square;
    
    int a = fp1(5);
    int b = (*fp2)(5);
    int c = (***fp1)(5);
    
    printf("%d %d %d\n", a, b, c);
    return 0;
}
```

## Question

What is the output of this program?

## Options

- A) 25 25 25
- B) Compile error: `***fp1` is invalid — you can only dereference a function pointer once
- C) 25 25 followed by undefined behavior because triple dereference goes through invalid memory
- D) 25 25 followed by a compile error on the `***fp1` line
