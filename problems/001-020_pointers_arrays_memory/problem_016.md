# Problem 016: malloc(0) and realloc Semantics

**Difficulty:** ⭐⭐⭐⭐
**Category:** Pointers, Arrays & Memory
**Tags:** `malloc`, `realloc`, `implementation-defined`

## Problem Statement

A programmer explores edge cases of `malloc` and `realloc`, including zero-size allocations and realloc with a NULL pointer.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *p = malloc(0);
    
    // realloc with NULL acts like malloc
    int *q = realloc(NULL, sizeof(int));
    *q = 42;
    
    // realloc to 0 — what does this do?
    int *r = realloc(q, 0);
    
    printf("p=%s q_val=%d r=%s\n",
           p ? "non-null" : "null",
           42,  // saved value, not *q which may be freed
           r ? "non-null" : "null");
    
    free(p);
    return 0;
}
```

## Question

Which statement is correct about this program under C11?

## Options

- A) `malloc(0)` must return NULL; `realloc(q, 0)` frees `q` and returns NULL
- B) `malloc(0)` is undefined behavior; you must not request zero bytes
- C) `malloc(0)` returns either NULL or a unique pointer (implementation-defined); `realloc(q, 0)` is implementation-defined — it may or may not free the old object
- D) `malloc(0)` returns a unique non-null pointer; `realloc(q, 0)` is equivalent to `free(q)` and always returns NULL
