# Mode-Stack Lexer (`lex`)

The lexer (`src/lex/`) transforms raw shell bytes into a flat vector of `(kind, length)` tokens whose lengths strictly sum to the input length, together with a sorted list of constructs left unclosed at EOF.

## Public API

```fol
typ[exp] Lexed: rec = {
    kind: int,
    length: int,
};

typ[exp] Unclosed: rec = {
    opener: str,
    start: int,
};

typ[exp] Lexing: rec = {
    tokens: vec[Lexed],
    unclosed: vec[Unclosed],
};

typ[exp] Enclosed: rec = {
    kind: int,
    length: int,
};
```

| Export | Signature | Description |
| :--- | :--- | :--- |
| `lex` | `pro[exp] lex(text: str): Lexing` | Lex a UTF-8 `str` |
| `lex_bytes` | `pro[exp] lex_bytes(bytes: vec[u8]): Lexing` | Lex a raw UTF-8 `vec[u8]` |
| `enclosed` | `pro[exp] enclosed(text: str): Enclosed` | Find where a construct opening at byte `0` closes |
| `starts_operator` | `fun[exp] starts_operator(c: int): bol` | True for `;`, `&`, `|`, `<`, `>`, `(`, `)` |

### Bounded Construct Scanning with `lex::enclosed`

`lex::enclosed(text)` runs the lexer incrementally starting from byte `0` and stops as soon as the mode stack returns to depth `1` (the root mode). It returns `{ kind = opening_token_kind, length = bytes_consumed }`, or `{ kind = -1, length = 0 }` if `text` does not start an enclosed construct or never closes it.

This handles arbitrarily nested shell syntax inside substitutions without scanning past the closer:

- `"$(a) b"` -> `{ kind = DOLLAR_PAREN, length = 4 }`
- `"$((1))x"` -> `{ kind = DOLLAR_PAREN_PAREN, length = 6 }`
- `"${x:-y}z"` -> `{ kind = DOLLAR_BRACE, length = 7 }`
- `"$((cd /) ; pwd)"` -> `{ kind = DOLLAR_PAREN, length = 15 }` (disambiguated as command substitution containing a subshell, not arithmetic)
- `"$(cat <<EOF\nDon't ) \"\nEOF\n)"` -> `{ kind = DOLLAR_PAREN, length = 27 }`
- `"$(case a in a) echo;; esac)"` -> `{ kind = DOLLAR_PAREN, length = 27 }`
- `"$([[ a =~ (b| c) ]])"` -> `{ kind = DOLLAR_PAREN, length = 20 }`

## The Ten-Mode Stack

Shell lexical rules change drastically depending on context. `Lexer` maintains an explicit stack (`modes: vec[Mode]`) seeded with `MODE_NORMAL`:

| Mode | Triggered By | Closed By | Unclosed Opener Reported |
| :--- | :--- | :--- | :--- |
| `MODE_NORMAL` | Root (never popped) | — | — |
| `MODE_DOUBLE_QUOTED` | `"` or `$"` (outside `"..."`) | `"` | `"\""` |
| `MODE_BRACE` | `${` | `}` | `"${"` |
| `MODE_ARITHMETIC` | `$((` or command-position `((` | `))` (or single `)`) | `"(("` or `"$(("` |
| `MODE_COMMAND_SUB` | `$(`, `<(`, `>(` | `)` at `depth == 0` and `cases == 0` | `"$("` |
| `MODE_BACKTICK` | `` ` `` | `` ` `` | ``"`"`` |
| `MODE_EXTGLOB` | `?(`, `*(`, `+(`, `@(`, or non-negating `!(` | matching `)` | `"("` |
| `MODE_COND` | `[[` in command position | `]]` as standalone word (or enclosing `)` or `` ` ``) | *(reported by parser)* |
| `MODE_REGEX` | Token after `=~` inside `[[ ]]` | unparenthesized space/newline/`;`/`&`/`<`/`>`/`)` | `"("` (if parens unclosed) |
| `MODE_SUBSCRIPT` | `[` after assignment name whose plain run does not close `]` | matching `]` | `"["` |

Single quotes (`'...'`) and ANSI-C quotes (`$'...'`) are scanned in a single token (`SINGLE_QUOTED` / `ANSI_C_QUOTED`) and record `'` or `$'` directly in `unclosed` if EOF is reached before the closing `'`.

