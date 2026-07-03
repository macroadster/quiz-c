# Problem 063: Stringification and Macro Expansion Order — Solution

## Answer

**Correct: A)**

The `#` (stringification) operator prevents macro expansion of its operand. This is specified in C11 §6.10.3.2¶2: "Each `#` preprocessing token in the replacement list for a function-like macro shall be followed by a parameter as the next preprocessing token in the replacement list." The parameter is stringified *without* first being macro-expanded.

- `STR(FOO)`: The `#` operator stringifies `FOO` directly, producing `"FOO"`. Output: `FOO`.
- `XSTR(FOO)`: The argument `FOO` is expanded to `42` first (because `XSTR` does not use `#` directly), then `STR(42)` is called, producing `"42"`. Output: `42`.
- `STR(BAR)`: The `#` operator stringifies `BAR` directly, producing `"BAR"`. Output: `BAR`.
- `XSTR(BAR)`: The argument `BAR` is expanded first. `BAR` → `FOO` → `42`. Then `STR(42)` is called, producing `"42"`. Output: `42`.

The output is `FOO`, `42`, `BAR`, `42` — which is option A.

## Common LLM Mistakes

1. **Assuming `#` expands macros first:** LLMs often think `STR(FOO)` would produce `"42"` because `FOO` is defined as `42`, but stringification prevents expansion of the operand.
2. **Forgetting chained macro expansion in XSTR:** Some LLMs incorrectly think `XSTR(BAR)` produces `"FOO"` because BAR is defined as FOO, missing that full recursive macro expansion happens before `STR` is invoked, so `BAR` → `FOO` → `42`.
3. **Not understanding the STR/XSTR idiom:** The two-level macro pattern (XSTR wrapping STR) is the standard idiom for stringifying a macro's *value*; LLMs sometimes confuse which level does the stringification and which does the expansion.

## Key Concepts

- The `#` operator stringifies its operand *without* macro expansion (C11 §6.10.3.2)
- Macro arguments are fully expanded before substitution into the replacement list, *unless* the parameter is an operand of `#` or `##`
- The STR/XSTR two-level macro idiom is the standard way to stringify a macro's expanded value
