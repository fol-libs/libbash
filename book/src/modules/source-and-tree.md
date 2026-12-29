# Source & Syntax Tree (`source`, `tree`)

The foundation of `libbash` consists of two low-level modules: `src/source/` for UTF-8 source text, spans, and line/column indexing, and `src/tree/` for the 114 syntax kinds, arena-backed CST, checkpointed builder, and debug dumper.

---

## The `source` Module (`src/source/`)

### Spans (`Span`)

A `source::Span` is a half-open byte range `[start, stop)` into a `Source`'s byte vector:

```fol
typ[exp] Span: rec = {
    start: int,
    stop: int,
};
```

| Function | Signature | Behavior |
| :--- | :--- | :--- |
| `span` | `(start: int, stop: int): Span` | Construct `{ start, stop }` |
| `span_empty` | `(pos: int): Span` | Zero-width span `{ start = pos, stop = pos }` |
| `span_len` | `(s: Span): int` | `.max(0, s.stop - s.start)` |
| `span_is_empty` | `(s: Span): bol` | `s.stop <= s.start` |
| `span_contains` | `(s: Span, offset: int): bol` | `s.start <= offset and offset < s.stop` |
| `span_cover` | `(a: Span, b: Span): Span` | Smallest span covering both `a` and `b` |
| `span_text` | `(s: Span): str` | Formatted as `"start..stop"` |

### Source Buffers and Line Indexing (`Source`, `Place`)

`source::Source` stores the raw UTF-8 bytes alongside a precomputed table of byte offsets where each 1-based line starts:

```fol
typ[exp] Source: rec = {
    bytes: vec[u8],
    starts: vec[int],
};

typ[exp] Place: rec = {
    line: int,
    column: int,
};
```

Key invariants:
- `starts` always begins with `0`, so even an empty source `""` has `line_count == 1` and `line_col(src, 0) == { line = 1, column = 1 }`.
- Every `\n` (byte `10`) pushes `i + 1` onto `starts`, so a trailing newline opens a final empty line (e.g., `"a\n"` has `starts = {0, 2}` and `line_count == 2`).
- `line_of` performs binary search over `starts` in `O(log L)` time.
- `line_col` counts **UTF-8 characters** (leading bytes `< 128` or `>= 192`), not raw bytes. For `"ééé x"`, offset `6` is line `1`, column `4`.
- `line_span` and `line_text` strip trailing `\n` (`10`) and `\r` (`13`) line terminators.
- `slice` and `span_slice` validate UTF-8 character boundaries via `is_boundary` and return `""` if either offset is out of range or cuts through a multi-byte UTF-8 sequence.

| Function | Signature | Behavior |
| :--- | :--- | :--- |
| `from_bytes` | `(bytes: vec[u8]): Source` | Build a `Source` and index line starts |
| `new_source` | `(text: str): Source` | Convert `str` to bytes and call `from_bytes` |
| `size` | `(src[bor]: Source): int` | Byte length of the source |
| `is_boundary` | `(bytes[bor]: vec[u8], pos: int): bol` | True at `0`, `len`, or any non-continuation UTF-8 byte |
| `slice` | `(src[bor]: Source, start: int, stop: int): str` | Safe UTF-8 slice, or `""` on invalid bounds |
| `span_slice` | `(src[bor]: Source, s: Span): str` | `slice(src, s.start, s.stop)` |
| `text_of` | `(src[bor]: Source): str` | Entire source as `str` |
| `line_count` | `(src[bor]: Source): int` | Number of indexed lines |
| `line_of` | `(src[bor]: Source, offset: int): int` | 1-based line number for a byte offset |
| `line_start` | `(src[bor]: Source, line: int): int` | Start byte offset of a 1-based line (clamped to end) |
| `line_col` | `(src[bor]: Source, offset: int): Place` | 1-based line and character column |
| `line_span` | `(src[bor]: Source, line: int): Span` | Span of a 1-based line excluding `\r`/`\n` |
| `line_text` | `(src[bor]: Source, line: int): str` | Text of a 1-based line excluding `\r`/`\n` |

### Byte and UTF-8 Helpers (`src/source/chars.fol`)

`src/source/chars.fol` exports low-level byte classification and buffer-writing helpers used by the lexer, parser, dumper, and formatter:

- **Inspection:** `byte_at(bytes, pos)` (returns `-1` out of range), `char_width(lead)` (`1..4`), `char_at(bytes, pos)` (decodes UTF-8 code point, `-1` at end, `65533` on truncated/invalid lead).
- **Classification:** `is_digit(c)`, `is_ascii_alpha(c)`, `is_space(c)` (ASCII whitespace + Unicode via `std::chars::is_space`), `is_name_start(c)` (ASCII alpha/`_` + Unicode alpha), `is_name_char(c)` (ASCII alnum/`_` + Unicode alnum).
- **Scanning & comparison:** `name_end(bytes, pos)` (end offset of a run of name characters), `range_is(bytes, start, stop, text)` (exact byte comparison without allocation).
- **Buffer building:** `push_range(out, bytes, start, stop)` and `push_text(out, text)`.

---

