# Lossless Formatter (`format`)

The `format` module (`src/format/`) implements a conservative, trivia-only shell formatter. It rewrites **only** inter-token whitespace, indentation, and statement separators—leaving words, quotes, parameter/arithmetic expansions, `[[ ... ]]` tests, `(( ... ))` expressions, comments, and here-document bodies untouched.

## Public API (`src/format/lib.fol`)

```fol
typ[exp] Options: rec = {
    indent: str,
};
```

| Export | Signature | Description |
| :--- | :--- | :--- |
| `default_options` | `fun[exp] default_options(): Options` | `{ indent = "    " }` (4 spaces) |
| `format` | `pro[exp] format(text: str): str / vec[diag::Diag]` | Parse and format with default options; reports `parsed.errors` if not clean |
| `format_with` | `pro[exp] format_with(text: str, options: Options): str / vec[diag::Diag]` | Parse and format with custom `Options`; reports `parsed.errors` if not clean |
| `format_tree` | `pro[exp] format_tree(t[bor]: tree::Tree, options: Options): str` | Format an already-built `Tree` unconditionally (`ERROR` nodes are copied verbatim) |

`format` and `format_with` **refuse** to format any script with findings (`not parse::is_clean([bor]parsed)`), reporting the full `vec[diag::Diag]` so broken scripts are never silently rewritten.

## Formatting Rules & Style

### Indentation & Line Breaks
- **Block compounds** (`if`/`elif`/`else`/`fi`, `while`/`until`/`do`/`done`, `for`/`select`, `case`/`esac`):
  - `then` and `do` are placed on the header line (`if a; then`, `while a; do`, `for i in 1 2; do`).
  - Body lists are laid out one statement per line (`LAYOUT_BLOCK`), indented by one `options.indent` unit.
  - Blank lines inside scripts and bodies are collapsed to at most **one** blank line; leading and trailing blank lines are removed.
  - Empty or whitespace-only scripts format to `""`. Non-empty scripts end with a single `\n` (unless open-ended due to a trailing `\` or pending here-document).
- **Brace groups (`{ ... }`), subshells (`( ... )`), functions, and `case` arms**:
  - Written on one line -> kept inline (`LAYOUT_INLINE`) with spaces inside brackets: `{ a; b; }`, `( a && b )`, `f() { a; }`, `a|b) one ;;`.
  - Written across multiple lines, or containing a block compound (`if`, `while`, `for`, `case`, `function`) -> automatically expanded to multi-line block layout (e.g., `(while a; do b; done) | c` expands to a multi-line subshell).
  - Nested subshells stay spaced apart (`( ( echo x ) )`) so they can never merge into an arithmetic command `((...))`.
- **Pipelines, `&&`/`||` chains, and line continuations**:
  - Single-line chains get single spaces around operators (`a | b`, `a && b`).
  - Author-written line breaks after `&&`, `||`, `|`, `|&` are preserved and continuation lines are indented by one level.
  - Explicit `\\\n` continuations between arguments are kept and subsequent lines indented.
- **Redirections**:
  - Normalized with no space between descriptor, operator, and target (`echo a >out.txt`, `echo a 2>&1`, `echo a >>log`, `read x <in`), **except** when the target begins with a shell operator byte (such as process substitution `echo a > >(tee log)`), where a single space is inserted to prevent welding tokens together.
- **Comments**:
  - Trailing comments stay trailing on the same line (`echo a # why`), and standalone comments stay on their own line. Trailing whitespace inside a comment is trimmed.
- **Here-documents**:
  - Bodies (`HEREDOC_TEXT` and `HEREDOC_END`) are emitted verbatim starting in column 0 via `verbatim_block`, never indented or modified.
- **Verbatim constructs**:
  - Quoted strings (`'...'`, `"..."`, `$'...'`), `[[ ... ]]` tests, `(( ... ))` arithmetic commands, `$(...)` substitutions, and `${...}` expansions are copied byte for byte.

## Formatter Invariants

Every test case in `test/formatter.fol` and every clean script in `test/sweeps.fol` and `test/corpus.fol` asserts three strict invariants:

1. **Valid output:** re-parsing the formatted output always succeeds cleanly (`format(once)` never refuses).
2. **Idempotence:** `format(format(s)) == format(s)`.
3. **Tree-shape preservation:** stripping separators (`WHITESPACE`, `COMMENT`, `LINE_CONTINUATION`, `NEWLINE`, `SEMI`), the sequence of node kinds and non-separator token texts (`outline(once)`) equals `outline(before)`.

## Intentional Fixes Over Rust `onix-os/rune`

While `libbash`'s lexer, parser, and diagnostics maintain byte-for-byte parity with `onix-os/rune`, the formatter intentionally improves upon `onix-os/rune` in eight cases where the Rust formatter altered or broke valid shell scripts:

1. **No `;` after `&`**: backgrounded statements already terminate without a semicolon (`{ a & b; }`, `if a & then`, not `{ a &; b; }`).
2. **Keep trailing commands on a here-document header line**: `cat <<E; echo hi` stays on one line while `f.awaiting` is true—splitting after `;` would push `echo hi` into the here-document body.
3. **No stray `;` after comments or here-documents in headers**: `if a # why\nthen` and `if cat <<E\nx\nE\nthen` emit `then` on its own line without inserting a leading `;`.
4. **Keep `;` after lone `!` before a closer**: `(!;)` formats as `( ! ; )` and `case a in a) !; ;; esac` formats as `a) ! ; ;;` so `!` does not try to negate `)` or `;;`.
5. **Keep `function f` subshell body on its own line**: `function g\n( a )` stays multi-line when `()` is absent, because `function g ( a )` on one line would parse `(` as the start of `g()`.
6. **Do not split unseparated statements**: statements with no terminator or newline between them (`is_unseparated`) stay separated by a space (or nothing) rather than being split onto new lines.
7. **Preserve tight backslash-newline joins**: when a `\\\n` has no whitespace on either side (`joins_halves`), such as `export x=\\\ny` or `{ a; } >f 2\\\n>&1`, it is copied verbatim instead of inserting spaces (`x= y`).
8. **No trailing newline on open-ended scripts**: a script ending in an unescaped bare `\` (`a \`) or a here-document with no body yet (`a <<E`) receives no trailing `\n`, which would otherwise turn the `\` into a line continuation or alter the pending here-document.
