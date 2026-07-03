# Problem 014: Casting Between Function Pointer Types

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `function-pointer`, `cast`, `undefined-behavior`

## Problem Statement

A programmer casts a function pointer to a different function pointer type, then casts it back to the original type before calling it. They also try calling through the incompatible type directly.

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }

int main(void) {
    int (*fp)(int, int) = add;
    
    // Cast to incompatible type, then cast back
    void (*vp)(void) = (void (*)(void))fp;
    int (*fp2)(int, int) = (int (*)(int, int))vp;
    int result1 = fp2(3, 4);
    
    // Call through incompatible type directly
    int result2 = ((int (*)(int))fp)(10);
    
    printf("%d %d\n", result1, result2);
    return 0;
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Both calls are undefined behavior — casting function pointers is always UB
- B) `result1 = 7` is well-defined (cast back to original type), but the second call is undefined behavior (calling through incompatible type)
- C) Both calls work fine and print `7 10`
- D) Compile error: cannot cast between function pointer types
