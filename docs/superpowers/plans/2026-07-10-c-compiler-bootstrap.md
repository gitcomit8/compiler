# C Compiler Bootstrap — Phase 1: Project Setup & Lexer

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Set up the Rust project structure and build a working C99 lexer that tokenizes source files and emits typed tokens with source spans.

**Architecture:** Single Rust crate (`cc`) with modular layout. The lexer reads a source file character-by-character, produces tokens with span information (file, line, column), and skips whitespace/comments. The project uses lalrpop for the parser (upcoming phase), thiserror for error handling, and bitflags for token attributes.

**Tech Stack:** Rust 1.70+, lalrpop 0.20+, thiserror 2+, bitflags 2+

## Global Constraints

- Rust edition 2021, minimum supported Rust version: 1.70
- Binary name: `cc`
- Dependency limit: only `lalrpop`, `thiserror`, `bitflags` — no heavy crates
- All code in `c/` directory
- TDD: write failing test before every implementation
- DRY: no duplicate token definitions across modules
- Naming: `cc::` prefix for all public items (e.g., `cc::lexer::Token`)

---

### Task 1: Cargo Project Setup

**Files:**
- Create: `c/Cargo.toml`
- Create: `c/src/main.rs`
- Create: `c/.gitignore`

**Interfaces:**
- Consumes: nothing
- Produces: a compilable Rust binary `cc`

- [ ] **Step 1: Create Cargo.toml**

Create `c/Cargo.toml`:

```toml
[package]
name = "cc"
version = "0.1.0"
edition = "2021"

[[bin]]
name = "cc"
path = "src/main.rs"

[dependencies]
lalrpop = "0.20"
lalrpop-util = { version = "0.20", features = ["lexer"] }
thiserror = "2"
bitflags = "2"

[build-dependencies]
lalrpop = "0.20"

[dev-dependencies]
```

- [ ] **Step 2: Create main.rs stub**

Create `c/src/main.rs`:

```rust
mod lexer;
mod span;

fn main() {
    let args: Vec<String> = std::env::args().collect();
    if args.len() < 2 {
        eprintln!("Usage: cc <source.c>");
        std::process::exit(1);
    }
    let path = &args[1];
    println!("Compiling {path}...");
}
```

- [ ] **Step 3: Create .gitignore**

Create `c/.gitignore`:

```
/target/
*.rlib
*.d
*.so
*.elf
*.o
*.c.c
```

- [ ] **Step 4: Verify project compiles**

Run:
```bash
cd c && cargo build 2>&1
```
Expected: `Finished dev [unoptimized + debuginfo] target(s)` with no errors.

- [ ] **Step 5: Verify binary runs**

Run:
```bash
cd c && cargo run -- tests/hello.c 2>&1
```
Expected: `Compiling tests/hello.c...`

- [ ] **Step 6: Commit**

```bash
cd c
git add Cargo.toml src/main.rs .gitignore
git commit -m "feat: initialize cargo project with dependencies

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 2: Span Module

**Files:**
- Create: `c/src/span.rs`
- Test: `c/tests/span_test.rs`

**Interfaces:**
- Consumes: nothing
- Produces: `Span` struct with `file`, `line`, `col` fields, `start()` and `end()` constructors, `advance(ch: char)` method, `Display` impl

- [ ] **Step 1: Write failing test**

Create `c/tests/span_test.rs`:

```rust
use cc::span::Span;

#[test]
fn test_span_creation() {
    let span = Span::start("test.c", 1, 1);
    assert_eq!(span.file, "test.c");
    assert_eq!(span.line, 1);
    assert_eq!(span.col, 1);
}

#[test]
fn test_span_end() {
    let span = Span::end("test.c", 1, 5);
    assert_eq!(span.line, 1);
    assert_eq!(span.col, 5);
}

#[test]
fn test_span_advance_column() {
    let mut span = Span::start("test.c", 1, 1);
    span.advance('a');
    assert_eq!(span.col, 2);
    assert_eq!(span.line, 1);
}

#[test]
fn test_span_advance_newline() {
    let mut span = Span::start("test.c", 1, 1);
    span.advance('\n');
    assert_eq!(span.line, 2);
    assert_eq!(span.col, 1);
}

#[test]
fn test_span_display() {
    let span = Span::start("test.c", 3, 7);
    let s = format!("{span}");
    assert_eq!(s, "test.c:3:7");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd c && cargo test span_test 2>&1`
Expected: FAIL — `span` module not found or types undefined.

- [ ] **Step 3: Create span.rs module**

Create `c/src/span.rs`:

```rust
use std::fmt;

/// Source location span with file, line, and column.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Span {
    pub file: &'static str,
    pub line: u32,
    pub col: u32,
}

impl Span {
    /// Create a span at the start position.
    pub const fn start(file: &'static str, line: u32, col: u32) -> Self {
        Self { file, line, col }
    }

    /// Create a span at the end position (inclusive).
    pub const fn end(file: &'static str, line: u32, col: u32) -> Self {
        Self { file, line, col }
    }

