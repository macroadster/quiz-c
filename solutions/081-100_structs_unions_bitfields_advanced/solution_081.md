# Problem 081: The Nested Alignment Trap — Solution

## Answer

**Correct: C)**

`struct Inner` contains `char a` (1 byte) followed by `double b` (8 bytes, aligned to 8). So `a` gets 7 bytes of padding after it, giving `sizeof(struct Inner) == 16`. The struct's alignment is 8 (driven by `double`).

For `struct Outer`: `char c` (1 byte) must be followed by `struct Inner d`, which requires 8-byte alignment (inherited from its `double` member). So 7 bytes of padding are inserted after `c`. Then `struct Inner d` occupies 16 bytes (at offset 8). Then `char e` at offset 24 (1 byte). The struct's overall alignment is 8 (from `Inner`), so the total must be a multiple of 8: 24 + 1 = 25, rounded up to 32. Thus `sizeof(struct Outer) == 32`.

## Common LLM Mistakes

1. **Forgetting nested struct alignment propagation:** LLMs often compute `struct Inner` correctly but forget that `struct Outer`'s alignment requirement inherits from the strictest member, which is `Inner`'s alignment of 8. This leads them to answer B (24) by not adding trailing padding after `e`.
2. **Computing Inner as 9 bytes:** Some LLMs forget padding entirely and compute `sizeof(struct Inner)` as `1 + 8 = 9`, leading to answer A.
3. **Ignoring trailing padding:** LLMs may compute the offset of the last member correctly but forget that the struct's total size must be a multiple of its alignment, omitting the trailing padding after `e`.

## Key Concepts

- A struct's alignment requirement equals the maximum alignment of all its members, including nested struct members.
- Padding is inserted *before* a member to satisfy its alignment and *after* the last member (trailing padding) to ensure the struct's size is a multiple of its alignment.
- Nested structs carry their alignment requirement into the enclosing struct — the inner struct is not "flattened."
