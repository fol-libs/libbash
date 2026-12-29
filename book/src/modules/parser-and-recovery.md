# Recursive Descent Parser & Recovery (`parse`)

The parser (`src/parse/`) consumes the token stream produced by `lex::lex_bytes` and builds a complete, lossless `tree::Tree` alongside a deduplicated, source-ordered `vec[diag::Diag]`.

## Public API (`src/parse/lib.fol`)

```fol
typ[exp] Parsed: rec = {
    tree: tree::Tree,
    errors: vec[diag::Diag],
};
```

| Export | Signature | Description |
| :--- | :--- | :--- |
| `parse` | `pro[exp] parse(text: str): Parsed` | Parse a UTF-8 `str` |
| `parse_bytes` | `pro[exp] parse_bytes(bytes: vec[u8]): Parsed` | Parse a UTF-8 `vec[u8]` |
| `is_clean` | `fun[exp] is_clean(parsed[bor]: Parsed): bol` | `true` when `.len(parsed.errors) == 0` |
| `completeness` | `fun[exp] completeness(parsed[bor]: Parsed): int` | `diag::COMPLETE`, `diag::UNFINISHED`, or `diag::INVALID` |

## Token Stream & Reserved Words (`src/parse/cursor.fol`)

Before parsing begins, `new_parser` computes two parallel tables over the lexed tokens:
- `starts: vec[int]` — byte start offset of every token, plus a sentinel entry at `starts[count] == source_len`.
- `words: vec[int]` — for each `TEXT` token, the reserved-word kind it spells (`IF..COPROC`, `BANG`, `L_BRACE`, `R_BRACE`, `L_BRACKET_BRACKET`, `R_BRACKET_BRACKET`), or `-1`.

A token is recognized as a reserved word (`at_keyword` / `next_keyword`) **only** when:
1. The parser is in a grammatical position that expects a keyword, and
2. `not word_goes_on(p, index)` — the token is not glued to another word piece or `LINE_CONTINUATION`. Thus `if true; then echo if; fi` parses the first `if` as `IF` and the argument `if` as a plain `WORD`, and `iffy` is never mistaken for `if`.

### Trivia and Here-Document Skipping

`skippable(kind)` returns `true` for `tree::is_trivia(kind)` (`WHITESPACE`, `COMMENT`, `LINE_CONTINUATION`) **and** `tree::is_heredoc_piece(kind)` (`HEREDOC_TEXT`, `HEREDOC_END`). Whenever the parser peeks or consumes a significant token (`bump`, `bump_as`, `start`, `mark`), all preceding skippable tokens are emitted into the active node (or left outside a newly opened node) via `skip_trivia`.

Because `start(p, kind)` calls `skip_trivia(p)` *before* `tree::start_node`, leading whitespace and comments sit outside the node, while `open(p, kind)` opens a node immediately at the cursor (used inside words where adjacency matters).

## Grammar Coverage

### Lists, And-Or Chains, and Pipelines (`src/parse/command.fol`)

- **`SCRIPT`** contains one or more `COMMAND_LIST` nodes (and any top-level `ERROR` recovery nodes).
- **`COMMAND_LIST`** holds zero or more `LIST_ITEM` nodes separated by optional newlines.
- **`LIST_ITEM`** wraps an `and_or` expression plus an optional terminator (`;`, `&`, or `\n`).
- **`AND_OR_LIST`** wraps chains joined by `&&` or `||` using a `tree::Checkpoint`—a lone pipeline or command gets no `AND_OR_LIST` wrapper.
- **`PIPELINE`** handles repeated `!` negations and a single `time` prefix in any order (`! time a | b`, `! ! false`), plus commands joined by `|` or `|&`. Again, a bare command with no prefix and no pipe gets no `PIPELINE` wrapper. A `!` appearing after a pipe (`a | ! b`) is diagnosed as ``"`!` can only negate a whole pipeline, and only at its head"``.
- **Trailing joining operators** (`a &&`, `a |`, `a ||`): if EOF is reached after skipping newlines, `joining_operator` records ``"this `<op>` has nothing after it"`` with `unfinished = true`.

