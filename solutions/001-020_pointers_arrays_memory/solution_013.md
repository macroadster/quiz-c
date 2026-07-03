# Problem 013: Function Pointer Declaration and Calling — Solution

## Answer

**Correct: A)**

The program prints `25 25 25`. All three calls are valid and produce the same result.

In C, a function designator (a function name or a dereferenced function pointer) is automatically converted to a pointer to the function in most expression contexts (C11 §6.3.2.1/4). This leads to the following equivalences:

1. `fp1 = square`: `square` is a function designator, which decays to `&square` (a pointer to the function). Valid assignment.

2. `fp2 = &square`: Explicitly taking the address of the function. Produces the same value as `square` alone.

3. `fp1(5)`: Calling through a function pointer. The `()` operator on a function pointer calls the function. Result: `25`.

4. `(*fp2)(5)`: Dereferencing `fp2` gives the function designator, which immediately decays back to a function pointer for the call. Result: `25`.

5. `(***fp1)(5)`: Each `*` dereferences the function pointer to get the function designator, which immediately decays back to a function pointer. This can be repeated any number of times. `*fp1` → function designator → decays to function pointer → `**fp1` → function designator → decays to function pointer → `***fp1` → function designator → decays to function pointer → called with `(5)`. Result: `25`.

## Common LLM Mistakes

1. **Thinking triple dereference is invalid (selecting B or D):** LLMs often believe you can only dereference a function pointer once. Due to the automatic function-to-pointer decay rule (C11 §6.3.2.1/4), you can dereference a function pointer any number of times — each dereference produces a function designator that immediately decays back.
2. **Thinking triple dereference accesses invalid memory (selecting C):** LLMs may treat function pointer dereference like data pointer dereference, assuming `***fp1` follows three levels of indirection through memory. It doesn't — each `*` just toggles between function designator and function pointer.
3. **Confusing function designators with the function's code in memory:** The `*` operator on a function pointer doesn't "read memory at the function's address" — it produces a function designator, which is an abstract language construct.

## Key Concepts

- Function designators automatically decay to function pointers in most contexts (C11 §6.3.2.1/4)
- `*function_pointer` yields a function designator, which decays right back to a pointer — so `*`, `**`, `***`, etc. are all equivalent
- `f`, `&f`, `*f`, `**f` are all equivalent ways to get a function pointer when `f` is a function designator
