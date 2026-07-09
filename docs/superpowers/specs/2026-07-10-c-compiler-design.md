# C Compiler Design

**Date:** 2026-07-10
**Status:** Approved
**Goal:** Build a highly optimized C99 compiler in Rust to learn compiler internals and gain Rust mastery.

## Decisions

| Decision | Choice |
|----------|--------|
| Target | x86-64 Linux, C99 |
| Optimization | SSA + DAG scheduling + graph-color register allocation + peephole |
| Frontend | lalrpop (LR parser generator) |
| IR | SSA with phi nodes from the start |
| Codegen | Tree-matching instruction selection |
| Structure | One Rust crate with modules |
| Diagnostics | Collect errors, report all, continue |

## Architecture

```
Source (.c)
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│  DRIVER (cc-driver)                                    │
│  - File discovery, flag parsing, pipeline orchestration │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  LEXER       │───▶│  PARSER      │───▶│  SEMANTIC    │
│  (cc-lexer)  │    │  (cc-parser) │    │  ANALYSIS    │
│              │    │  lalrpop     │    │  (cc-check)  │
│ - Character  │    │ - .lalrpop   │    │              │
│   stream     │    │ - Grammar    │    │ - Type check │
│ - Span info  │    │ - Tokens     │    │ - Symbol tab │
│              │    │              │    │ - ADT check  │
└──────────────┘    └──────────────┘    └──────────────┘
    │
    ▼  SSA IR
┌─────────────────────────────────────────────────────────┐
│  OPTIMIZER (cc-opt)                                    │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ Dead     │  │ DAG      │  │ Register │  │ Peep-  │ │
│  │ Code     │  │ Sched    │  │ Alloc    │  │ hole   │ │
│  │ Elim     │  │          │  │ (graph)  │  │        │ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
│       ▲              ▲              ▲           ▲      │
│       └──────────────┴──────────────┴───────────┘      │
│                    SSA form (shared)                    │
└─────────────────────────────────────────────────────────┘
    │
    ▼  Optimized SSA IR
┌─────────────────────────────────────────────────────────┐
│  CODEGEN (cc-codegen)                                  │
│                                                          │
│  ┌──────────────────────┐  ┌──────────────────────┐    │
│  │ Tree-Match IR → x86  │─▶│ Object File Emitter  │    │
│  │ Instruction Select   │  │ (ELF64)              │    │
│  │ Pattern tables       │  │ - .text, .data, .ro  │    │
│  │ Register mapping     │  │ - Relocations        │    │
│  └──────────────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────┘
    │
    ▼
  Executable (.elf)
```

## Module Structure

```
c/
├── Cargo.toml
├── src/
│   ├── main.rs              # Entry point, CLI parsing
│   ├── driver/              # Pipeline orchestration
│   │   ├── mod.rs
│   │   └── pipeline.rs
│   ├── lexer/               # Tokenizer
│   │   ├── mod.rs
│   │   ├── token.rs
│   │   └── span.rs
│   ├── parser/              # lalrpop grammar
│   │   ├── mod.rs
│   │   └── grammar.lalrpop
│   ├── ast/                  # AST nodes (before lowering to IR)
│   │   ├── mod.rs
│   │   └── node.rs
│   ├── ir/                   # SSA IR
│   │   ├── mod.rs
│   │   ├── basic_block.rs
│   │   ├── function.rs
│   │   ├── value.rs
│   │   └── phi.rs
│   ├── check/                # Semantic analysis
│   │   ├── mod.rs
│   │   ├── symbol_table.rs
│   │   └── type_check.rs
│   ├── opt/                  # Optimization passes
│   │   ├── mod.rs
│   │   ├── dce.rs              # Dead code elimination
│   │   ├── dag_sched.rs        # DAG instruction scheduling
│   │   ├── regalloc.rs         # Graph-color register allocation
│   │   └── peephole.rs         # Peephole optimizations
│   └── codegen/              # Code generation
│       ├── mod.rs
│       ├── select.rs           # Tree-matching instruction selection
│       ├── patterns.rs         # x86-64 instruction patterns
│       └── emit.rs             # ELF64 object file emission
├── tests/                    # Integration tests
│   ├── common.rs
│   ├── hello.c               # Smoke test
│   └── ...
└── examples/                 # Example C programs to compile
```

## Key Design Decisions

### 1. SSA IR
Each variable defined once. Phi nodes inserted at dominator-frontier merges. This makes dead code elimination a set lookup, liveness analysis free, and register allocation a graph coloring problem.

### 2. lalrpop Frontend
C99 grammar with ~200 production rules. The grammar produces an AST, which is then lowered to SSA. Error recovery via lalrpop's `ErrorRecovery` token.

### 3. Tree-Matching Codegen
IR nodes matched against x86-64 instruction patterns (like GCC's rtrees). Each pattern specifies: IR match, operand constraints, emitted bytes, and side effects.

### 4. Graph-Color Register Allocation
Build interference graph from SSA live ranges, color with 16 x86-64 registers + spill stack slots. Recursive spilling for uncolorable nodes.

### 5. ELF64 Emission
Minimal ELF64 writer — `.text`, `.rodata`, `.data` sections, basic relocations. No dynamic linking in v1 (static only).

## Optimization Pipeline Order

1. **Dead Code Elimination** — Remove unused SSA definitions
2. **DAG Instruction Scheduling** — Reorder instructions to respect data dependencies while maximizing instruction-level parallelism
3. **Graph-Color Register Allocation** — Map infinite SSA registers to 16 x86-64 registers
4. **Peephole Optimizations** — Local patterns: redundant moves, foldable sequences, load-store optimizations

## Scope Boundaries (YAGNI)

### In scope (v1)
- C99 subset: scalar types, pointers, arrays, structs, enums, unions
- All operators (arithmetic, logical, bitwise, comparison)
- Control flow: if/else, switch, for, while, do/while, goto, break, continue
- Functions (including variadic), static/global variables
- Preprocessor: #include, #define, #ifdef, #ifndef, #else, #endif, #undef
- Static linking to libc (via `ld`)
- Basic error recovery and multi-error reporting

### Out of scope (v1)
- C11/C17 features (_Alignas, _Generic, atomics, threads)
- Dynamic linking / shared libraries
- Inline assembly
- Complex preprocessor (stringification, token pasting, _Pragma)
- Link-time optimization
- Vectorization / auto-SIMD
- Position-independent code (PIC/PIE)