### Simple Commands, Assignments & Declarations (`src/parse/command.fol`, `src/parse/assign.fol`)

`SIMPLE_COMMAND` accepts interleaved `REDIRECT`, `ASSIGNMENT`, and `WORD` children:

- **Prefix assignments** (`x=1 y+=2 cmd arg`) are recognized until the command name is seen.
- **Declaration builtins** (`declare`, `typeset`, `local`, `export`, `readonly`) keep `assigns = true` after the command name so `declare -a w=(if then fi)` and `local x=(1 [2]=3) y+=z` parse subsequent arguments as `ASSIGNMENT` / `ARRAY_VALUE` nodes rather than compound keywords or plain words.
- **Token slicing for assignments**: the lexer emits `x=1` or `a[0]+=val` as a single `TEXT` token. `assignment` slices that token in place using `bump_slice` and `end_token` into:
  - variable name (`TEXT`)
  - optional `SUBSCRIPT` (`L_BRACKET`, content, `R_BRACKET`) — whether from a single `TEXT` token (`a[0]=x`) or multi-token lexer `MODE_SUBSCRIPT` (`a[$i]=x`)
  - operator (`EQUAL` or `PLUS_EQUAL`)
  - value: either an `ARRAY_VALUE` (`(...)`), a `WORD` (continuing across adjacent word pieces), or an empty `WORD` (for `x=`).

### Function Definitions (`src/parse/assign.fol`)

`FUNCTION_DEF` accepts both POSIX and Bash forms:
- `name() compound_command` (checking that `name` contains no `=`, so `x=()` parses as an empty array assignment, not a function).
- `function name [()] compound_command`.

### Redirections (`src/parse/redirect.fol`)

`REDIRECT` accepts:
- An optional touching file-descriptor prefix: either all ASCII digits (`2>&1`, `10<in`) or a braced variable/array element (`{fd}>f`, `{a[1]}<f`) with no whitespace between prefix and operator.
- Any of the 12 redirection operators (`LESS`..`AMP_GREAT_GREAT`).
- A target `WORD` (missing targets report `"this redirection does not say what to redirect to"`).

Compound commands call `trailing_redirects(p)` before `finish(p)`, so redirections written after `fi`, `done`, `esac`, `}`, `)`, `]]`, or `))` belong directly inside the compound node.

### Compound Commands (`src/parse/compound.fol`, `src/parse/coproc.fol`)

| Construct | Node Kind | Notes |
| :--- | :--- | :--- |
| `if ... then ... [elif ... then ...] [else ...] fi` | `IF_COMMAND`, `ELIF_CLAUSE`, `ELSE_CLAUSE` | Skips `fi` check if `then` was missing |
| `while ... do ... done` / `until ... do ... done` | `WHILE_COMMAND` / `UNTIL_COMMAND` | Condition list + `do` body |
| `for name [in words...] ; do ... done` | `FOR_COMMAND` | Also accepts `{ ... }` brace body when separated by `;` or `\n` |
| `for ((...)) ; do ... done` | `ARITH_FOR_COMMAND` | Also accepts `{ ... }` brace body (with or without separator) |
| `select name [in words...] ; do ... done` | `SELECT_COMMAND` | Shares `loop_header` with `for` (including `{ ... }` body) |
| `case word in [ ( ] pat \| pat ) list [;; \| ;& \| ;;&] ... esac` | `CASE_COMMAND`, `CASE_ITEM`, `CASE_PATTERN` | Last arm may omit its terminator |
| `( list )` | `SUBSHELL` | Pushes `R_PAREN` onto `p.guards` |
| `{ list }` | `GROUP` | Closed by `R_BRACE` |
| `(( expr ))` | `ARITH_COMMAND` | Disambiguated against nested subshells via `double_parens_close_together` |
| `coproc [NAME] command` | `COPROC_COMMAND` | `NAME` is consumed only when followed by a compound command (`{`, `(`, `[[`, `if`, `while`, `until`, `for`, `case`, `select`) |

