# Typed Syntax Tree View (`ast`)

The `ast` module (`src/ast/`) provides a zero-allocation, typed query API over `tree::Tree`. Instead of materializing a second AST, every function borrows the CST (`t[bor]: tree::Tree`) and operates directly on integer element IDs (`int`), returning `-1` whenever a requested child or attribute is absent.

## Scripts, Lists, Chains, and Pipelines (`src/ast/lib.fol`)

### Navigating Scripts & Statements

| Function | Signature | Description |
| :--- | :--- | :--- |
| `script` | `(t[bor]: tree::Tree): int` | The root's `COMMAND_LIST` ID, or `-1` |
| `items` | `(t[bor]: tree::Tree, list: int): vec[int]` | All `LIST_ITEM` children of a `COMMAND_LIST` |
| `script_items` | `(t[bor]: tree::Tree): vec[int]` | Shorthand for `items(t, script(t))` |
| `list_of` | `(t[bor]: tree::Tree, id: int): int` | First `COMMAND_LIST` child (groups, subshells, `else`, `case` arms, substitutions), or `-1` |
| `command_of` | `(t[bor]: tree::Tree, id: int): int` | First single command child (`SIMPLE_COMMAND`, `FUNCTION_DEF`, or compound), or `-1` |
| `word_of` | `(t[bor]: tree::Tree, id: int): int` | First `WORD` child (command name, redirect target, `case` subject, function/coproc name, assignment value), or `-1` |
| `and_or_of` | `(t[bor]: tree::Tree, item: int): int` | The `AND_OR_LIST` child of a `LIST_ITEM`, or `-1` |
| `pipeline_of` | `(t[bor]: tree::Tree, item: int): int` | The `PIPELINE` child of a `LIST_ITEM`, or `-1` |
| `terminator` | `(t[bor]: tree::Tree, item: int): int` | `SEMI`, `AMP`, `NEWLINE`, or `-1` at the end of a list |
| `is_background` | `(t[bor]: tree::Tree, item: int): bol` | `true` when `terminator(t, item) == tree::AMP` |

### Kind Predicates

- `is_command(kind)` — `SIMPLE_COMMAND`, `FUNCTION_DEF`, or `is_compound(kind)`
- `is_compound(kind)` — `IF_COMMAND`, `WHILE_COMMAND`, `UNTIL_COMMAND`, `FOR_COMMAND`, `ARITH_FOR_COMMAND`, `SELECT_COMMAND`, `CASE_COMMAND`, `SUBSHELL`, `GROUP`, `ARITH_COMMAND`, `COPROC_COMMAND`, or `COND_COMMAND`
- `is_loop(kind)` — `WHILE_COMMAND` or `UNTIL_COMMAND`
- `is_for(kind)` — `FOR_COMMAND`, `ARITH_FOR_COMMAND`, or `SELECT_COMMAND`

### And-Or Chains & Pipelines

```fol
typ[exp] Branch: rec = {
    operator: int,
    command: int,
};
```

- `branches(t, chain)` returns every side of an `AND_OR_LIST` paired with the operator preceding it (`-1` for the first branch, `tree::AND_AND` or `tree::PIPE_PIPE` for subsequent ones). Each `.command` is either a single command or a `PIPELINE`.
- `is_negated(t, pipeline)` counts direct `BANG` children and returns `true` when the count is odd (`! ! false` cancels out to `false`; `! ! ! true` is `true`).
- `is_timed(t, pipeline)` returns `true` when the pipeline has a `TIME` child.
- `pipeline_commands(t, pipeline)` returns all command nodes in the pipeline in source order.

## Simple Commands, Assignments & Redirections (`src/ast/command.fol`)

### Simple Commands

- `assignments(t, command)` — all `ASSIGNMENT` children of a command
- `words(t, id)` — all `WORD` children of a command, array value, or `for` header
- `arguments(t, command)` — all `WORD` children after the command name (drops the first word)
- `redirects(t, command)` — all `REDIRECT` children attached to a simple or compound command

