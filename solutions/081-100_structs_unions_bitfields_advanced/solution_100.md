# Problem 100: The Ultimate C Quiz — Solution

## Answer

**Correct: A)**

Let's trace through the program step by step:

**Struct layout:** `struct Header` has `char tag` (1 byte) followed by `uint32_t length` (4 bytes, aligned to 4). So 3 bytes of padding are inserted after `tag`. `offsetof(struct Header, length) == 4`. `sizeof(struct Header) == 8` (4 + 4 = 8, already a multiple of 4).

**Union layout:** `union Packet` overlays `struct Header h` (8 bytes) and `char raw[12]` (12 bytes). The union's size is `max(8, 12) = 12`, with alignment `max(4, 1) = 4`. `sizeof(union Packet) == 12`.

**Assignments:** `pkt.h.tag = 'A'` writes `'A'` to `raw[0]`. `pkt.h.length = 1000` writes the value 1000 to the 4 bytes starting at offset 4 (i.e., `raw[4]` through `raw[7]` on little-endian).

**Pointer `p`:** `p = pkt.raw + offsetof(struct Header, length)` = `pkt.raw + 4`. This points to `pkt.raw[4]`, which is the same memory as `pkt.h.length`. This is valid because `pkt.raw` and `pkt.h` share storage in the union, and accessing via `char *` is always allowed (C11 §6.5p7 — character type exception).

**`val`:** `__builtin_memcpy(&val, p, sizeof(val))` copies 4 bytes from `p` (which points at the bytes of `pkt.h.length`) into `val`. Since `pkt.h.length` was set to 1000, `val == 1000`. Using `memcpy` avoids alignment issues and strict aliasing concerns — this is the standard-sanctioned way to type pun.

**`diff`:** `(char *)&pkt.h.length - pkt.raw` — both pointers point into the same `char raw[12]` array in the union (since the union's storage is shared). `&pkt.h.length` is at offset 4, `pkt.raw` is at offset 0. Cast to `char *`, the difference is `4`.

**`extracted`:** `pkt.raw[0]` reads the byte at offset 0, which is where `pkt.h.tag` was stored. Since `pkt.h.tag = 'A'`, this byte is `'A'`. The access via `char` is always valid per C11 §6.5p7.

Output: `1000 4 A`.

## Common LLM Mistakes

1. **Claiming strict aliasing violation (C):** LLMs may think reading `pkt.raw[0]` after writing `pkt.h.tag` violates strict aliasing. But `char` can alias anything (C11 §6.5p7). Furthermore, C11 allows type punning through unions. Reading `raw` after writing `h` is implementation-defined at worst.
2. **Computing diff as 1 instead of 4 (B):** LLMs may compute `offsetof(struct Header, length) == 1` by forgetting the padding between `char tag` and `uint32_t length`. The `uint32_t` requires 4-byte alignment, so 3 bytes of padding are inserted after `tag`.
3. **Claiming pointer subtraction is invalid (D):** The subtraction `(char *)&pkt.h.length - pkt.raw` is valid because both pointers point within the same object (the union's storage). The union occupies a contiguous region of memory, and `char *` pointer arithmetic within it is well-defined.

## Key Concepts

- `offsetof(struct Header, length)` accounts for padding — `char` followed by `uint32_t` has 3 bytes of padding, giving offset 4.
- `memcpy`-based type punning is the standard-sanctioned way to reinterpret bytes without violating strict aliasing.
- Accessing any object through `char *` is always valid per C11 §6.5p7 (the character type exception to strict aliasing).
- Union members share storage, so pointer arithmetic between them (via `char *`) is valid within the union's bounds.
