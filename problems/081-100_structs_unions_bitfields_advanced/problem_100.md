# Problem 100: The Ultimate C Quiz

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Structs, Unions, Bit-fields & Advanced Features
**Tags:** `struct layout`, `pointer arithmetic`, `undefined behavior`, `type conversion`, `union`

## Problem Statement

This final problem combines struct layout, pointer arithmetic, union type punning, integer promotion, and potential undefined behavior into a single tricky program. Every line matters. Trace carefully.

```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

struct Header {
    char tag;
    uint32_t length;
};

union Packet {
    struct Header h;
    char raw[12];
};

int main(void) {
    union Packet pkt;
    pkt.h.tag = 'A';
    pkt.h.length = 1000;

    // Pointer to the byte right after 'tag' in memory
    char *p = pkt.raw + offsetof(struct Header, length);

    // Interpret those bytes as a uint32_t
    uint32_t val;
    __builtin_memcpy(&val, p, sizeof(val));

    // Compute address difference
    ptrdiff_t diff = (char *)&pkt.h.length - pkt.raw;

    // Bit manipulation: extract 'tag' via union
    unsigned char extracted = pkt.raw[0];

    printf("%u %td %c\n", val, diff, extracted);
    return 0;
}
```

## Question

What is the output? (Assume typical x86-64: `sizeof(uint32_t) == 4`, `sizeof(char) == 1`, little-endian, `alignof(uint32_t) == 4`, and `offsetof(struct Header, length) == 4`.)

## Options

- A) `1000 4 A`
- B) `1000 1 A`
- C) Undefined behavior: reading union member `raw` after writing to `h` violates strict aliasing
- D) Undefined behavior: pointer arithmetic between different members of a union is not permitted
