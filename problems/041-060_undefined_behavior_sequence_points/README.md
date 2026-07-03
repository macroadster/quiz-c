# Category 3: Undefined Behavior & Sequence Points

20 problems testing understanding of C's most treacherous terrain — undefined, unspecified, and implementation-defined behavior.

## Topics Covered

- **Sequence points & evaluation order** — pre/post increment, function arguments (041–044)
- **Strict aliasing violations** — type-punning through pointers (045–047)
- **Signed integer overflow** — why the compiler can optimize based on it (048–050)
- **Null pointer dereference edge cases** — comparison after deref (051–053)
- **Uninitialized variables** — indeterminate values, trap representations (054–056)
- **Infinite loops & side effects** — when the compiler can assume termination (057–058)
- **Shift operator pitfalls** — negative shifts, over-width shifts (059–060)