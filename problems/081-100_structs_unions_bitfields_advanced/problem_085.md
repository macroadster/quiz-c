# Problem 085: Flexible Array Member Constraints

**Difficulty:** ⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `flexible array member`, `struct constraints`, `compilation error`

## Problem Statement

Flexible array members have strict placement and usage rules defined in C11 §6.7.2.1. Not all uses of a struct with a FAM are valid. Consider which of the following declarations and uses are constraint violations.

```c
#include <stdio.h>
#include <stdlib.h>

struct Flex {
    int count;
    int items[];
};

struct Wrapper {
    int id;
    struct Flex f;
};

int main(void) {
    struct Wrapper w;
    w.id = 1;
    w.f.count = 0;
    printf("%d %d\n", w.id, w.f.count);
    return 0;
}
```

## Question

What happens when you attempt to compile this program?

## Options

- A) It compiles and prints `1 0`
- B) Compilation error: a struct with a flexible array member cannot be a member of another struct
- C) It compiles but accessing `w.f.count` is undefined behavior
- D) Compilation error: `struct Flex` must be dynamically allocated