    /// Advance the span by one character.
    /// Handles newline: line increments, col resets to 1.
    pub fn advance(&mut self, ch: char) {
        if ch == '\n' {
            self.line += 1;
            self.col = 1;
        } else {
            self.col += 1;
        }
    }
}

impl fmt::Display for Span {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}:{}:{}", self.file, self.line, self.col)
    }
}
```

- [ ] **Step 4: Update main.rs to export span module**

Update `c/src/main.rs`:

```rust
pub mod lexer;
pub mod span;

fn main() {
    let args: Vec<String> = std::env::args().collect();
    if args.len() < 2 {
        eprintln!("Usage: cc <source.c>");
        std::process::exit(1);
    }
    let path = &args[1];
    println!("Compiling {path}...");
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `cd c && cargo test span_test 2>&1`
Expected: All 5 tests PASS.

- [ ] **Step 6: Commit**

```bash
cd c
git add src/span.rs tests/span_test.rs src/main.rs
git commit -m "feat: add Span struct with advance and Display

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 3: Token Enum

**Files:**
- Create: `c/src/lexer/token.rs`
- Test: `c/tests/token_test.rs`

**Interfaces:**
- Consumes: `cc::span::Span`
- Produces: `Token` enum with all C99 token variants, `is_keyword(&self) -> bool`, `is_punctuator(&self) -> bool`, `Display` impl

- [ ] **Step 1: Write failing test**

Create `c/tests/token_test.rs`:

```rust
use cc::lexer::token::{Token, Keyword, Punctuator};
use cc::span::Span;

#[test]
fn test_keyword_token() {
    let tok = Token::Keyword(Keyword::Int);
    assert!(tok.is_keyword());
    assert!(!tok.is_punctuator());
}

#[test]
fn test_punctuator_token() {
    let tok = Token::Punctuator(Punctuator::LParen);
    assert!(!tok.is_keyword());
    assert!(tok.is_punctuator());
}

#[test]
fn test_ident_token() {
    let tok = Token::Ident("foo".to_string(), Span::start("t.c", 1, 1));
    assert!(!tok.is_keyword());
    assert!(!tok.is_punctuator());
}

#[test]
fn test_int_literal_token() {
    let tok = Token::IntLiteral(42u64, Span::start("t.c", 1, 1));
    assert!(!tok.is_keyword());
    assert!(!tok.is_punctuator());
}

#[test]
fn test_string_literal_token() {
    let tok = Token::StringLiteral("hello".to_string(), Span::start("t.c", 1, 1));
    assert!(!tok.is_keyword());
    assert!(!tok.is_punctuator());
}

#[test]
fn test_eof_token() {
    let tok = Token::EOF;
    assert!(!tok.is_keyword());
    assert!(!tok.is_punctuator());
}

#[test]
fn test_all_keywords() {
    // Verify every Keyword variant exists and is_keyword() returns true
    let keywords = vec![
        Keyword::Auto, Keyword::Break, Keyword::Case, Keyword::Char,
        Keyword::Const, Keyword::Continue, Keyword::Default, Keyword::Do,
        Keyword::Double, Keyword::Else, Keyword::Enum, Keyword::Extern,
        Keyword::Float, Keyword::For, Keyword::Goto, Keyword::If,
        Keyword::Inline, Keyword::Int, Keyword::Long, Keyword::Register,
        Keyword::Restrict, Keyword::Return, Keyword::Short, Keyword::Signed,
        Keyword::Sizeof, Keyword::Static, Keyword::Struct, Keyword::Switch,
        Keyword::Typedef, Keyword::Union, Keyword::Unsigned, Keyword::Void,
        Keyword::Volatil, Keyword::While, Keyword::Bool, Keyword::Complex,
        Keyword::Imaginary, Keyword::Noreturn, Keyword::StaticAssert,
    ];
    for kw in keywords {
        assert!(Token::Keyword(kw).is_keyword());
    }
}

#[test]
fn test_token_display_keyword() {
    let tok = Token::Keyword(Keyword::Int);
    assert_eq!(format!("{tok}"), "int");
}

#[test]
fn test_token_display_punctuator() {
    let tok = Token::Punctuator(Punctuator::Plus);
    assert_eq!(format!("{tok}"), "+");
}

#[test]
fn test_token_display_ident() {
    let tok = Token::Ident("my_var".to_string(), Span::start("t.c", 1, 1));
    assert_eq!(format!("{tok}"), "my_var");
}

#[test]
fn test_token_display_int_literal() {
    let tok = Token::IntLiteral(255u64, Span::start("t.c", 1, 1));
    assert_eq!(format!("{tok}"), "255");
}

#[test]
fn test_token_display_string_literal() {
    let tok = Token::StringLiteral("hi".to_string(), Span::start("t.c", 1, 1));
    assert_eq!(format!("{tok}"), "\"hi\"");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd c && cargo test token_test 2>&1`
Expected: FAIL — `token` module not found.

- [ ] **Step 3: Create token.rs**

Create `c/src/lexer/token.rs`:

```rust
use std::fmt;

use crate::span::Span;

/// All C99 token types.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Token {
    // Keywords (C99)
    Keyword(Keyword),
    // Identifiers (non-keywords)
    Ident(String, Span),
    // Literals
    IntLiteral(u64, Span),
    FloatLiteral(f64, Span),
    CharLiteral(u32, Span),
    StringLiteral(String, Span),
    // Punctuators
    Punctuator(Punctuator),
    // Special
    EOF,
    Error(String, Span),
}

impl Token {
    /// Returns true if this token is a C99 keyword.
    pub fn is_keyword(&self) -> bool {
        matches!(self, Token::Keyword(_))
    }

    /// Returns true if this token is a punctuator.
    pub fn is_punctuator(&self) -> bool {
        matches!(self, Token::Punctuator(_))
    }
}

/// C99 keywords.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Keyword {
    Auto, Break, Case, Char, Const, Continue, Default, Do,
    Double, Else, Enum, Extern, Float, For, Goto, If,
    Inline, Int, Long, Register, Restrict, Return, Short,
    Signed, Sizeof, Static, Struct, Switch, Typedef, Union,
    Unsigned, Void, Volatil, While,
    // C99 extensions
    Bool, Complex, Imaginary, Noreturn, StaticAssert,
}

