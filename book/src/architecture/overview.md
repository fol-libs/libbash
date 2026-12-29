# Pipeline & Arena Design

`libbash` is organized as a strict, unidirectional pipeline of eight small modules. Every stage operates on byte offsets into the original UTF-8 input buffer rather than copying substrings, keeping memory ownership simple and reconstruction exact.

## Processing Pipeline

```
  UTF-8 bytes / str
         │
         ▼
  ┌────────────┐
  │   source   │  Source { bytes, starts } — line-start index & UTF-8 helpers
  └─────┬──────┘
        │
        ▼
  ┌────────────┐
  │    lex     │  Lexing { tokens: vec[Lexed], unclosed: vec[Unclosed] }
  └─────┬──────┘  Mode-stack scanner; token lengths sum to input length
        │
        ▼
  ┌────────────┐
  │   parse    │  Recursive descent over token stream + recovery + depth limits
  └─────┬──────┘  Drives tree::Builder (start_node, checkpoint, add_token, finish_node)
        │
        ▼
  ┌────────────┴───────────────────┐
  │                                │
  ▼                                ▼
┌────────────┐               ┌────────────┐
│    tree    │               │    diag    │
│  Tree CST  │               │ vec[Diag]  │  Parsed { tree, errors }
└─────┬──────┘               └────────────┘
      │
      ├────────────────────┐
      ▼                    ▼
┌────────────┐       ┌────────────┐
│    ast     │       │   format   │
│ Typed View │       │ Formatter  │
└────────────┘       └────────────┘
```

1. **`source`** indexes every newline byte (`0x0A`) in one linear pass to build `Source.starts`, enabling `O(log L)` byte-offset-to-line lookup and UTF-8 character-column calculation.
2. **`lex`** scans the raw byte vector using an explicit mode stack (`MODE_NORMAL`, `MODE_DOUBLE_QUOTED`, `MODE_BRACE`, `MODE_ARITHMETIC`, `MODE_COMMAND_SUB`, `MODE_BACKTICK`, `MODE_EXTGLOB`, `MODE_COND`, `MODE_REGEX`, `MODE_SUBSCRIPT`) and produces a flat `vec[Lexed]` where each entry holds only `(kind, length)` plus a sorted `vec[Unclosed]` of constructs still open at EOF.
3. **`parse`** precomputes token start offsets (`starts`) and reserved-word classifications (`words`), then runs recursive descent to drive `tree::Builder`. Trivia (`WHITESPACE`, `COMMENT`, `LINE_CONTINUATION`) and here-document pieces (`HEREDOC_TEXT`, `HEREDOC_END`) are skipped transparently while being emitted verbatim into the tree.
4. **`tree`** stores the finished CST in a flat arena (`elems` + `kids`). Any source bytes left unconsumed at `tree::build` are automatically wrapped in an `ERROR` node containing an `UNKNOWN` token, making losslessness a structural invariant of the builder.
5. **`diag`** represents findings gathered during lexing and parsing. `parse` merges lexer `unclosed` entries with parser findings (avoiding duplicate reports for the same opener) and sorts them stably by `span.start`.
6. **`ast`** provides read-only typed queries over `tree::Tree` using element IDs without allocating any secondary tree structure.
7. **`format`** traverses `tree::Tree` directly, emitting normalized inter-token spacing and indentation into a byte buffer (`Fmt.text`) while copying word, test, arithmetic, comment, and here-document byte slices verbatim.

## Flat Integer-ID Arena Tree

Rather than heap-allocating per-node objects or recursive enum trees, `tree::Tree` stores the entire syntax tree in two flat vectors:

```fol
typ[exp] Element: rec = {
    kind: int,
    start: int,
    stop: int,
    first: int,
    count: int,
};

typ[exp] Tree: rec = {
    source: source::Source,
    elems: vec[Element],
    kids: vec[int],
    root: int,
};
```

### How Nodes and Tokens Differ

