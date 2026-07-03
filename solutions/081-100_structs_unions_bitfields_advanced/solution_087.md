# Problem 087: Common Initial Sequence and Union Aliasing — Solution

## Answer

**Correct: C)**

The common initial sequence rule in C11 §6.5.2.3p6 states: "One special guarantee is made in order to simplify the use of unions: if a union contains several structures that share a common initial sequence, and if the union object currently contains one of these structures, it is permitted to inspect the common initial part of any of them *anywhere that a declaration of the completed type of the union is visible*."

The critical subtlety is the phrase "inspect the common initial part." This guarantee applies when you access the common initial sequence *through the union* — e.g., `a.c.type` and `a.d.type` can alias. However, in `print_type`, we take `&a.d` (a `struct Dog *`) and pass it to a function that accesses `dp->type`. Inside `print_type`, the access is through a `struct Dog *` pointer, not through the union. The function does not know it is dealing with a union member.

The C11 strict aliasing rule (§6.5p7) says an object shall only be accessed through an lvalue of compatible type (with some exceptions). The stored value was written as `struct Cat`, but is read through `struct Dog *`. The common initial sequence exception only applies to access *through the union itself*. Since `print_type` accesses via a `struct Dog *` pointer with no union in sight, this is a strict aliasing violation and therefore undefined behavior.

## Common LLM Mistakes

1. **Choosing A — thinking union visibility is sufficient:** LLMs often recite the common initial sequence rule but miss the critical detail that the guarantee applies to access *through the union type*, not through a pointer to one member. The union type being visible in `main` is necessary but not sufficient — the access in `print_type` goes through a bare `struct Dog *`.
2. **Choosing B — ignoring the visibility requirement entirely:** Some LLMs think the common initial sequence rule is unconditional. The standard specifically says "anywhere that a declaration of the completed type of the union is visible," and even then it applies to union member access.
3. **Choosing D — misunderstanding common initial sequence:** `struct Cat` and `struct Dog` share members `int type` and `int legs` as their first two members — these form a common initial sequence. The third member differing does not affect this. The common initial sequence is the longest prefix of layout-compatible members.

## Key Concepts

- The common initial sequence guarantee in C11 applies to inspection *through the union* — accessing `u.s1.member` when `u.s2` was last stored, where `member` is in the common initial sequence.
- Passing a pointer to a non-active union member to a function and accessing through that pointer is a strict aliasing violation (C11 §6.5p7), even if the accessed member is in the common initial sequence.
- The common initial sequence is the longest prefix of corresponding members that have compatible types and (for bit-fields) the same widths.