## The `tree` Module (`src/tree/`)

### Syntax Kinds (`src/tree/kind.fol`)

`tree` defines **114 integer syntax kinds**: token kinds occupy `0..72` and node kinds occupy `73..113` (starting at `SCRIPT = 73`).

#### Token Kinds (`0..72`)

- **Trivia (`0..3`):** `WHITESPACE` (0), `NEWLINE` (1), `COMMENT` (2), `LINE_CONTINUATION` (3).
  > Note: `tree::is_trivia(kind)` returns `true` for `WHITESPACE`, `COMMENT`, and `LINE_CONTINUATION`, and **`false` for `NEWLINE`**, because newlines are syntactically significant statement terminators and here-document triggers in shell grammar.
- **Word pieces (`4..24`):** `TEXT` (4), `ESCAPED` (5), `SINGLE_QUOTED` (6), `ANSI_C_QUOTED` (7), `DOUBLE_QUOTE` (8), `DOLLAR` (9), `DOLLAR_NAME` (10), `DOLLAR_SPECIAL` (11), `DOLLAR_BRACE` (12), `DOLLAR_PAREN` (13), `DOLLAR_PAREN_PAREN` (14), `PARAM_OP` (15), `L_BRACKET` (16), `R_BRACKET` (17), `BACKTICK` (18), `PROC_SUB_IN` (19), `PROC_SUB_OUT` (20), `TILDE` (21), `HEREDOC_TEXT` (22), `HEREDOC_END` (23), `UNKNOWN` (24).
- **Operators (`25..55`):**
  - Control: `AND_AND` (`&&`), `PIPE_PIPE` (`||`), `PIPE` (`|`), `PIPE_AMP` (`|&`), `SEMI` (`;`), `SEMI_SEMI` (`;;`), `SEMI_AMP` (`;&`), `SEMI_SEMI_AMP` (`;;&`), `AMP` (`&`), `L_PAREN` (`(`), `R_PAREN` (`)`), `R_PAREN_R_PAREN` (`))`), `L_BRACE` (`{`), `R_BRACE` (`}`), `L_BRACKET_BRACKET` (`[[`), `R_BRACKET_BRACKET` (`]]`).
  - Redirection (`41..52`): `LESS` (`<`), `GREAT` (`>`), `GREAT_GREAT` (`>>`), `LESS_GREAT` (`<>`), `LESS_AMP` (`<&`), `GREAT_AMP` (`>&`), `LESS_LESS` (`<<`), `LESS_LESS_DASH` (`<<-`), `LESS_LESS_LESS` (`<<<`), `GREAT_PIPE` (`>|`), `AMP_GREAT` (`&>`), `AMP_GREAT_GREAT` (`&>>`).
  - Assignment & negation: `EQUAL` (`=`), `PLUS_EQUAL` (`+=`), `BANG` (`!`).
- **Reserved words (`56..72`):** `IF`, `THEN`, `ELIF`, `ELSE`, `FI`, `WHILE`, `UNTIL`, `FOR`, `IN`, `DO`, `DONE`, `CASE`, `ESAC`, `FUNCTION`, `SELECT`, `TIME`, `COPROC`.

#### Node Kinds (`73..113`)

- **Lists & commands:** `SCRIPT` (73), `COMMAND_LIST` (74), `LIST_ITEM` (75), `AND_OR_LIST` (76), `PIPELINE` (77), `SIMPLE_COMMAND` (78), `ASSIGNMENT` (79), `ARRAY_VALUE` (80), `WORD` (81).
- **Substitutions, expansions & redirections:** `COMMAND_SUBSTITUTION` (82), `PROCESS_SUBSTITUTION` (83), `PARAMETER_EXPANSION` (84), `SUBSCRIPT` (85), `ARITHMETIC_EXPANSION` (86), `REDIRECT` (87), `HEREDOC_BODY` (88).
- **Compound commands & functions:** `FUNCTION_DEF` (89), `IF_COMMAND` (90), `ELIF_CLAUSE` (91), `ELSE_CLAUSE` (92), `WHILE_COMMAND` (93), `UNTIL_COMMAND` (94), `FOR_COMMAND` (95), `ARITH_FOR_COMMAND` (96), `SELECT_COMMAND` (97), `CASE_COMMAND` (98), `CASE_ITEM` (99), `CASE_PATTERN` (100), `SUBSHELL` (101), `GROUP` (102), `ARITH_COMMAND` (103), `COPROC_COMMAND` (104).
- **Extended tests (`[[ ... ]]`):** `COND_COMMAND` (105), `COND_OR` (106), `COND_AND` (107), `COND_NOT` (108), `COND_GROUP` (109), `COND_UNARY` (110), `COND_BINARY` (111), `COND_WORD` (112).
- **Error recovery:** `ERROR` (113).

#### Kind Classification Helpers