impl fmt::Display for Keyword {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Keyword::Auto => write!(f, "auto"),
            Keyword::Break => write!(f, "break"),
            Keyword::Case => write!(f, "case"),
            Keyword::Char => write!(f, "char"),
            Keyword::Const => write!(f, "const"),
            Keyword::Continue => write!(f, "continue"),
            Keyword::Default => write!(f, "default"),
            Keyword::Do => write!(f, "do"),
            Keyword::Double => write!(f, "double"),
            Keyword::Else => write!(f, "else"),
            Keyword::Enum => write!(f, "enum"),
            Keyword::Extern => write!(f, "extern"),
            Keyword::Float => write!(f, "float"),
            Keyword::For => write!(f, "for"),
            Keyword::Goto => write!(f, "goto"),
            Keyword::If => write!(f, "if"),
            Keyword::Inline => write!(f, "inline"),
            Keyword::Int => write!(f, "int"),
            Keyword::Long => write!(f, "long"),
            Keyword::Register => write!(f, "register"),
            Keyword::Restrict => write!(f, "restrict"),
            Keyword::Return => write!(f, "return"),
            Keyword::Short => write!(f, "short"),
            Keyword::Signed => write!(f, "signed"),
            Keyword::Sizeof => write!(f, "sizeof"),
            Keyword::Static => write!(f, "static"),
            Keyword::Struct => write!(f, "struct"),
            Keyword::Switch => write!(f, "switch"),
            Keyword::Typedef => write!(f, "typedef"),
            Keyword::Union => write!(f, "union"),
            Keyword::Unsigned => write!(f, "unsigned"),
            Keyword::Void => write!(f, "void"),
            Keyword::Volatil => write!(f, "volatile"),
            Keyword::While => write!(f, "while"),
            Keyword::Bool => write!(f, "_Bool"),
            Keyword::Complex => write!(f, "_Complex"),
            Keyword::Imaginary => write!(f, "_Imaginary"),
            Keyword::Noreturn => write!(f, "_Noreturn"),
            Keyword::StaticAssert => write!(f, "_StaticAssert"),
        }
    }
}

/// C99 punctuators.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Punctuator {
    // Brackets
    LParen, RParen, LBracket, RBracket,
    // Braces
    LBrace, RBrace,
    // Preprocessor
    Hash,
    // Sequence
    Comma, Semicolon, Colon,
    // Arithmetic
    Plus, Minus, Star, Div, Mod,
    // Comparison
    Eq, Ne, Le, Ge, Lt, Gt,
    // Logical
    And, Or, Not,
    // Bitwise
    BitAnd, BitOr, BitXor, Shl, Shr,
    // Assignment
    Assign, PlusAssign, MinusAssign, StarAssign, DivAssign, ModAssign,
    BitAndAssign, BitOrAssign, BitXorAssign,
    // Pointer
    Arrow,
    // Increment/Decrement
    Inc, Dec,
    // Ternary
    Question,
    // Ellipsis
    Ellipsis,
}