- **Tokens (leaves)** have `first == -1` and `count == 0`. `tree::element_is_node(t, id)` checks `t.elems[id].first >= 0`.
- **Nodes (interior elements)** have `first >= 0` and `count >= 0`. Their direct children are the `count` element IDs stored contiguously in `t.kids[first .. first + count]`.
- Every `Element` stores its exact byte span `[start, stop)` into `t.source.bytes`. A node's span covers from its opening cursor offset to the offset when `finish_node` closed it.
- Because `Builder` pushes each finished node onto `elems` when its frame closes (post-order), `t.root` is always the final element (`SCRIPT`) appended by `tree::build`.

### Retroactive Wrapping with Checkpoints

Left-recursive or postfix constructs such as `AND_OR_LIST` (`a && b`), `PIPELINE` (`a | b`), and `COND_BINARY` (`a == b`) avoid allocating wrapper nodes for single-item cases by using `tree::Checkpoint`:

1. Before parsing the left operand, the parser records `var from: tree::Checkpoint = mark(p);` (which captures the builder's `depth`, `pending` stack index, and byte `offset`).
2. It parses the left operand (e.g., a `SimpleCommand`).
3. If no operator follows (`&&`, `||`, `|`, `==`, etc.), it returns immediately—no unnecessary `PIPELINE` or `AND_OR_LIST` wrapper is created.
4. If an operator follows, `start_node_at(b, from, kind)` pushes a new frame whose `base` is `from.index` and whose `start` is `from.offset`, retroactively adopting the already-built left operand as its first child.

## The `-1` Absent-Element Convention

Across `tree`, `diag`, `lex`, and `ast`, `-1` is the uniform sentinel for "absent / not found":

- `tree::child_of`, `tree::nth_child_of`, `tree::reserved_word` return `-1` when no match exists.
- Passing `id < 0` to `tree::nth_child_of`, `tree::child_of`, `tree::children_of`, `ast::command_of`, or `ast::literal` is safe and propagates absence cleanly (`-1`, empty `vec[int]`, or `{ known = false, text = "" }`).
- `diag::Diag.opener` uses `source::span(-1, -1)` when a finding has no associated opener (`diag::has_opener` checks `d.opener.start >= 0`).
- `ast::terminator`, `ast::arm_terminator`, `ast::assignment_operator`, `ast::redirect_operator`, `ast::descriptor`, `ast::for_variable`, `ast::array_of`, and `ast::subscript_of` all return `-1` when the queried part is absent.
- `ast::Branch.operator` is `-1` for the first branch in an `AND_OR_LIST`.
- `lex::Enclosed.kind` is `-1` when text does not begin with a closed substitution/expansion.

This convention lets callers chain queries concisely without nested option unwrapping:

```fol
var cmd: int = libbash::ast::command_of(t, items[i]);
var name: libbash::ast::Literal = libbash::ast::literal(t, libbash::ast::word_of(t, cmd));
```

If `cmd` is `-1`, `word_of(t, -1)` returns `-1`, and `literal(t, -1)` returns `{ known = false, text = "" }`.

## Nesting & Recursion Limits

To prevent stack overflow on pathological or adversarial inputs (such as 3,000 nested `$(` or `(` openers), the parser enforces two hard depth ceilings:

| Limit | Constant | Location | Scope |
| :--- | :--- | :--- | :--- |
| Command-list depth | `MAX_DEPTH = 96` | `src/parse/command.fol` | Nested `command_list_until` invocations |
| Rule nesting depth | `MAX_NEST = 1000` | `src/parse/lib.fol` | Nested `command`, `cond_not`, and expansion/substitution `word_piece` calls (`descend`/`ascend`) |

When either limit is exceeded:
- The parser records `"this is nested too deeply to parse"` (once per parse for `MAX_NEST` via `p.too_deep`).
- Remaining tokens are consumed safely (as error tokens or skipped to the enclosing closer) without descending further.
- The resulting tree still reconstructs 100% of the input bytes without crashing.
