# 🔧 100 Difficult C Problems for LLMs

A curated collection of **100 challenging C problems** designed to test and benchmark Large Language Models on deep C knowledge. Each problem targets subtle language semantics, tricky edge cases, and advanced features that require genuine understanding — not pattern matching.

## 🎯 Purpose

These problems are specifically designed to:
- **Benchmark LLM C competency** beyond surface-level syntax
- **Expose common LLM failure modes** (wrong integer promotion, incorrect UB reasoning, misunderstood sequence points, etc.)
- **Test deep understanding** of pointers, type conversions, undefined behavior, the preprocessor, and aggregate types
- **Provide a standardized evaluation set** for comparing models

## 📊 Difficulty Ratings

| Rating | Description |
|--------|-------------|
| ⭐⭐⭐ | Hard — requires solid intermediate C knowledge |
| ⭐⭐⭐⭐ | Very Hard — requires advanced understanding of C semantics |
| ⭐⭐⭐⭐⭐ | Expert — requires deep standard/compiler internals knowledge |

## 📂 Categories

| # | Category | Problems | Focus Areas |
|---|----------|----------|-------------|
| 1 | [Pointers, Arrays & Memory](problems/001-020_pointers_arrays_memory/) | 001–020 | Pointer arithmetic, array decay, strict aliasing, function pointers, malloc |
| 2 | [Types, Conversions & Integer Semantics](problems/021-040_types_conversions_integers/) | 021–040 | Integer promotion, signed/unsigned, overflow, float edge cases, const, _Generic |
| 3 | [Undefined Behavior & Sequence Points](problems/041-060_undefined_behavior_sequence_points/) | 041–060 | Sequence points, strict aliasing, signed overflow, null pointers, uninitialized vars |
| 4 | [Preprocessor, Linkage & Compilation Model](problems/061-080_preprocessor_linkage_compilation/) | 061–080 | Macro pitfalls, token pasting, linkage rules, translation phases, inline |
| 5 | [Structs, Unions, Bit-fields & Advanced Features](problems/081-100_structs_unions_bitfields_advanced/) | 081–100 | Struct padding, flexible arrays, unions, bit-fields, compound literals, VLAs |

## 📁 Repository Structure

Problems and solutions are kept in **separate parallel directories** so you can present problems to an LLM without leaking answers:

```
quiz-c/
├── problems/                                        # Questions only (no answers)
│   ├── 001-020_pointers_arrays_memory/
│   │   ├── problem_001.md  …  problem_020.md
│   ├── 021-040_types_conversions_integers/
│   ├── 041-060_undefined_behavior_sequence_points/
│   ├── 061-080_preprocessor_linkage_compilation/
│   └── 081-100_structs_unions_bitfields_advanced/
│
└── solutions/                                       # Answers + explanations
    ├── 001-020_pointers_arrays_memory/
    │   ├── solution_001.md  …  solution_020.md
    ├── 021-040_types_conversions_integers/
    ├── 041-060_undefined_behavior_sequence_points/
    ├── 061-080_preprocessor_linkage_compilation/
    └── 081-100_structs_unions_bitfields_advanced/
```

## 📋 File Format

**Problem files** (`problems/*/problem_NNN.md`):
```
# Problem NNN: Title
**Difficulty / Category / Tags**
## Problem Statement  (code snippet)
## Question
## Options  (A–D, multiple choice)
```

**Solution files** (`solutions/*/solution_NNN.md`):
```
# Problem NNN: Title — Solution
## Answer  (correct option + detailed explanation)
## Common LLM Mistakes  (known failure modes)
## Key Concepts  (C concepts tested)
```

## 🚀 Quick Start

