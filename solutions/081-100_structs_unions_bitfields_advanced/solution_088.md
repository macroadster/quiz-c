# Problem 088: Union Size and Alignment with Mixed Members — Solution

## Answer

**Correct: C)**

**`union U`**: The union's size is at least as large as its largest member. The members are: `char bytes[5]` (5 bytes, alignment 1), `int n` (4 bytes, alignment 4), `double d` (8 bytes, alignment 8). The largest member is `double d` at 8 bytes, and the strictest alignment is 8. So `sizeof(union U) == 8`. The `char bytes[5]` is smaller than 8, so the union has 3 bytes of unused space when `bytes` is the active member.

**`struct S`**: `union U u` (8 bytes, alignment 8) followed by `char tag` (1 byte, alignment 1). The struct's alignment is 8 (from the union). After `u` (8 bytes) and `tag` (1 byte), total is 9 — must be rounded up to the next multiple of 8, which is 16. So `sizeof(struct S) == 16`.

Output: `8 16`.

## Common LLM Mistakes

1. **Computing union size as 5 (A):** LLMs sometimes pick the *first* member or the array member, forgetting that the union's size must accommodate the largest member (`double` at 8 bytes).
2. **Forgetting trailing padding in struct S (B):** After computing `sizeof(union U) == 8` correctly, LLMs may compute `8 + 1 = 9` and report 9 without rounding up to the struct's alignment of 8.
3. **Computing struct alignment from char (D):** Some LLMs forget that the union member carries an alignment of 8 into the struct, and instead use alignment 4 (from `int`), leading to `sizeof(struct S) == 12`.

## Key Concepts

- A union's size is at least as large as its largest member, with possible trailing padding to satisfy alignment (C11 §6.7.2.1p16).
- A union's alignment is the maximum alignment of all its members.
- When a union is embedded in a struct, its alignment requirement propagates, affecting the struct's trailing padding.
