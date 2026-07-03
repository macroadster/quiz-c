# Problem 096: Compound Literals are Lvalues — Solution

## Answer

**Correct: C)**

In C11, compound literals are lvalues (C11 §6.5.2.5p4: "the value of the compound literal is that of an unnamed object initialized by the initializer list"). As lvalues, they are addressable (you can apply `&` to them) and modifiable (unless `const`-qualified).

The call `swap(&(struct Pair){3, 7})` takes the address of a compound literal and passes it to `swap`, which modifies the anonymous object in-place. This is valid — the compound literal is a non-const automatic object with lifetime extending to the end of `main`'s body (since it appears directly in `main`'s block).

`struct Pair *p = &(struct Pair){10, 20}` creates another compound literal (a separate anonymous object) and stores its address. `p->a = 99` modifies this object. Then `printf` prints `99 20`.

Both compound literals have automatic storage duration associated with `main`'s block, so they are live throughout `main`.

## Common LLM Mistakes

1. **Thinking compound literals are rvalues (D):** This is the C++ mental model. In C11, compound literals are explicitly lvalues. LLMs trained on mixed C/C++ content often incorrectly apply C++ semantics.
2. **Thinking you can't take the address of a compound literal (A):** Since compound literals are lvalues in C, `&(struct Pair){3, 7}` is perfectly valid. LLMs may confuse this with taking the address of a temporary (which is invalid in C++).
3. **Thinking compound literals are const (B):** Unless explicitly `const`-qualified (e.g., `(const struct Pair){3, 7}`), compound literals are modifiable. LLMs sometimes assume anonymous objects are implicitly read-only.

## Key Concepts

- Compound literals in C are lvalues — they designate objects that can be modified and whose address can be taken (C11 §6.5.2.5p4).
- The lifetime of a compound literal inside a function is the enclosing block's scope (automatic storage duration).
- To make a compound literal read-only, it must be explicitly `const`-qualified: `(const struct Pair){3, 7}`.
