# Problem 072: Include Guard vs #pragma once and Macro State — Solution

## Answer

**Correct: B)**

To determine the output, trace the preprocessor state as it processes `main.c`:

1. **`#define COUNT 0`** — `COUNT` is now defined as `0`.

2. **First `#include "counter.h"`** — `COUNTER_H` is not defined, so the `#ifndef` guard passes:
   - `#define COUNTER_H` — `COUNTER_H` is now defined.
   - `#ifdef COUNT` — `COUNT` *is* defined (as `0` from step 1), so the `#ifdef` is true.
   - `#undef COUNT` — `COUNT` is now undefined.
   - `#define COUNT 1` — `COUNT` is now defined as `1`.
   - `#endif` — end of include guard.

3. **Second `#include "counter.h"`** — `COUNTER_H` *is* defined (from step 2), so the `#ifndef` guard fails. The entire body of `counter.h` is skipped. `COUNT` remains `1`.

4. **`printf("%d\n", COUNT)`** — `COUNT` is `1`. Output: **1**.

The critical insight is that the include guard (`#ifndef COUNTER_H`) causes the second inclusion to be entirely skipped, so the `#undef`/`#define` sequence inside the header is not executed a second time. If there were no include guard, the second inclusion would be processed identically to the first (but `COUNT` would still end up as `1` since it would just re-do the same `#undef`/`#define`).

## Common LLM Mistakes

1. **Thinking the include guard prevents the FIRST inclusion:** The include guard only activates on the second and subsequent inclusions. On the first inclusion, `COUNTER_H` is not yet defined, so the guard passes and the body is processed.
2. **Forgetting that the pre-existing `COUNT` is visible inside the header:** When `counter.h` is included, the `#ifdef COUNT` test sees the `COUNT` defined in `main.c` (as 0), so the `#undef`/`#define` sequence executes.
3. **Thinking `COUNT` is 0 because main.c defined it last:** The `#define COUNT 0` in `main.c` is processed *before* the first `#include "counter.h"`. Inside the header, `COUNT` is `#undef`'d and redefined as `1`. After the header, `COUNT` is `1`.

## Key Concepts

- Include guards prevent multiple processing of a header's body — `#ifndef X / #define X / ... / #endif` causes the body to be skipped on second inclusion
- Macros defined before a `#include` directive are visible inside the included header
- `#undef` removes a macro definition regardless of where or how it was defined — it operates on the global preprocessor state
