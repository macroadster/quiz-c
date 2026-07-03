# Problem 084: Sizeof a Struct with a Flexible Array Member — Solution

## Answer

**Correct: B)**

**`struct A`** (standard FAM): `int n` (4 bytes) followed by `double data[]`. The FAM itself contributes 0 bytes to `sizeof`, but the struct must be padded to satisfy `double`'s alignment requirement of 8. So `sizeof(struct A) == 8` (4 bytes for `n` + 4 bytes padding). The FAM is not included per C11 §6.7.2.1p18: "the size of the structure shall be equal to the offset of the last element of an otherwise identical structure that replaces the flexible array member with no such member," with possible extra padding.

**`struct B`** (GCC zero-length array extension): `data[0]` is a GCC extension that behaves similarly to a FAM. GCC treats `sizeof(struct B)` the same way — `data[0]` contributes 0 bytes, but padding for alignment brings it to 8.

**`struct C`**: `int n` (4 bytes) + 4 bytes padding + `double data[1]` (8 bytes) = 16.

Output: `8 8 16`.

## Common LLM Mistakes

1. **Computing sizeof(struct A) as 4:** LLMs forget that even though the FAM contributes 0 to the size, padding must still be added to satisfy the alignment of `double`. The offset where the FAM *would* start must be properly aligned.
2. **Thinking struct B differs from struct A:** The GCC zero-length array extension produces the same layout as a standard FAM in practice. LLMs sometimes compute `sizeof(struct B)` as 4, treating `[0]` as literally zero-size without padding.
3. **Computing sizeof(struct C) as 12:** LLMs forget that `double data[1]` requires 8-byte alignment, so 4 bytes of padding must be inserted between `n` and `data`.

## Key Concepts

- A FAM (`type member[]`) does not count toward `sizeof` the containing struct, but padding to align the FAM's offset is included (C11 §6.7.2.1p18).
- GCC's zero-length array (`type member[0]`) is a non-standard extension that behaves similarly to a FAM for layout purposes.
- A fixed-size array member (`type member[1]`) is a full member and contributes its full size, including alignment padding before it.
