# Problem 082: Padding in the Presence of Arrays — Solution

## Answer

**Correct: C)**

Layout of `struct S`:
- `int a` at offset 0, size 4.
- `char b[3]` at offset 4, size 3. Array of `char` has alignment 1, so no padding needed before it.
- `int c` at offset 8 (offset 7 would violate `int`'s 4-byte alignment, so 1 byte of padding is inserted after `b`), size 4.
- `char d` at offset 12, size 1.
- Trailing padding: the struct's alignment is 4 (from `int`), so total size must be a multiple of 4. Offset 12 + 1 = 13, rounded up to 16.

Total: `sizeof(struct S) == 16`.

## Common LLM Mistakes

1. **Treating `char[3]` as having alignment 4:** LLMs sometimes think an array of 3 chars is padded to 4 bytes on its own. Arrays have the alignment of their element type — `char` has alignment 1 — so `char[3]` can start at any offset with no padding before it.
2. **Forgetting padding between `b` and `c`:** After `b[3]` ending at offset 7, the next `int` must start at offset 8 (multiple of 4). LLMs that miss this get 12 (answer A).
3. **Ignoring trailing padding after `d`:** The struct must be a multiple of 4 bytes. Without trailing padding, the total would be 13, which is not valid. LLMs may answer 15 (B) by getting the internal padding wrong.

## Key Concepts

- Array members have the alignment of their element type, not of the array as a whole.
- Padding is inserted between members to satisfy the *next* member's alignment requirement.
- Trailing padding ensures the struct's size is a multiple of its strictest member's alignment, so arrays of the struct work correctly.
