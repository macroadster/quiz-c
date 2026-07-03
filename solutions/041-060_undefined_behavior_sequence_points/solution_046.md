# Problem 046: Union Type-Punning in C11 — Solution

## Answer

**Correct: B)**

Union type-punning is well-defined in C11. C11 §6.5.2.3p3 (footnote 95) explicitly states: "If the member used to read the contents of a union object is not the same as the member last used to store a value in the object, the appropriate part of the object representation of the value is reinterpreted as an object representation in the new type as described in 6.2.6 (a process sometimes called 'type punning')." This means writing to `fb.f` and then reading `fb.u` is well-defined and reinterprets the stored bytes as a `uint32_t`.

Given IEEE 754 single-precision floating-point representation and `sizeof(float) == sizeof(uint32_t) == 4`, the value `1.0f` has the bit pattern `0x3F800000` (sign=0, exponent=127 biased=0x7F, mantissa=0). The program prints `0x3F800000`.

This is notably different from C++, where reading an inactive union member is undefined behavior. This is one of the few areas where C is more permissive than C++.

## Common LLM Mistakes

1. **Applying C++ rules to C:** In C++, reading an inactive union member is UB. LLMs trained on mixed C/C++ content often apply the C++ rule to C code, choosing option A. C11 explicitly permits this.
2. **Calling it implementation-defined:** While the specific byte interpretation depends on the floating-point representation, the *act* of type-punning through a union is well-defined by C11, not implementation-defined. Given IEEE 754, the output is deterministic.
3. **Confusing "implementation-defined" with "well-defined with assumptions":** The problem states IEEE 754 and matching sizes, which makes the output fully determined. The standard permits the type-pun; the IEEE 754 assumption fixes the output.

## Key Concepts

- Union type-punning is explicitly well-defined in C11 (§6.5.2.3p3, footnote 95)
- C++ does NOT permit union type-punning; the rules differ between the two languages
- The reinterpretation reads the object representation of the stored value as the new type
- IEEE 754 single-precision representation of 1.0f is `0x3F800000`