- `is_node(kind)` (`kind >= SCRIPT`), `is_token(kind)` (`kind < SCRIPT`)
- `is_word_piece(kind)` (`TEXT..TILDE` or `R_BRACE`)
- `is_redirect_operator(kind)` (`LESS..AMP_GREAT_GREAT`)
- `is_trivia(kind)` (`WHITESPACE`, `COMMENT`, or `LINE_CONTINUATION`)
- `is_heredoc_piece(kind)` (`HEREDOC_TEXT` or `HEREDOC_END`)
- `opens_paren(kind)` (`L_PAREN`, `DOLLAR_PAREN`, `DOLLAR_PAREN_PAREN`, `PROC_SUB_IN`, `PROC_SUB_OUT`)
- `kind_name(kind)` — PascalCase name used by `dump` and `tokens` (e.g., `"SimpleCommand"`, `"AndAnd"`)
- `static_text(kind)` — fixed spelling of operators and reserved words (`"&&"`, `"fi"`, etc.), or `""`
- `reserved_word(text)` — reserved word kind (`IF..COPROC`) or `-1`

### Reading and Traversing a `Tree` (`src/tree/lib.fol`)

Every node and token in `Tree` is identified by its integer index in `Tree.elems`:

| Operation | Signature | Description |
| :--- | :--- | :--- |
| `kind_of` | `(t[bor]: Tree, id: int): int` | Syntax kind of element `id` |
| `span_of` | `(t[bor]: Tree, id: int): source::Span` | Byte span `[start, stop)` of element `id` |
| `element_is_node` | `(t[bor]: Tree, id: int): bol` | `true` for interior nodes (`first >= 0`), `false` for tokens |
| `child_count` | `(t[bor]: Tree, id: int): int` | Number of direct children (`0` for tokens) |
| `child` | `(t[bor]: Tree, id: int, nth: int): int` | Element ID of the `nth` direct child |
| `children` | `(t[bor]: Tree, id: int): vec[int]` | All direct child IDs |
| `child_of` | `(t[bor]: Tree, id: int, kind: int): int` | First direct child matching `kind`, or `-1` |
| `nth_child_of` | `(t[bor]: Tree, id: int, kind: int, nth: int): int` | `nth` direct child matching `kind`, or `-1` |
| `children_of` | `(t[bor]: Tree, id: int, kind: int): vec[int]` | All direct children matching `kind` |
| `element_text` | `(t[bor]: Tree, id: int): str` | Exact source slice covered by element `id` |
| `tokens_under` | `(t[bor]: Tree, id: int): vec[int]` | All leaf token IDs beneath `id` in source order |
| `has_errors` | `(t[bor]: Tree, id: int): bol` | `true` if `id` or any descendant is `ERROR` or `UNKNOWN` |
| `reconstruct_bytes` | `(t[bor]: Tree): vec[u8]` | Concatenate bytes of every token under `t.root` |
| `reconstruct` | `(t[bor]: Tree): str` | Reconstructed source string |

### Constructing a Tree (`src/tree/builder.fol`)

`tree::Builder` constructs a `Tree` sequentially while maintaining an internal cursor `offset` over `source::Source`:

```fol
var[mut] b: libbash::tree::Builder = libbash::tree::new_builder(
    libbash::source::new_source("a&&b"),
    libbash::tree::SCRIPT,
);
var from: libbash::tree::Checkpoint = libbash::tree::checkpoint([bor]b);
libbash::tree::start_node([mut, bor]b, libbash::tree::PIPELINE);
libbash::tree::add_token([mut, bor]b, libbash::tree::TEXT, 1);
libbash::tree::finish_node([mut, bor]b);

// Retroactively wrap the previously built PIPELINE in an AND_OR_LIST
libbash::tree::start_node_at([mut, bor]b, from, libbash::tree::AND_OR_LIST);
libbash::tree::add_token([mut, bor]b, libbash::tree::AND_AND, 2);
libbash::tree::start_node([mut, bor]b, libbash::tree::PIPELINE);
libbash::tree::add_token([mut, bor]b, libbash::tree::TEXT, 1);
var t: libbash::tree::Tree = libbash::tree::build([mov]b);
```

Safety guarantees enforced by `Builder`:
- `add_token` clamps `start + length` to the source byte length so it can never overshoot.
- `finish_node` refuses to close the root frame (`frames.len <= 1`), so extra calls are harmless.
- `start_node_at` falls back to `start_node` if the frame depth or pending index no longer matches the checkpoint.
- `build` closes any remaining open frames and, if `b.offset < len(source.bytes)`, appends an `ERROR` node containing an `UNKNOWN` token covering the remaining bytes. Thus **any** `Tree` returned by `build` reconstructs the full input.

### Dumping a Tree (`src/tree/dump.fol`)

`tree::dump([bor]t)` renders a human-readable indented CST in the exact format of `onix-os/rune`:

```
Script@0..7
  CommandList@0..7
    ListItem@0..7
      SimpleCommand@0..7
        Word@0..4
          Text@0..4 "echo"
        Whitespace@4..5 " "
        Word@5..7
          Text@5..7 "hi"
```

Token text is quoted via `tree::push_quoted`, escaping `\"`, `\\`, `\n`, `\r`, `\t`, `\0`, control characters, non-ASCII spaces, and zero-width characters (`\u{hex}`), matching Rust's debug string formatting byte for byte.