Notice one deliberate coordination rule: if `MODE_COND` (`[[`) is still open at EOF, `lex_bytes` does **not** add it to `unclosed` because the parser's `cond_command` reports `"this `[[` was never closed"` with `expected = [R_BRACKET_BRACKET]`.

## Context Tracking (`src/lex/position.fol`)

Unlike a stateless tokenizer, shell lexing must know where in a command it sits. The lexer tracks:

- **`at_word_start`**: governs comments (`#` only starts a `COMMENT` at word start; `echo a#b` is a single `TEXT` token) and tilde expansion (`~` only emits `TILDE` at word start; `a~b` is `TEXT`). A `LINE_CONTINUATION` (`\\\n`) leaves `at_word_start` unchanged so `ab\\\n#c` stays one word.
- **`continues_word`**: set when closing `$(...)`, `<(...)`, `>(...)`, or `$((...))` (but **not** arithmetic commands `((...))`) so immediately following characters like `echo $((1))#x` remain part of the same word rather than starting a comment.
- **`command_can_start` & `pattern_next`**: updated after operators (`;`, `&&`, `||`, `|`, `|&`, `&`, `(`, `)`, newlines) and command-introducer keywords (`{`, `!`, `do`, `if`, `then`, `else`, `elif`, `time`, `while`, `until`, `coproc`), and after `in`, `;;`, `;&`, `;;&`. These decide whether `[[` enters `MODE_COND`, whether `((` enters `MODE_ARITHMETIC`, and whether `!(` is a negated subshell (`!(echo hi)`) or an extglob (`case y in !(x)) ;; esac`).
- **`for_next`**: set after command-position `for`, allowing `for ((i=0; i<3; i++))` to enter `MODE_ARITHMETIC`.
- **`assign_ok` & `word_assigns`**: track whether an assignment is legal at the current word position (at command start and immediately after another assignment, saved/restored across `$(...)` and `` `...` ``), enabling `MODE_SUBSCRIPT` for complex array subscripts like `a[$i]=x` and `a[ $i ]=s` while leaving `echo a[ 1 ]=x` untouched.

## Detailed Lexical Rules

### Operators (`src/lex/operator.fol`)

Operators are matched longest-first:
- Process substitutions `<(` (`PROC_SUB_IN`) and `>(` (`PROC_SUB_OUT`) push `MODE_COMMAND_SUB`.
- `;` family: `;;&`, `;;`, `;&`, `;`.
- `&` family: `&>>`, `&&`, `&>`, `&`.
- `|` family: `||`, `|&`, `|`.
- `<` family: `<<-`, `<<<`, `<<`, `<>`, `<&`, `<`.
- `>` family: `>>`, `>&`, `>|`, `>`.
- Parentheses: `(`, `)`.

### Quotes and Escapes (`src/lex/word.fol`, `src/lex/expand.fol`)

- **Single quotes (`'...'`)**: verbatim until the next `'`; no escapes.
- **Double quotes (`"..."`)**: `DOUBLE_QUOTE` tokens wrap `TEXT`, `ESCAPED`, `DOLLAR*`, and `BACKTICK` pieces. Inside `"..."`, `\` only forms an `ESCAPED` token before `$`, `` ` ``, `"`, `\`, or `\n`; other backslashes (like `\d`) remain `TEXT`. Also, `$'` and `$"` are inert inside double quotes (`"$'a'"` lexes as `DoubleQuote`, `Dollar`, `Text['a']`, `DoubleQuote`).
- **ANSI-C quotes (`$'...'`)**: emitted as a single `ANSI_C_QUOTED` token; a backslash protects the following character (including `\'`).
- **Localized strings (`$"..."`)**: outside double quotes, `$"` emits `DOUBLE_QUOTE` and pushes `MODE_DOUBLE_QUOTED`.

### Parameter Expansions (`MODE_BRACE`, `src/lex/expand.fol`)

`MODE_BRACE` uses a four-stage state machine to distinguish prefix operators, names, subscripts, and operand operators:

1. `STAGE_START`: leading `#` or `!` emits `PARAM_OP` (e.g., `${#x}`, `${!ref}`); a name advances to `STAGE_NAME`.
2. `STAGE_NAME`: `[` emits `L_BRACKET` and enters `STAGE_SUBSCRIPT`; parameter operators (`:-`, `:=`, `:?`, `:+`, `:`, `##`, `#`, `%%`, `%`, `^^`, `^`, `,,`, `,`, `//`, `/#`, `/%`, `/`, `-`, `=`, `?`, `+`) emit `PARAM_OP` and enter `STAGE_OPERAND`.
3. `STAGE_SUBSCRIPT`: reads subscript tokens until `]` (`R_BRACKET`), returning to `STAGE_NAME`.
4. `STAGE_OPERAND`: all remaining characters are lexed as ordinary `word_piece` tokens until `}` (`R_BRACE`), so `${x:-/tmp}` stops recognizing `PARAM_OP` once past `:-`.

### Arithmetic vs. Subshells (`arithmetic_ahead`)

Whenever the lexer sees `$((` or command-position / `for`-header `((`, `arithmetic_ahead` scans forward (skipping backslashes and quoted runs) counting parenthesis depth:
- If the two opening parentheses close with two **adjacent** `))` characters (or never balance before EOF), it enters `MODE_ARITHMETIC` (for command `((`, `depth` starts at `-1` so the second `(` is emitted as a separate `L_PAREN` token, matching `onix-os/rune`).
- Otherwise (e.g., `$((cd /) ; pwd)` or `((echo a; echo b) | cat)`), it falls back to `DOLLAR_PAREN` / `L_PAREN` so the parser reads a nested subshell.

### Command Substitution & `case` Balancing

Inside `MODE_COMMAND_SUB`, the lexer tracks both nested `(` (`depth`) and open `case ... esac` blocks (`cases`). A `)` closes the command substitution only when `depth == 0 and cases == 0`. That way `$(case a in a) echo;; esac)` does not prematurely close on the pattern's `)`.

### Extended Tests & Regex Operands (`src/lex/cond.fol`)

Inside `MODE_COND` (`[[ ... ]]`):
- The lexer tracks `term` (whether a primary/negation can start) so `[[ !(a == a) ]]` treats `!(` as negation + group rather than an extglob, whereas `[[ ab == !(x) ]]` lexes `!(x)` as an extglob.
- Seeing `=~` as a standalone word sets `regex = true`. The next non-blank token enters `MODE_REGEX`, where spaces, `;`, `&`, `\n`, and `#` inside parenthesized groups `(...)` stay part of the regex `TEXT` token until parenthesis depth returns to `0` and a regex delimiter is reached.
- An unclosed `[[` inside `$(...)` or `` `...` `` yields to the enclosing closer (`)` or `` ` ``) so it cannot swallow the rest of the script.

### Here-Documents & Delimiter Unquoting (`src/lex/heredoc.fol`, `src/lex/unquote.fol`)

When `<<` (`LESS_LESS`) or `<<-` (`LESS_LESS_DASH`) is emitted:
1. `expect_delimiter` arms delimiter collection.
2. Subsequent word pieces (after optional whitespace) accumulate in `delimiter_text` until a non-word-piece token arrives.
3. `unquote` strips shell quoting (`\`, `'...'`, `"..."`, `$'...'` including octal/hex/simple escapes, `$"..."`), recording both the unquoted delimiter bytes and `quoted: bol` (whether any quoting was present), and queues a `Heredoc` entry.
4. On the next `NEWLINE`, `take_heredoc_bodies` reads every queued here-document body in order:
   - For unquoted delimiters, lines ending in an unescaped `\` are joined with the next line before checking against the delimiter (per POSIX/Bash).
   - For `<<-`, leading tab bytes (`0x09`) are stripped before comparing against the delimiter.
   - Inside backticks (`` `...` ``), a closing `` ` `` immediately following the delimiter on the same line terminates the body without consuming the backtick.
   - Each body emits `HEREDOC_TEXT` and (if closed) `HEREDOC_END`. If EOF arrives first, `unclosed` records `("<<", doc.opened)`.

### Assignment Subscripts (`src/lex/subscript.fol`)

When `assign_ok` is true and a word starts with `name[` whose plain text run would leave `[` unclosed (such as `a[$i]=x` or `a[ $i ]=s`), `subscript_name` emits the `name` as `TEXT`, then `open_subscript_bracket` emits `L_BRACKET` and pushes `MODE_SUBSCRIPT`. Inside `MODE_SUBSCRIPT`, brackets nest and quoting/expansions work normally until the matching `]` pops the mode, allowing the parser to recognize `=` or `+=` right after `]`.
