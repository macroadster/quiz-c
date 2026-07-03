# Problem 017: realloc Return Value and Original Pointer

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `realloc`, `memory-leak`, `dangling-pointer`

## Problem Statement

A programmer uses `realloc` to grow a buffer but makes a common mistake in how they handle the return value.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char *buf = malloc(16);
    strcpy(buf, "Hello");
    
    buf = realloc(buf, 1024);
    
    if (buf == NULL) {
        printf("realloc failed\n");
        return 1;
    }
    
    printf("%s\n", buf);
    free(buf);
    return 0;
}
```

## Question

What is wrong with this code?

## Options

- A) Nothing — the code correctly uses `realloc` and handles the failure case
- B) `realloc` does not preserve the contents of the original buffer, so `printf` could print garbage
- C) `strcpy` into a `malloc`'d buffer is undefined behavior because `malloc` doesn't zero-initialize
- D) If `realloc` fails and returns NULL, the assignment `buf = realloc(buf, 1024)` loses the original pointer, causing a memory leak