### Assignments

| Function | Signature | Description |
| :--- | :--- | :--- |
| `assignment_name` | `(t[bor]: tree::Tree, assignment: int): str` | Variable name (`""` if missing) |
| `assignment_operator` | `(t[bor]: tree::Tree, assignment: int): int` | `tree::EQUAL`, `tree::PLUS_EQUAL`, or `-1` |
| `is_appending` | `(t[bor]: tree::Tree, assignment: int): bol` | `true` for `+=` |
| `array_of` | `(t[bor]: tree::Tree, assignment: int): int` | `ARRAY_VALUE` child, or `-1` (query elements via `ast::words`) |
| `subscript_of` | `(t[bor]: tree::Tree, id: int): int` | `SUBSCRIPT` child (works on assignments and `${a[i]}`), or `-1` |
| `subscript_text` | `(t[bor]: tree::Tree, subscript: int): str` | Text inside `[...]` with outer brackets stripped |

Scalar assignment values are accessed with `ast::word_of(t, assignment)`.

### Redirections

| Function | Signature | Description |
| :--- | :--- | :--- |
| `redirect_operator` | `(t[bor]: tree::Tree, redirect: int): int` | Operator token kind (`LESS`..`AMP_GREAT_GREAT`), or `-1` |
| `descriptor` | `(t[bor]: tree::Tree, redirect: int): int` | Numeric file descriptor prefix (e.g., `2` for `2>&1`), or `-1` if omitted or exceeding 32-bit unsigned range (`4294967295`) |
| `descriptor_variable` | `(t[bor]: tree::Tree, redirect: int): str` | Name inside `{name}>file` (e.g., `"fd"`, `"a[1]"`), or `""` |
| `is_heredoc` | `(t[bor]: tree::Tree, redirect: int): bol` | `true` for `LESS_LESS` (`<<`) or `LESS_LESS_DASH` (`<<-`) |

The redirection target word is retrieved with `ast::word_of(t, redirect)`.

## Compound Commands (`src/ast/compound.fol`)

| Construct | Accessors |
| :--- | :--- |
| `IF_COMMAND` | `condition(t, id)`, `then_branch(t, id)`, `elif_clauses(t, id)`, `else_branch(t, id)` |
| `ELIF_CLAUSE` | `condition(t, clause)`, `then_branch(t, clause)` |
| `WHILE_COMMAND` / `UNTIL_COMMAND` | `condition(t, id)`, `loop_body(t, id)` |
| `FOR_COMMAND` / `SELECT_COMMAND` | `for_variable(t, id)`, `for_items(t, id)`, `loop_body(t, id)` |
| `ARITH_FOR_COMMAND` | `arithmetic_text(t, id)`, `loop_body(t, id)` (`for_variable` returns `-1`) |
| `ARITH_COMMAND` | `arithmetic_text(t, id)` |
| `CASE_COMMAND` | `word_of(t, id)` (subject), `case_items(t, id)` |
| `CASE_ITEM` | `patterns(t, arm)`, `list_of(t, arm)`, `arm_terminator(t, arm)` (`SEMI_SEMI`, `SEMI_AMP`, `SEMI_SEMI_AMP`, or `-1`) |
| `GROUP` / `SUBSHELL` | `list_of(t, id)` |
| `FUNCTION_DEF` | `word_of(t, id)` (name), `command_of(t, id)` (body command) |
| `COPROC_COMMAND` | `word_of(t, id)` (optional name, or `-1`), `command_of(t, id)` (body command) |

Notes on `loop_body` and `arithmetic_text`:
- `loop_body` handles both `do ... done` loops and Bash's `{ ... }` brace-body syntax (`for i in a b; { echo $i; }`), automatically unwrapping the `GROUP` node when present.
- `arithmetic_text` extracts the exact expression between the outer `((` and matching `))`, respecting nested parentheses and command substitutions inside (`((($(echo 7) & 3) == 3))` -> `"($(echo 7) & 3) == 3"`). For an unclosed `ARITH_COMMAND` it returns the remaining text; for an unclosed `ARITH_FOR_COMMAND` header it returns `""`.