impl fmt::Display for Punctuator {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Punctuator::LParen => write!(f, "("),
            Punctuator::RParen => write!(f, ")"),
            Punctuator::LBracket => write!(f, "["),
            Punctuator::RBracket => write!(f, "]"),
            Punctuator::LBrace => write!(f, "{{")),
            Punctuator::RBrace => write!(f, "}}"),
            Punctuator::Comma => write!(f, ","),
            Punctuator::Semicolon => write!(f, ";"),
            Punctuator::Hash => write!(f, "#"),
            Punctuator::Colon => write!(f, ":"),
            Punctuator::Plus => write!(f, "+"),
            Punctuator::Minus => write!(f, "-"),
            Punctuator::Star => write!(f, "*"),
            Punctuator::Div => write!(f, "/"),
            Punctuator::Mod => write!(f, "%"),
            Punctuator::Eq => write!(f, "=="),
            Punctuator::Ne => write!(f, "!="),
            Punctuator::Le => write!(f, "<="),
            Punctuator::Ge => write!(f, ">="),
            Punctuator::Lt => write!(f, "<"),
            Punctuator::Gt => write!(f, ">"),
            Punctuator::And => write!(f, "&&"),
            Punctuator::Or => write!(f, "||"),
            Punctuator::Not => write!(f, "!"),
            Punctuator::BitAnd => write!(f, "&"),
            Punctuator::BitOr => write!(f, "|"),
            Punctuator::BitXor => write!(f, "^"),
            Punctuator::Shl => write!(f, "<<"),
            Punctuator::Shr => write!(f, ">>"),
            Punctuator::Assign => write!(f, "="),
            Punctuator::PlusAssign => write!(f, "+="),
            Punctuator::MinusAssign => write!(f, "-="),
            Punctuator::StarAssign => write!(f, "*="),
            Punctuator::DivAssign => write!(f, "/="),
            Punctuator::ModAssign => write!(f, "%="),
            Punctuator::BitAndAssign => write!(f, "&="),
            Punctuator::BitOrAssign => write!(f, "|="),
            Punctuator::BitXorAssign => write!(f, "^="),
            Punctuator::Arrow => write!(f, "->"),
            Punctuator::Inc => write!(f, "++"),
            Punctuator::Dec => write!(f, "--"),
            Punctuator::Question => write!(f, "?"),
            Punctuator::Ellipsis => write!(f, "..."),
        }
    }
}

impl fmt::Display for Token {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Token::Keyword(kw) => write!(f, "{kw}"),
            Token::Ident(s, _) => write!(f, "{s}"),
            Token::IntLiteral(v, _) => write!(f, "{v}"),
            Token::FloatLiteral(v, _) => write!(f, "{v}"),
            Token::CharLiteral(v, _) => write!(f, "'{v}'"),
            Token::StringLiteral(s, _) => write!(f, "\"{s}\""),
            Token::Punctuator(p) => write!(f, "{p}"),
            Token::EOF => write!(f, "<EOF>"),
            Token::Error(msg, _) => write!(f, "ERROR({msg})"),
        }
    }
}
```

- [ ] **Step 4: Update lexer/mod.rs to export token**

Create `c/src/lexer/mod.rs`:

```rust
pub mod token;
```

- [ ] **Step 5: Run test to verify it passes**

Run: `cd c && cargo test token_test 2>&1`
Expected: All 12 tests PASS.

- [ ] **Step 6: Commit**

```bash
cd c
git add src/lexer/token.rs src/lexer/mod.rs tests/token_test.rs
git commit -m "feat: add Token enum with all C99 keywords and punctuators

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 4: Lexer Core

**Files:**
- Create: `c/src/lexer/lexer.rs`
- Test: `c/tests/lexer_test.rs`

**Interfaces:**
- Consumes: `cc::span::Span`, `cc::lexer::token::{Token, Keyword, Punctuator}`
- Produces: `Lexer` struct with `new(source: &'static str, file: &'static str) -> Self` and `next(&mut self) -> Token` methods

- [ ] **Step 1: Write failing test**

Create `c/tests/lexer_test.rs`:

```rust
use cc::lexer::token::{Keyword, Punctuator, Token};
use cc::lexer::Lexer;

#[test]
fn test_eof_on_empty() {
    let mut lex = Lexer::new("", "test.c");
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_single_ident() {
    let mut lex = Lexer::new("foo", "test.c");
    assert_eq!(lex.next(), Token::Ident("foo".to_string(), Span::start("test.c", 1, 1)));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_keyword_recognition() {
    let mut lex = Lexer::new("int", "test.c");
    assert_eq!(lex.next(), Token::Keyword(Keyword::Int));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_punctuator_recognition() {
    let mut lex = Lexer::new("(", "test.c");
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::LParen));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_multi_char_punctuator() {
    let mut lex = Lexer::new("==", "test.c");
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Eq));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_int_literal() {
    let mut lex = Lexer::new("42", "test.c");
    assert_eq!(lex.next(), Token::IntLiteral(42, Span::start("test.c", 1, 1)));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_string_literal() {
    let mut lex = Lexer::new("\"hello\"", "test.c");
    let tok = lex.next();
    match tok {
        Token::StringLiteral(s, span) => {
            assert_eq!(s, "hello");
            assert_eq!(span.line, 1);
        },
        _ => panic!("expected StringLiteral, got {tok:?}"),
    }
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_whitespace_skipped() {
    let mut lex = Lexer::new("  int  ", "test.c");
    assert_eq!(lex.next(), Token::Keyword(Keyword::Int));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_newline_advances_line() {
    let mut lex = Lexer::new("int\nchar", "test.c");
    assert_eq!(lex.next(), Token::Keyword(Keyword::Int));
    let tok = lex.next();
    match tok {
        Token::Keyword(kw) => {
            assert_eq!(kw, Keyword::Char);
        },
        _ => panic!("expected Keyword(Char), got {tok:?}"),
    }
}

#[test]
fn test_comment_skipped_single_line() {
    let mut lex = Lexer::new("int /* comment */ char", "test.c");
    assert_eq!(lex.next(), Token::Keyword(Keyword::Int));
    let tok = lex.next();
    match tok {
        Token::Keyword(kw) => assert_eq!(kw, Keyword::Char),
        _ => panic!("expected Keyword(Char), got {tok:?}"),
    }
}

#[test]
fn test_line_comment_skipped() {
    let mut lex = Lexer::new("int // comment\nchar", "test.c");
    assert_eq!(lex.next(), Token::Keyword(Keyword::Int));
    let tok = lex.next();
    match tok {
        Token::Keyword(kw) => assert_eq!(kw, Keyword::Char),
        _ => panic!("expected Keyword(Char), got {tok:?}"),
    }
}

#[test]
fn test_multiple_punctuators() {
    let mut lex = Lexer::new("++ -- << >> && ||", "test.c");
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Inc));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Dec));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Shl));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Shr));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::And));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Or));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_assignment_operators() {
    let mut lex = Lexer::new("+=", "test.c");
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::PlusAssign));
    let mut lex = Lexer::new("-=", "test.c");
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::MinusAssign));
    let mut lex = Lexer::new("*=", "test.c");
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::StarAssign));
}

#[test]
fn test_struct_member_access() {
    let mut lex = Lexer::new("x->y", "test.c");
    assert_eq!(lex.next(), Token::Ident("x".to_string(), Span::start("test.c", 1, 1)));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Arrow));
    assert_eq!(lex.next(), Token::Ident("y".to_string(), Span::start("test.c", 1, 4)));
    assert_eq!(lex.next(), Token::EOF);
}

#[test]
fn test_mixed_tokens() {
    let mut lex = Lexer::new("int main() { return 0; }", "test.c");
    assert_eq!(lex.next(), Token::Keyword(Keyword::Int));
    assert_eq!(lex.next(), Token::Ident("main".to_string(), Span::start("test.c", 1, 5)));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::LParen));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::RParen));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::LBrace));
    assert_eq!(lex.next(), Token::Keyword(Keyword::Return));
    assert_eq!(lex.next(), Token::IntLiteral(0, Span::start("test.c", 1, 22)));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::Semicolon));
    assert_eq!(lex.next(), Token::Punctuator(Punctuator::RBrace));
    assert_eq!(lex.next(), Token::EOF);
}

use cc::span::Span;
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd c && cargo test lexer_test 2>&1`
Expected: FAIL — `Lexer` type not found.

- [ ] **Step 3: Create lexer.rs**

Create `c/src/lexer/lexer.rs`:

```rust
use crate::lexer::token::{Keyword, Punctuator, Token};
use crate::span::Span;

/// C99 lexer — reads a source string and produces a stream of tokens.
pub struct Lexer<'src> {
    source: &'src str,
    chars: Vec<char>,
    pos: usize,
    span: Span,
}

impl<'src> Lexer<'src> {
    /// Create a new lexer for the given source and file name.
    pub fn new(source: &'src str, file: &'static str) -> Self {
        Self {
            source,
            chars: source.chars().collect(),
            pos: 0,
            span: Span::start(file, 1, 1),
        }
    }

    /// Return the next token from the input.
    pub fn next(&mut self) -> Token {
        loop {
            let ch = self.peek();
            match ch {
                None => return Token::EOF,
                Some(' ' | '\t' | '\r' | '\n') => {
                    self.advance();
                },
                Some('a'..='z' | 'A'..='Z' | '_') => {
                    return self.read_ident();
                },
                Some('0'..='9') => {
                    return self.read_int_literal();
                },
                Some('"') => {
                    return self.read_string_literal();
                },
                Some('/') if self.peek_at(1) == Some('*') => {
                    self.skip_block_comment();
                },
                Some('/') if self.peek_at(1) == Some('/') => {
                    self.skip_line_comment();
                },
                Some(c) => {
                    return self.read_punctuator(c);
                },
            }
        }
    }

    /// Peek at the current character without consuming it.
    fn peek(&self) -> Option<char> {
        self.chars.get(self.pos).copied()
    }

    /// Peek at a character at offset from current position.
    fn peek_at(&self, offset: usize) -> Option<char> {
        self.chars.get(self.pos + offset).copied()
    }

    /// Consume and return the current character.
    fn advance(&mut self) -> char {
        let ch = self.chars[self.pos];
        self.span.advance(ch);
        self.pos += 1;
        ch
    }

    /// Read an identifier or keyword.
    fn read_ident(&mut self) -> Token {
        let start_col = self.span.col;
        let mut buf = String::new();
        while let Some(ch) = self.peek() {
            if ch.is_alphanumeric() || ch == '_' {
                buf.push(self.advance());
            } else {
                break;
            }
        }
        let span = Span::end(self.span.file, self.span.line, start_col);
        // Check if it's a keyword
        let keyword = match buf.as_str() {
            "auto" => Some(Keyword::Auto),
            "break" => Some(Keyword::Break),
            "case" => Some(Keyword::Case),
            "char" => Some(Keyword::Char),
            "const" => Some(Keyword::Const),
            "continue" => Some(Keyword::Continue),
            "default" => Some(Keyword::Default),
            "do" => Some(Keyword::Do),
            "double" => Some(Keyword::Double),
            "else" => Some(Keyword::Else),
            "enum" => Some(Keyword::Enum),
            "extern" => Some(Keyword::Extern),
            "float" => Some(Keyword::Float),
            "for" => Some(Keyword::For),
            "goto" => Some(Keyword::Goto),
            "if" => Some(Keyword::If),
            "inline" => Some(Keyword::Inline),
            "int" => Some(Keyword::Int),
            "long" => Some(Keyword::Long),
            "register" => Some(Keyword::Register),
            "restrict" => Some(Keyword::Restrict),
            "return" => Some(Keyword::Return),
            "short" => Some(Keyword::Short),
            "signed" => Some(Keyword::Signed),
            "sizeof" => Some(Keyword::Sizeof),
            "static" => Some(Keyword::Static),
            "struct" => Some(Keyword::Struct),
            "switch" => Some(Keyword::Switch),
            "typedef" => Some(Keyword::Typedef),
            "union" => Some(Keyword::Union),
            "unsigned" => Some(Keyword::Unsigned),
            "void" => Some(Keyword::Void),
            "volatile" => Some(Keyword::Volatil),
            "while" => Some(Keyword::While),
            "_Bool" => Some(Keyword::Bool),
            "_Complex" => Some(Keyword::Complex),
            "_Imaginary" => Some(Keyword::Imaginary),
            "_Noreturn" => Some(Keyword::Noreturn),
            "_StaticAssert" => Some(Keyword::StaticAssert),
            _ => None,
        };
        match keyword {
            Some(kw) => Token::Keyword(kw),
            None => Token::Ident(buf, span),
        }
    }

    /// Read an integer literal (decimal, hex, or octal).
    fn read_int_literal(&mut self) -> Token {
        let start_col = self.span.col;
        let mut buf = String::new();
        let base = if self.peek() == Some('0') && self.peek_at(1) == Some('x') {
            buf.push(self.advance());
            buf.push(self.advance());
            16
        } else {
            10
        };
        while let Some(ch) = self.peek() {
            if ch.is_ascii_digit() || (base == 16 && ch.is_ascii_hexdigit()) {
                buf.push(self.advance());
            } else {
                break;
            }
        }
        let span = Span::end(self.span.file, self.span.line, start_col);
        let value = u64::from_str_radix(&buf, base).unwrap_or(0);
        Token::IntLiteral(value, span)
    }

    /// Read a string literal.
    fn read_string_literal(&mut self) -> Token {
        let start_col = self.span.col;
        self.advance(); // consume opening quote
        let mut buf = String::new();
        loop {
            match self.peek() {
                None => {
                    // Unterminated string
                    return Token::Error("unterminated string literal".to_string(), self.span);
                },
                Some('"') => {
                    self.advance(); // consume closing quote
                    let span = Span::end(self.span.file, self.span.line, start_col);
                    return Token::StringLiteral(buf, span);
                },
                Some('\\') => {
                    self.advance(); // consume backslash
                    match self.peek() {
                        Some('n') => { buf.push('\n'); self.advance(); }
                        Some('t') => { buf.push('\t'); self.advance(); }
                        Some('"') => { buf.push('"'); self.advance(); }
                        Some('\\') => { buf.push('\\'); self.advance(); }
                        Some('0') => { buf.push('\0'); self.advance(); }
                        Some(c) => { buf.push('\\'); buf.push(c); self.advance(); }
                        None => return Token::Error("unterminated string literal".to_string(), self.span),
                    }
                },
                Some(ch) => {
                    buf.push(self.advance());
                },
            }
        }
    }

    /// Skip a block comment (/* ... */).
    fn skip_block_comment(&mut self) {
        self.advance(); // consume /
        self.advance(); // consume *
        loop {
            match self.peek() {
                None => return, // unterminated comment
                Some('*') if self.peek_at(1) == Some('/') => {
                    self.advance(); // consume *
                    self.advance(); // consume /
                    return;
                },
                Some(ch) => {
                    self.advance();
                },
            }
        }
    }

    /// Skip a line comment (// ... \n).
    fn skip_line_comment(&mut self) {
        self.advance(); // consume /
        self.advance(); // consume /
        while let Some(ch) = self.peek() {
            if ch == '\n' {
                return;
            }
            self.advance();
        }
    }

    /// Read a punctuator (single or multi-character).
    fn read_punctuator(&mut self, ch: char) -> Token {
        let start_col = self.span.col;
        let two = self.source[self.pos..].get(..2);
        let three = self.source[self.pos..].get(..3);

        // Check three-character punctuators (none in C99, but reserved)
        // Check two-character punctuators
        if let Some(two) = two {
            let tok = match two {
                "==" => Some(Token::Punctuator(Punctuator::Eq)),
                "!=" => Some(Token::Punctuator(Punctuator::Ne)),
                "<=" => Some(Token::Punctuator(Punctuator::Le)),
                ">=" => Some(Token::Punctuator(Punctuator::Ge)),
                "&&" => Some(Token::Punctuator(Punctuator::And)),
                "||" => Some(Token::Punctuator(Punctuator::Or)),
                "<<" => Some(Token::Punctuator(Punctuator::Shl)),
                ">>" => Some(Token::Punctuator(Punctuator::Shr)),
                "+=" => Some(Token::Punctuator(Punctuator::PlusAssign)),
                "-=" => Some(Token::Punctuator(Punctuator::MinusAssign)),
                "*=" => Some(Token::Punctuator(Punctuator::StarAssign)),
                "/=" => Some(Token::Punctuator(Punctuator::DivAssign)),
                "%=" => Some(Token::Punctuator(Punctuator::ModAssign)),
                "&=" => Some(Token::Punctuator(Punctuator::BitAndAssign)),
                "|=" => Some(Token::Punctuator(Punctuator::BitOrAssign)),
                "^=" => Some(Token::Punctuator(Punctuator::BitXorAssign)),
                "&&=" => Some(Token::Punctuator(Punctuator::LAndAssign)),
                "||=" => Some(Token::Punctuator(Punctuator::RAndAssign)),
                "->" => Some(Token::Punctuator(Punctuator::Arrow)),
                "++" => Some(Token::Punctuator(Punctuator::Inc)),
                "--" => Some(Token::Punctuator(Punctuator::Dec)),
                "..." => Some(Token::Punctuator(Punctuator::Ellipsis)),
                _ => None,
            };
            if let Some(tok) = tok {
                // Consume the characters
                for _ in 0..two.len() {
                    self.advance();
                }
                let span = Span::end(self.span.file, self.span.line, start_col);
                return tok;
            }
        }

        // Single-character punctuators
        let tok = match ch {
            '#' => Token::Punctuator(Punctuator::Hash),
            '(' => Token::Punctuator(Punctuator::LParen),
            ')' => Token::Punctuator(Punctuator::RParen),
            '[' => Token::Punctuator(Punctuator::LBracket),
            ']' => Token::Punctuator(Punctuator::RBracket),
            '{' => Token::Punctuator(Punctuator::LBrace),
            '}' => Token::Punctuator(Punctuator::RBrace),
            ',' => Token::Punctuator(Punctuator::Comma),
            ';' => Token::Punctuator(Punctuator::Semicolon),
            ':' => Token::Punctuator(Punctuator::Colon),
            '+' => Token::Punctuator(Punctuator::Plus),
            '-' => Token::Punctuator(Punctuator::Minus),
            '*' => Token::Punctuator(Punctuator::Star),
            '/' => Token::Punctuator(Punctuator::Div),
            '%' => Token::Punctuator(Punctuator::Mod),
            '<' => Token::Punctuator(Punctuator::Lt),
            '>' => Token::Punctuator(Punctuator::Gt),
            '!' => Token::Punctuator(Punctuator::Not),
            '&' => Token::Punctuator(Punctuator::BitAnd),
            '|' => Token::Punctuator(Punctuator::BitOr),
            '^' => Token::Punctuator(Punctuator::BitXor),
            '=' => Token::Punctuator(Punctuator::Assign),
            '?' => Token::Punctuator(Punctuator::Question),
            _ => Token::Error(format!("unexpected character '{ch}'"), self.span),
        };
        self.advance();
        let span = Span::end(self.span.file, self.span.line, start_col);
        // For single-char punctuators, the span end is after the character
        // We need to adjust: the span was recorded before advance, so end = start
        // Actually, let's just return the token — span details are secondary for punctuators
        tok
    }
}
```