Browse the [problem index](#problem-index) below, or dive into a category folder. Solutions are in the matching `solutions/` subdirectory.

---

## Problem Index

<!-- INDEX_START -->

### Category 1: Pointers, Arrays & Memory (001–020)

| # | Problem | Difficulty |
|---|---------|------------|
| 001 | [Pointer Arithmetic Through char* Cast](problems/001-020_pointers_arrays_memory/problem_001.md) | ⭐⭐⭐⭐ |
| 002 | [One-Past-the-End Pointer Subtraction](problems/001-020_pointers_arrays_memory/problem_002.md) | ⭐⭐⭐⭐ |
| 003 | [Pointer Arithmetic Past Array Bounds](problems/001-020_pointers_arrays_memory/problem_003.md) | ⭐⭐⭐⭐⭐ |
| 004 | [sizeof on Array Parameters](problems/001-020_pointers_arrays_memory/problem_004.md) | ⭐⭐⭐⭐ |
| 005 | [Array Decay in sizeof vs Ternary](problems/001-020_pointers_arrays_memory/problem_005.md) | ⭐⭐⭐⭐⭐ |
| 006 | [sizeof Applied to Dereferenced Pointer to Array](problems/001-020_pointers_arrays_memory/problem_006.md) | ⭐⭐⭐⭐ |
| 007 | [Strict Aliasing via Union Type-Punning](problems/001-020_pointers_arrays_memory/problem_007.md) | ⭐⭐⭐⭐⭐ |
| 008 | [Strict Aliasing with char* Access](problems/001-020_pointers_arrays_memory/problem_008.md) | ⭐⭐⭐⭐ |
| 009 | [restrict Qualifier Semantics](problems/001-020_pointers_arrays_memory/problem_009.md) | ⭐⭐⭐⭐⭐ |
| 010 | [Null Pointer Comparison Across Types](problems/001-020_pointers_arrays_memory/problem_010.md) | ⭐⭐⭐⭐ |
| 011 | [Pointer Comparison After free()](problems/001-020_pointers_arrays_memory/problem_011.md) | ⭐⭐⭐⭐⭐ |
| 012 | [Address of Stack Variable After Scope Exit](problems/001-020_pointers_arrays_memory/problem_012.md) | ⭐⭐⭐⭐ |
| 013 | [Function Pointer Declaration and Calling](problems/001-020_pointers_arrays_memory/problem_013.md) | ⭐⭐⭐⭐ |
| 014 | [Casting Between Function Pointer Types](problems/001-020_pointers_arrays_memory/problem_014.md) | ⭐⭐⭐⭐⭐ |
| 015 | [Array of Function Pointers and sizeof](problems/001-020_pointers_arrays_memory/problem_015.md) | ⭐⭐⭐⭐ |
| 016 | [malloc(0) and realloc Semantics](problems/001-020_pointers_arrays_memory/problem_016.md) | ⭐⭐⭐⭐ |
| 017 | [realloc Return Value and Original Pointer](problems/001-020_pointers_arrays_memory/problem_017.md) | ⭐⭐⭐⭐ |
| 018 | [Alignment Requirements and malloc](problems/001-020_pointers_arrays_memory/problem_018.md) | ⭐⭐⭐⭐⭐ |
| 019 | [Pointer to Array vs Array of Pointers](problems/001-020_pointers_arrays_memory/problem_019.md) | ⭐⭐⭐⭐ |
| 020 | [volatile and Compiler Optimization](problems/001-020_pointers_arrays_memory/problem_020.md) | ⭐⭐⭐⭐⭐ |

### Category 2: Types, Conversions & Integer Semantics (021–040)

| # | Problem | Difficulty |
|---|---------|------------|
| 021 | [The Unsigned Short Multiplication Trap](problems/021-040_types_conversions_integers/problem_021.md) | ⭐⭐⭐⭐ |
| 022 | [Char Arithmetic and Promotion](problems/021-040_types_conversions_integers/problem_022.md) | ⭐⭐⭐⭐ |
| 023 | [Usual Arithmetic Conversions With Mixed Signs](problems/021-040_types_conversions_integers/problem_023.md) | ⭐⭐⭐⭐⭐ |
| 024 | [Bitwise NOT on Unsigned Char](problems/021-040_types_conversions_integers/problem_024.md) | ⭐⭐⭐⭐ |
| 025 | [The Classic Signed-Unsigned Comparison](problems/021-040_types_conversions_integers/problem_025.md) | ⭐⭐⭐ |
| 026 | [Unsigned Subtraction in a Loop Guard](problems/021-040_types_conversions_integers/problem_026.md) | ⭐⭐⭐⭐ |
| 027 | [Signed-Unsigned Conversion Across Widths](problems/021-040_types_conversions_integers/problem_027.md) | ⭐⭐⭐⭐⭐ |
| 028 | [INT_MIN Negation](problems/021-040_types_conversions_integers/problem_028.md) | ⭐⭐⭐⭐ |
| 029 | [Unsigned Overflow Semantics](problems/021-040_types_conversions_integers/problem_029.md) | ⭐⭐⭐⭐ |
| 030 | [Signed Overflow in Shift Expression](problems/021-040_types_conversions_integers/problem_030.md) | ⭐⭐⭐⭐⭐ |
| 031 | [Floating-Point Precision and Equality](problems/021-040_types_conversions_integers/problem_031.md) | ⭐⭐⭐⭐ |
| 032 | [NaN Comparisons](problems/021-040_types_conversions_integers/problem_032.md) | ⭐⭐⭐⭐ |
| 033 | [Float-to-Int Conversion Overflow](problems/021-040_types_conversions_integers/problem_033.md) | ⭐⭐⭐⭐⭐ |
| 034 | [Const Pointer Permutations](problems/021-040_types_conversions_integers/problem_034.md) | ⭐⭐⭐⭐ |
| 035 | [Discarding Const Through Pointer Chains](problems/021-040_types_conversions_integers/problem_035.md) | ⭐⭐⭐⭐⭐ |
| 036 | [Const-Qualified Array Parameter](problems/021-040_types_conversions_integers/problem_036.md) | ⭐⭐⭐⭐ |
| 037 | [Implicit Truncation in Assignment](problems/021-040_types_conversions_integers/problem_037.md) | ⭐⭐⭐⭐ |
| 038 | [Boolean Conversion Subtleties](problems/021-040_types_conversions_integers/problem_038.md) | ⭐⭐⭐⭐ |
| 039 | [Ternary Operator Type Conversion](problems/021-040_types_conversions_integers/problem_039.md) | ⭐⭐⭐⭐⭐ |
| 040 | [_Generic Type Dispatch](problems/021-040_types_conversions_integers/problem_040.md) | ⭐⭐⭐⭐⭐ |

### Category 3: Undefined Behavior & Sequence Points (041–060)

| # | Problem | Difficulty |
|---|---------|------------|
| 041 | [Array Subscript with Post-Increment](problems/041-060_undefined_behavior_sequence_points/problem_041.md) | ⭐⭐⭐⭐ |
| 042 | [Function Argument Evaluation Order](problems/041-060_undefined_behavior_sequence_points/problem_042.md) | ⭐⭐⭐⭐ |
| 043 | [Chained Pre-Increment in Compound Expression](problems/041-060_undefined_behavior_sequence_points/problem_043.md) | ⭐⭐⭐⭐⭐ |
| 044 | [Comma Operator vs. Function Argument Comma](problems/041-060_undefined_behavior_sequence_points/problem_044.md) | ⭐⭐⭐⭐ |
| 045 | [Type-Punning Through Pointer Cast](problems/041-060_undefined_behavior_sequence_points/problem_045.md) | ⭐⭐⭐⭐⭐ |
| 046 | [Union Type-Punning in C11](problems/041-060_undefined_behavior_sequence_points/problem_046.md) | ⭐⭐⭐⭐⭐ |
| 047 | [Character Pointer Aliasing Exception](problems/041-060_undefined_behavior_sequence_points/problem_047.md) | ⭐⭐⭐⭐ |
| 048 | [Signed Overflow in Loop Bound Optimization](problems/041-060_undefined_behavior_sequence_points/problem_048.md) | ⭐⭐⭐⭐⭐ |
| 049 | [Signed vs Unsigned Negation](problems/041-060_undefined_behavior_sequence_points/problem_049.md) | ⭐⭐⭐⭐ |
| 050 | [Integer Promotion and Unsigned Arithmetic Surprise](problems/041-060_undefined_behavior_sequence_points/problem_050.md) | ⭐⭐⭐⭐⭐ |
| 051 | [Null Check After Dereference](problems/041-060_undefined_behavior_sequence_points/problem_051.md) | ⭐⭐⭐⭐⭐ |
| 052 | [Offsetof-Style Null Pointer Arithmetic](problems/041-060_undefined_behavior_sequence_points/problem_052.md) | ⭐⭐⭐⭐ |
| 053 | [Comparing Null Pointer to Zero-Address Object](problems/041-060_undefined_behavior_sequence_points/problem_053.md) | ⭐⭐⭐⭐ |
| 054 | [Uninitialized Variable as Its Own Initializer](problems/041-060_undefined_behavior_sequence_points/problem_054.md) | ⭐⭐⭐⭐⭐ |
| 055 | [Uninitialized Unsigned Char](problems/041-060_undefined_behavior_sequence_points/problem_055.md) | ⭐⭐⭐⭐⭐ |
| 056 | [Uninitialized Variable Used Twice](problems/041-060_undefined_behavior_sequence_points/problem_056.md) | ⭐⭐⭐⭐ |
| 057 | [Infinite Loop Without Side Effects](problems/041-060_undefined_behavior_sequence_points/problem_057.md) | ⭐⭐⭐⭐ |
| 058 | [Constant-Expression Infinite Loop](problems/041-060_undefined_behavior_sequence_points/problem_058.md) | ⭐⭐⭐⭐⭐ |
| 059 | [Left Shift of Signed Integer](problems/041-060_undefined_behavior_sequence_points/problem_059.md) | ⭐⭐⭐⭐ |
| 060 | [Right Shift of Negative Value and Over-Width Shift](problems/041-060_undefined_behavior_sequence_points/problem_060.md) | ⭐⭐⭐⭐ |

### Category 4: Preprocessor, Linkage & Compilation Model (061–080)

| # | Problem | Difficulty |
|---|---------|------------|
| 061 | [Macro Operator Precedence Trap](problems/061-080_preprocessor_linkage_compilation/problem_061.md) | ⭐⭐⭐⭐ |
| 062 | [Macro Double Evaluation Side Effects](problems/061-080_preprocessor_linkage_compilation/problem_062.md) | ⭐⭐⭐⭐ |
| 063 | [Stringification and Macro Expansion Order](problems/061-080_preprocessor_linkage_compilation/problem_063.md) | ⭐⭐⭐⭐⭐ |
| 064 | [Recursive Macro Expansion and Blue Paint](problems/061-080_preprocessor_linkage_compilation/problem_064.md) | ⭐⭐⭐⭐⭐ |
| 065 | [Token Pasting to Form Identifiers](problems/061-080_preprocessor_linkage_compilation/problem_065.md) | ⭐⭐⭐⭐ |
| 066 | [Token Pasting Producing Invalid Tokens](problems/061-080_preprocessor_linkage_compilation/problem_066.md) | ⭐⭐⭐⭐⭐ |
| 067 | [Token Pasting with Empty Arguments](problems/061-080_preprocessor_linkage_compilation/problem_067.md) | ⭐⭐⭐⭐ |
| 068 | [The defined Operator in #if](problems/061-080_preprocessor_linkage_compilation/problem_068.md) | ⭐⭐⭐⭐ |
| 069 | [Undefined Identifiers in #if Expressions](problems/061-080_preprocessor_linkage_compilation/problem_069.md) | ⭐⭐⭐⭐ |
| 070 | [#if Arithmetic and Signed/Unsigned Semantics](problems/061-080_preprocessor_linkage_compilation/problem_070.md) | ⭐⭐⭐⭐⭐ |
| 071 | [Multiple Inclusion and Macro Redefinition](problems/061-080_preprocessor_linkage_compilation/problem_071.md) | ⭐⭐⭐⭐ |
| 072 | [Include Guard vs #pragma once and Macro State](problems/061-080_preprocessor_linkage_compilation/problem_072.md) | ⭐⭐⭐⭐ |
| 073 | [Header Inclusion and Declaration Visibility](problems/061-080_preprocessor_linkage_compilation/problem_073.md) | ⭐⭐⭐⭐ |
| 074 | [Tentative Definitions and Multiple Definitions](problems/061-080_preprocessor_linkage_compilation/problem_074.md) | ⭐⭐⭐⭐⭐ |
| 075 | [Static vs Extern Linkage Conflict](problems/061-080_preprocessor_linkage_compilation/problem_075.md) | ⭐⭐⭐⭐⭐ |
| 076 | [One Definition Rule Across Translation Units](problems/061-080_preprocessor_linkage_compilation/problem_076.md) | ⭐⭐⭐⭐ |
| 077 | [Line Splicing and Comment Removal Order](problems/061-080_preprocessor_linkage_compilation/problem_077.md) | ⭐⭐⭐⭐⭐ |
| 078 | [Trigraphs and Source Character Mapping](problems/061-080_preprocessor_linkage_compilation/problem_078.md) | ⭐⭐⭐⭐⭐ |
| 079 | [Inline Functions and External Definitions in C](problems/061-080_preprocessor_linkage_compilation/problem_079.md) | ⭐⭐⭐⭐⭐ |
| 080 | [_Static_assert and Compile-Time Evaluation](problems/061-080_preprocessor_linkage_compilation/problem_080.md) | ⭐⭐⭐⭐ |

### Category 5: Structs, Unions, Bit-fields & Advanced Features (081–100)

| # | Problem | Difficulty |
|---|---------|------------|
| 081 | [The Nested Alignment Trap](problems/081-100_structs_unions_bitfields_advanced/problem_081.md) | ⭐⭐⭐⭐ |
| 082 | [Padding in the Presence of Arrays](problems/081-100_structs_unions_bitfields_advanced/problem_082.md) | ⭐⭐⭐⭐ |
| 083 | [Zero-Width Bit-field and Struct Layout](problems/081-100_structs_unions_bitfields_advanced/problem_083.md) | ⭐⭐⭐⭐⭐ |
| 084 | [Sizeof a Struct with a Flexible Array Member](problems/081-100_structs_unions_bitfields_advanced/problem_084.md) | ⭐⭐⭐⭐ |
| 085 | [Flexible Array Member Constraints](problems/081-100_structs_unions_bitfields_advanced/problem_085.md) | ⭐⭐⭐⭐ |
| 086 | [Union Type Punning and Strict Aliasing](problems/081-100_structs_unions_bitfields_advanced/problem_086.md) | ⭐⭐⭐⭐ |
| 087 | [Common Initial Sequence and Union Aliasing](problems/081-100_structs_unions_bitfields_advanced/problem_087.md) | ⭐⭐⭐⭐⭐ |
| 088 | [Union Size and Alignment with Mixed Members](problems/081-100_structs_unions_bitfields_advanced/problem_088.md) | ⭐⭐⭐⭐ |
| 089 | [Bit-field Signedness Surprise](problems/081-100_structs_unions_bitfields_advanced/problem_089.md) | ⭐⭐⭐⭐ |
| 090 | [Bit-field Width Exceeding Type Width](problems/081-100_structs_unions_bitfields_advanced/problem_090.md) | ⭐⭐⭐⭐ |
| 091 | [Bit-field Promotion and Arithmetic](problems/081-100_structs_unions_bitfields_advanced/problem_091.md) | ⭐⭐⭐⭐⭐ |
| 092 | [Designated Initializer Evaluation Order](problems/081-100_structs_unions_bitfields_advanced/problem_092.md) | ⭐⭐⭐⭐⭐ |
| 093 | [Designated Initializers with Repeated Members](problems/081-100_structs_unions_bitfields_advanced/problem_093.md) | ⭐⭐⭐⭐ |
| 094 | [Mixing Designated and Non-Designated Initializers](problems/081-100_structs_unions_bitfields_advanced/problem_094.md) | ⭐⭐⭐⭐ |
| 095 | [Compound Literal Lifetime and Scope](problems/081-100_structs_unions_bitfields_advanced/problem_095.md) | ⭐⭐⭐⭐⭐ |
| 096 | [Compound Literals are Lvalues](problems/081-100_structs_unions_bitfields_advanced/problem_096.md) | ⭐⭐⭐⭐ |
| 097 | [VLA sizeof is Evaluated at Runtime](problems/081-100_structs_unions_bitfields_advanced/problem_097.md) | ⭐⭐⭐⭐ |
| 098 | [VLA in a Typedef and sizeof Side Effects](problems/081-100_structs_unions_bitfields_advanced/problem_098.md) | ⭐⭐⭐⭐⭐ |
| 099 | [_Alignas and _Alignof Interactions](problems/081-100_structs_unions_bitfields_advanced/problem_099.md) | ⭐⭐⭐⭐ |
| 100 | [The Ultimate C Quiz](problems/081-100_structs_unions_bitfields_advanced/problem_100.md) | ⭐⭐⭐⭐⭐ |

<!-- INDEX_END -->

## 📄 License

MIT License — free to use for benchmarking, research, and education.