## Words, Literals & Expansions (`src/ast/word.fol`)

### Word Pieces

`ast::pieces(t, word)` classifies each meaningful child of a `WORD` node into a `Piece { form, id }` using ten form constants:

| Constant | Value | Matches CST Kind(s) |
| :--- | :---: | :--- |
| `PIECE_LITERAL` | `0` | `TEXT`, `DOLLAR` (lone `$`), `R_BRACE` (stray `}`) |
| `PIECE_QUOTED` | `1` | `SINGLE_QUOTED`, `ESCAPED` |
| `PIECE_ANSI_C` | `2` | `ANSI_C_QUOTED` (`$'...'`) |
| `PIECE_DOUBLE_QUOTE` | `3` | `DOUBLE_QUOTE` (`"` delimiters) |
| `PIECE_PARAMETER` | `4` | `DOLLAR_NAME`, `DOLLAR_SPECIAL` (`$var`, `$?`, `$1`, ...) |
| `PIECE_EXPANSION` | `5` | `PARAMETER_EXPANSION` (`${...}`) |
| `PIECE_COMMAND` | `6` | `COMMAND_SUBSTITUTION` (`$(...)`, `` `...` ``) |
| `PIECE_PROCESS` | `7` | `PROCESS_SUBSTITUTION` (`<(...)`, `>(...)`) |
| `PIECE_ARITHMETIC` | `8` | `ARITHMETIC_EXPANSION` (`$((...))`) |
| `PIECE_TILDE` | `9` | `TILDE` (`~`, `~user`) |

### Static Literal Resolution & Expansion Detection

```fol
typ[exp] Literal: rec = {
    known: bol,
    text: str,
};
```

- `expands(t, word)` returns `true` if any piece has `form >= PIECE_PARAMETER` (`$var`, `${...}`, `$(...)`, `<(...)`, `$((...))`, or `~`). Note that `$'...'` (`PIECE_ANSI_C = 2`) has `expands == false`.
- `literal(t, word)` removes plain shell quoting (`'...'`, `"..."`, and `\x` escapes) and returns `{ known = true, text = unquoted }` when every piece is `PIECE_LITERAL`, `PIECE_QUOTED`, or `PIECE_DOUBLE_QUOTE`. If the word contains any expansion **or** `PIECE_ANSI_C` (`$'...'`), or if `word < 0`, it returns `{ known = false, text = "" }`.

### Inspecting Individual Expansions

| Function | Signature | Description |
| :--- | :--- | :--- |
| `parameter_name` | `(t[bor]: tree::Tree, expansion: int): str` | Parameter name in `${name...}`, or `""` |
| `parameter_operator` | `(t[bor]: tree::Tree, expansion: int): str` | Operator in `${name:-word}` (e.g., `":-"`, `"##"`), or `""` |
| `subscript_of` | `(t[bor]: tree::Tree, id: int): int` | `SUBSCRIPT` node inside `${a[1]}` or `a[1]=x`, or `-1` |
| `subscript_text` | `(t[bor]: tree::Tree, subscript: int): str` | Subscript expression without `[` and `]` |
| `expansion_expression` | `(t[bor]: tree::Tree, expansion: int): str` | Expression inside `$((...))` without `$((` and `))` |
| `is_backticked` | `(t[bor]: tree::Tree, substitution: int): bol` | `true` for `` `...` ``, `false` for `$(...)` |
| `reads_from_command` | `(t[bor]: tree::Tree, substitution: int): bol` | `true` for `<(...)`, `false` for `>(...)` |

To inspect the inner commands of a `COMMAND_SUBSTITUTION` or `PROCESS_SUBSTITUTION`, pass its element ID to `ast::list_of(t, id)` and walk the resulting `COMMAND_LIST` with `ast::items`.