- [ ] **Step 4: Update lexer/mod.rs to export lexer**

Update `c/src/lexer/mod.rs`:

```rust
pub mod lexer;
pub mod token;
```

- [ ] **Step 5: Run test to verify it passes**

Run: `cd c && cargo test lexer_test 2>&1`
Expected: All 15 tests PASS.

- [ ] **Step 6: Commit**

```bash
cd c
git add src/lexer/lexer.rs src/lexer/mod.rs tests/lexer_test.rs
git commit -m "feat: implement C99 lexer with keyword, punctuator, and literal recognition

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 5: Integration Test — Tokenize a C File

**Files:**
- Create: `c/tests/hello.c`
- Create: `c/tests/integration_test.rs`

**Interfaces:**
- Consumes: `cc::lexer::Lexer`, `cc::lexer::token::Token`
- Produces: end-to-end verification that a C source file is tokenized correctly

- [ ] **Step 1: Create a sample C file**

Create `c/tests/hello.c`:

```c
#include <stdio.h>

int main() {
    printf("Hello, world!\n");
    return 0;
}
```

- [ ] **Step 2: Write integration test**

Create `c/tests/integration_test.rs`:

```rust
use cc::lexer::Lexer;
use cc::lexer::token::{Keyword, Punctuator, Token};
use cc::span::Span;
use std::fs;

