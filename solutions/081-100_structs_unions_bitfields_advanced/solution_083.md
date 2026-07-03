# Problem 083: Zero-Width Bit-field and Struct Layout — Solution

## Answer

**Correct: B)**

In `struct X`, `unsigned int a : 5` occupies 5 bits of the first `unsigned int` storage unit (4 bytes). Then `unsigned int : 0` — a zero-width unnamed bit-field — forces the next bit-field to start at the beginning of the *next* storage unit boundary for its declared type (`unsigned int`). So `unsigned int b : 3` starts in a new 4-byte storage unit. Total: 2 × 4 = 8 bytes.

In `struct Y`, `unsigned int a : 5` and `unsigned int b : 3` total 8 bits, which fit within a single `unsigned int` storage unit (32 bits). Total: 4 bytes.

Output: `8 4`.

## Common LLM Mistakes

1. **Misunderstanding zero-width bit-fields:** LLMs often think `: 0` means "no padding" or "zero bytes" rather than "force alignment to next unit boundary." This leads them to answer A (4 4).
2. **Thinking both structs have the same layout:** Since `a` and `b` have the same types and combined width ≤ 32, LLMs may assume they always pack together, ignoring the effect of the zero-width bit-field.
3. **Confusing bit-field storage with byte-level alignment:** The zero-width bit-field does not insert padding in the traditional sense — it forces the boundary of the declared type's storage unit, which is a distinct mechanism from struct member alignment.

## Key Concepts

- A zero-width bit-field (`: 0`) forces the next bit-field to begin at the start of the next allocation unit boundary for its declared type (C11 §6.7.2.1p12).
- Adjacent bit-fields of the same type are packed into the same storage unit if they fit; a zero-width bit-field breaks this packing.
- The size of a struct with bit-fields depends on the number of storage units used, including any forced boundaries.
