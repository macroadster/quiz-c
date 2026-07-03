# Problem 008: Strict Aliasing with char* Access

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `strict-aliasing`, `char-pointer`, `type-punning`

## Problem Statement

A programmer accesses an `int` through both `unsigned char*` and `short*` to inspect its bytes and reinterpret part of it. They believe both are safe because they're using smaller types to view a larger one.

```c
#include <stdio.h>

int main(void) {
    int x = 0x01020304;
    unsigned char *cp = (unsigned char *)&x;
    short *sp = (short *)&x;
    
    printf("byte 0: 0x%02x\n", cp[0]);
    printf("short 0: 0x%04x\n", (unsigned)sp[0]);
    return 0;
}
```

## Question

Which statement is correct about this program under C11 (assuming `sizeof(short) == 2`, little-endian)?

## Options

- A) Both accesses are well-defined; prints `byte 0: 0x04` and `short 0: 0x0304`
- B) Both accesses are well-defined; prints `byte 0: 0x01` and `short 0: 0x0102`
- C) The `unsigned char*` access is well-defined (prints `byte 0: 0x04`), but the `short*` access violates strict aliasing — undefined behavior
- D) Both accesses violate strict aliasing — undefined behavior