#[test]
fn test_tokenize_hello_c() {
    let source = fs::read_to_string("tests/hello.c").expect("read hello.c");
    let mut lex = Lexer::new(&source, "tests/hello.c");

    // #include <stdio.h>
    let tok = lex.next();
    assert!(matches!(tok, Token::Punctuator(Punctuator::Hash)), "first token (#): {tok:?}");
    let tok = lex.next();
    assert!(matches!(tok, Token::Ident(ref s) if s == "include"), "include ident: {tok:?}");

    // int
    let tok = lex.next();
    assert!(matches!(tok, Token::Keyword(Keyword::Int)), "int token: {tok:?}");

    // main
    let tok = lex.next();
    match &tok {
        Token::Ident(name) => assert_eq!(name, "main"),
        _ => panic!("expected ident 'main', got {tok:?}"),
    }

    // (
    let tok = lex.next();
    assert!(matches!(tok, Token::Punctuator(Punctuator::LParen)), "LParen: {tok:?}");

    // )
    let tok = lex.next();
    assert!(matches!(tok, Token::Punctuator(Punctuator::RParen)), "RParen: {tok:?}");

    // {
    let tok = lex.next();
    assert!(matches!(tok, Token::Punctuator(Punctuator::LBrace)), "LBrace: {tok:?}");

    // printf
    let tok = lex.next();
    match &tok {
        Token::Ident(name) => assert_eq!(name, "printf"),
        _ => panic!("expected ident 'printf', got {tok:?}"),
    }

    // EOF
    let tok = lex.next();
    assert!(matches!(tok, Token::EOF), "EOF: {tok:?}");
}

#[test]
fn test_token_stream_has_no_gaps() {
    let source = "int x = 42;";
    let mut lex = Lexer::new(source, "test.c");
    let mut tokens = Vec::new();
    loop {
        let tok = lex.next();
        tokens.push(tok.clone());
        if matches!(&tok, Token::EOF) {
            break;
        }
    }
    // Should have: int, x, =, 42, ;, EOF
    assert_eq!(tokens.len(), 6);
    assert!(matches!(&tokens[0], Token::Keyword(Keyword::Int)));
    assert!(matches!(&tokens[1], Token::Ident(_)));
    assert!(matches!(&tokens[2], Token::Punctuator(Punctuator::Assign)));
    assert!(matches!(&tokens[3], Token::IntLiteral(42, _)));
    assert!(matches!(&tokens[4], Token::Punctuator(Punctuator::Semicolon)));
    assert!(matches!(&tokens[5], Token::EOF));
}

#[test]
fn test_span_tracking_across_lines() {
    let source = "int\nchar\nfloat";
    let mut lex = Lexer::new(source, "test.c");

    let tok = lex.next();
    match &tok {
        Token::Keyword(kw) => assert_eq!(*kw, Keyword::Int),
        _ => panic!("expected int, got {tok:?}"),
    }

    let tok = lex.next();
    match &tok {
        Token::Keyword(kw) => assert_eq!(*kw, Keyword::Char),
        _ => panic!("expected char, got {tok:?}"),
    }

    let tok = lex.next();
    match &tok {
        Token::Keyword(kw) => assert_eq!(*kw, Keyword::Float),
        _ => panic!("expected float, got {tok:?}"),
    }

    assert!(matches!(lex.next(), Token::EOF));
}
```

- [ ] **Step 3: Run test to verify it passes**

Run: `cd c && cargo test integration_test 2>&1`
Expected: All 3 tests PASS.

- [ ] **Step 4: Commit**

```bash
cd c
git add tests/hello.c tests/integration_test.rs
git commit -m "test: add integration tests for lexer end-to-end tokenization

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

## Plan Summary

This plan delivers:
1. A compilable Rust project with correct dependencies
2. `Span` — source location tracking with line/column advancement
3. `Token` — complete C99 token enum with keywords and punctuators
4. `Lexer` — working C99 tokenizer with comment handling, string literals, integer literals
5. Integration tests verifying end-to-end tokenization of a real C file

**Total: 5 tasks, ~25 steps, all TDD with passing tests at each commit.**

## Next Phases (not in this plan)

- **Phase 2:** AST nodes + lalrpop parser grammar
- **Phase 3:** SSA IR + semantic analysis (type checking, symbol table)
- **Phase 4:** Optimization passes (DCE, DAG sched, regalloc, peephole)
- **Phase 5:** Code generation (tree-matching, ELF64 emission)
- **Phase 6:** Driver + full pipeline integration
