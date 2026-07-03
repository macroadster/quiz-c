# Problem 017: realloc Return Value and Original Pointer — Solution

## Answer

**Correct: D)**

If `realloc` fails and returns NULL, the assignment `buf = realloc(buf, 1024)` overwrites `buf` with NULL, losing the only reference to the originally allocated memory. This causes a memory leak.

The correct pattern is:

```c
char *tmp = realloc(buf, 1024);
if (tmp == NULL) {
    // handle error — buf still points to the original allocation
    free(buf);
    return 1;
}
buf = tmp;
```

By storing the `realloc` result in a temporary variable, the original pointer `buf` is preserved if `realloc` fails. The programmer can then free the original memory or continue using it.

In the given code, when `realloc` succeeds, the program works correctly — `realloc` preserves the contents of the original buffer (up to the minimum of old and new sizes, per C11 §7.22.3.5/2), so `printf` will print `"Hello"`. The bug only manifests when `realloc` fails.

The other options are incorrect: `realloc` does preserve contents (option C is wrong), and `strcpy` into `malloc`'d memory is fine as long as the buffer is large enough (option D is wrong — `malloc` returns uninitialized memory, but `strcpy` writes to it, which is valid).

## Common LLM Mistakes

1. **Thinking the code is correct (selecting A):** LLMs may see the NULL check and think the error handling is adequate. They miss that the original pointer is already lost by the time the check executes, because `buf` was overwritten by the assignment.
2. **Thinking realloc doesn't preserve contents (selecting B):** LLMs may confuse `realloc` with `malloc` + copy. C11 §7.22.3.5/2 explicitly states that `realloc` preserves the contents up to the minimum of old and new sizes.
3. **Claiming strcpy issue (selecting C):** LLMs may think `malloc` memory can't be written to with `strcpy`. `malloc` returns uninitialized but writable memory — `strcpy` into it is perfectly valid as long as the destination buffer is large enough.

## Key Concepts

- Always store `realloc`'s return value in a temporary variable before overwriting the original pointer
- If `realloc` fails, it returns NULL but does NOT free the original block (C11 §7.22.3.5/4)
- `realloc` preserves the contents of the original allocation up to the minimum of old and new sizes (C11 §7.22.3.5/2)