### Extended Tests `[[ ... ]]` (`src/parse/cond.fol`)

`COND_COMMAND` parses the full precedence hierarchy inside `[[ ... ]]`:

1. `COND_OR` (`||`) — lowest precedence
2. `COND_AND` (`&&`)
3. `COND_NOT` (`!`, right-recursive, guarded by `MAX_NEST`)
4. Primary:
   - `COND_GROUP`: `( cond_or )`
   - `COND_UNARY`: all 26 Bash unary flags (`-a`, `-b`, `-c`, `-d`, `-e`, `-f`, `-g`, `-h`, `-k`, `-p`, `-r`, `-s`, `-t`, `-u`, `-w`, `-x`, `-z`, `-n`, `-o`, `-v`, `-R`, `-G`, `-L`, `-N`, `-O`, `-S`) followed by a word
   - `COND_BINARY`: `COND_WORD` + binary operator (`<`, `>`, `=`, `==`, `!=`, `=~`, `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge`, `-ef`, `-nt`, `-ot`) + right `COND_WORD`
   - Bare `COND_WORD`: a single word test

For `=~`, `right_operand` keeps parenthesized regex groups, spaces inside them, and `|` pipes inside the right-hand `COND_WORD`, while stopping at an unmatched `)` belonging to an enclosing `COND_GROUP`. Newlines are allowed where Bash permits them (after `[[`, `&&`, `||`, `!`, `(`, unary/binary expressions, and before `]]`), while rejecting invalid breaks like `[[ a\n]]` or `[[ x\n== x ]]`.

### Words & Embedded Substitutions (`src/parse/word.fol`)

`word` gathers every contiguous `is_word_piece` and `LINE_CONTINUATION` token into a `WORD` node. Embedded constructs recursively build structured child nodes:
- `$(...)` and `` `...` `` -> `COMMAND_SUBSTITUTION` (contains a full `COMMAND_LIST`, guarded by `R_PAREN` or `BACKTICK`)
- `<(...)` and `>(...)` -> `PROCESS_SUBSTITUTION` (contains a full `COMMAND_LIST`, guarded by `R_PAREN`)
- `$((...))` -> `ARITHMETIC_EXPANSION`
- `${...}` -> `PARAMETER_EXPANSION` (with nested `SUBSCRIPT` nodes and recursive `word_piece` inside operands)

## Error Recovery Strategy

The parser guarantees forward progress and minimal cascade errors through four mechanisms:

1. **Enclosing Guards (`p.guards`)**: constructs like `SUBSHELL`, `COMMAND_SUBSTITUTION`, and `PROCESS_SUBSTITUTION` push their closing token (`R_PAREN` or `BACKTICK`) onto `p.guards`. Both `command_list_until` and `recover` refuse to consume a guarded token, preventing a stray error inside `$(if)` from swallowing the closing `)`.
2. **Synchronization in `recover`**: when a command cannot start at the current token, `recover` wraps the offending token in an `ERROR` node and advances until EOF, the active `closer`, a statement separator (`;`, `&`, `\n`), a body-closing reserved word (`fi`, `done`, `esac`, `then`, `elif`, `else`, `do`, `}`), or an active guard.
3. **Opener-Anchored Unclosed Diagnostics**: `expect_keyword` and `unclosed` report missing closers at the **opener's** byte span without consuming the unexpected token, so surrounding constructs continue parsing cleanly.
4. **Merger & Deduplication (`report_unclosed` + `settle_errors`)**:
   - After parsing finishes, `report_unclosed` converts remaining lexer `unclosed` entries into diagnostics *only* if no parser error already points at that opener offset.
   - `settle_errors` stably sorts all findings by `span.start` and drops repeated reports with the same `(opener.start, message)`.
5. **Depth Guards**: `MAX_DEPTH = 96` (command lists) and `MAX_NEST = 1000` (commands, `!`, and nested word expansions) cap recursion and emit `"this is nested too deeply to parse"`.
