# Introduction

**libbash** is a lossless, error-recovering Bash and POSIX shell parser, typed syntax tree, and formatter written in pure [FOL](https://github.com/fol-lang/fol). It requires no external dependencies beyond the bundled FOL standard library (`std`) and compiles to a standalone binary (`libbash`) as well as a reusable FOL library.

Ported directly from [onix-os/rune](https://github.com/onix-os/rune), `libbash` maintains byte-for-byte parity on tokens, lossless syntax trees, and error-recovery findings across real-world and generated shell corpora while adding targeted formatter refinements.

## Core Design Principles

### 1. Lossless Concrete Syntax Tree (CST)

Every single byte of the input script is represented as a token inside the resulting `tree::Tree`—including whitespace, comments, line continuations (`\\\n`), newlines, and malformed spans wrapped in `ERROR` nodes.

Because tokens strictly tile the input from byte offset `0` to `source::size(src)` without gaps or overlaps:

- `tree::reconstruct([bor]parsed.tree)` **always** reproduces the exact input string, byte for byte, even on severely broken or truncated scripts.
- Tools such as formatters, linters, refactoring passes, and language servers operate over one unified tree without side-channel comment tables or separate lexer passes.

### 2. Total Parsing with Structured Error Recovery

Parsing in `libbash` **never fails** and never aborts on the first syntax error. Calling `parse::parse(text)` or `parse::parse_bytes(bytes)` always yields a `parse::Parsed` record containing:

- `tree: tree::Tree` — a complete tree covering 100% of the input bytes.
- `errors: vec[diag::Diag]` — findings collected beside the tree in source order, deduplicated per broken construct.

Each `diag::Diag` records:

- **`span`** (`source::Span`): the byte range where the error or unclosed opener occurs.
- **`message`** (`str`): a human-readable explanation.
- **`opener`** (`source::Span`): the opening token's span for unclosed constructs (or `-1..-1` when not applicable).
- **`expected`** (`vec[int]`): expected token kinds (e.g., `tree::FI`, `tree::DONE`, `tree::R_PAREN`), rendered via `diag::expected_text`.
- **`unfinished`** (`bol`): whether reaching the end of input caused the error, meaning another line of input could complete the construct.
- **`severity`** (`int`): `diag::SEVERITY_ERROR` or `diag::SEVERITY_WARNING` (used for EOF-delimited here-documents, matching Bash's warning behavior).

This enables interactive shells and REPL prompts to call `parse::completeness([bor]parsed)` and distinguish:

| State | Constant | Meaning |
| :--- | :--- | :--- |
| Complete | `diag::COMPLETE` (`0`) | No findings; the input is ready to execute. |
| Unfinished | `diag::UNFINISHED` (`1`) | Every finding has `unfinished == true`; prompt for a continuation line (`PS2`). |
| Invalid | `diag::INVALID` (`2`) | At least one finding cannot be fixed by appending more input; report the error immediately. |

### 3. Full Bash & POSIX Grammar Coverage

`libbash` handles both POSIX `sh` and GNU Bash syntax:

- Command lists (`;`, `&`, newlines), `&&`/`||` chains, and pipelines (`|`, `|&`, repeated `!`, `time`).
- Simple commands with interleaved assignments, words, and redirections, plus declaration builtins (`declare`, `typeset`, `local`, `export`, `readonly`) whose arguments parse as assignments.
- Every compound command: `if`/`elif`/`else`/`fi`, `while`/`until`, `for` (word list and C-style `for ((...))`, with `do`/`done` or `{ ... }` brace bodies), `select`, `case`/`esac` (`;;`, `;&`, `;;&`), subshells `(...)`, brace groups `{ ...; }`, arithmetic commands `((...))`, extended tests `[[ ... ]]` with regex operands (`=~`), function definitions (`name()` and `function name`), and `coproc [NAME] command`.
- Rich word constructs: single quotes, double quotes, ANSI-C quotes (`$'...'`), localized strings (`$"..."`), backslash escapes, tilde expansion, array assignments and subscripts (`a[$i]+=(x y)`), parameter expansions (`${...}`), command substitutions (`$(...)` and `` `...` ``), arithmetic expansions (`$((...))`), process substitutions (`<(...)` and `>(...)`), extended globs (`?(...)`, `*(...)`, `+(...)`, `@(...)`, `!(...)`), here-documents (`<<`, `<<-` with delimiter unquoting and multiple bodies per line), and here-strings (`<<<`).

### 4. Zero-Allocation Typed View & Trivia-Only Formatter

- **`ast`** provides a lightweight, typed view over flat integer element IDs (`int`, using `-1` for absent elements). No second AST is allocated; all queries read directly from `tree::Tree`.
- **`format`** formats clean scripts by rewriting only inter-token spacing, indentation, and statement separators. Quotes, words, tests (`[[ ... ]]`), arithmetic expressions (`(( ... ))`), comments, and here-document bodies are copied verbatim.

## Parity with `onix-os/rune`

`libbash` is verified for byte-for-byte parity on tokens, CST dumps, and diagnostics against the Rust `onix-os/rune` crate across:

- 2,576 real-world shell scripts
- 41,000 mutated scripts
- 47,000 generated scripts
- 219,000 exhaustive short scripts (every 3-fragment combination from the full grammar and every 4-fragment combination from its core)

Its formatter deliberately diverges from `onix-os/rune` only in eight edge cases where the Rust formatter altered or broke valid shell semantics (documented in [Lossless Formatter](modules/formatter.md) and [Parity, Testing & Acknowledgments](reference/parity-testing-and-acknowledgments.md)).

## Module Map

| Module | Source Directory | Responsibility |
| :--- | :--- | :--- |
| `source` | `src/source/` | `Source`, `Span`, `Place`, line/column lookup, UTF-8 byte & character helpers |
| `tree` | `src/tree/` | 114 token & node kinds, arena `Tree`, checkpointed `Builder`, `dump`, `reconstruct` |
| `diag` | `src/diag/` | `Diag` records, severity levels, completeness states, expected token formatting |
| `lex` | `src/lex/` | Mode-stack lexer (`lex`, `lex_bytes`, `enclosed`, `starts_operator`) |
| `parse` | `src/parse/` | Recursive descent parser, error recovery, `Parsed`, `is_clean`, `completeness` |
| `ast` | `src/ast/` | Typed query layer over tree IDs for lists, commands, compounds, words, and expansions |
| `format` | `src/format/` | Trivia-only formatter (`format`, `format_with`, `format_tree`, `Options`) |
| `app` | `src/app/` | `libbash` CLI (`parse`, `check`, `fmt`, `tokens`) |
