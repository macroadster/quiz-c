# Problem 037: Implicit Truncation in Assignment — Solution

## Answer

**Correct: B)**

Let's trace each assignment:

- `a = 0xDEADBEEF` (unsigned int, value 3735928559)
- `b = a`: `unsigned short` gets the low 16 bits of `a`. `0xDEADBEEF & 0xFFFF = 0xBEEF`. So `b = 0xBEEF`.
- `c = a`: `unsigned char` gets the low 8 bits of `a`. `0xDEADBEEF & 0xFF = 0xEF`. So `c = 0xEF`.
- `d = 0xFF`: `signed char` with the bit pattern `0xFF`. Since `char` is signed (as stated), and 0xFF (255) is outside the range of `signed char` (-128 to 127), the conversion is implementation-defined (C11 §6.3.1.3¶3). On two's complement systems (which is assumed), this typically produces -1.

The `printf` format:
- `%04X` prints `b` (promoted to `int`, value 0xBEEF) as uppercase hex with at least 4 digits: `BEEF`
- `%02X` prints `c` (promoted to `int`, value 0xEF) as uppercase hex with at least 2 digits: `EF`
- `%d` prints `d` (promoted to `int`, value -1) as signed decimal: `-1`

Output: `BEEF EF -1`

## Common LLM Mistakes

1. **Getting the signed char value wrong:** LLMs may think `signed char d = 0xFF` stores 255, but 255 is outside the range of `signed char`, so on a two's complement system it becomes -1.
2. **Truncating from the wrong end:** Some LLMs may think truncation takes the high bytes instead of the low bytes.
3. **Forgetting integer promotion in printf:** `unsigned short` and `unsigned char` are promoted to `int` when passed to `printf`, which could affect the hex representation if handled incorrectly.

## Key Concepts

- Narrowing conversion to unsigned types takes the value modulo 2^N where N is the bit width of the target type (effectively keeping low-order bits)
- Assigning an out-of-range value to a signed type is implementation-defined (C11 §6.3.1.3¶3); on two's complement systems, `signed char d = 0xFF` typically yields -1
- Integer promotion applies to `char` and `short` arguments in variadic functions like `printf`
