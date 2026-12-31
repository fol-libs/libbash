# API Index

Complete index of every exported (`[exp]`) type, constant, function, and procedure across all eight modules of `libbash`.

---

## `libbash::source` (`src/source/`)

### Types
- `Span`: `{ start: int, stop: int }`
- `Source`: `{ bytes: vec[u8], starts: vec[int] }`
- `Place`: `{ line: int, column: int }`

### Functions & Procedures (`lib.fol`)
- `fun span(start: int, stop: int): Span`
- `fun span_empty(pos: int): Span`
- `fun span_len(s: Span): int`
- `fun span_is_empty(s: Span): bol`
- `fun span_contains(s: Span, offset: int): bol`
- `fun span_cover(a: Span, b: Span): Span`
- `fun span_text(s: Span): str`
- `fun from_bytes(bytes: vec[u8]): Source`
- `fun new_source(text: str): Source`
- `fun size(src[bor]: Source): int`
- `fun is_boundary(bytes[bor]: vec[u8], pos: int): bol`
- `fun slice(src[bor]: Source, start: int, stop: int): str`
- `fun span_slice(src[bor]: Source, s: Span): str`
- `fun text_of(src[bor]: Source): str`
- `fun line_count(src[bor]: Source): int`
- `fun line_of(src[bor]: Source, offset: int): int`
- `fun line_start(src[bor]: Source, line: int): int`
- `fun line_col(src[bor]: Source, offset: int): Place`
- `fun line_span(src[bor]: Source, line: int): Span`
- `fun line_text(src[bor]: Source, line: int): str`

### Functions & Procedures (`chars.fol`)
- `fun byte_at(bytes[bor]: vec[u8], pos: int): int`
- `fun char_width(lead: int): int`
- `fun char_at(bytes[bor]: vec[u8], pos: int): int`
- `fun is_digit(c: int): bol`
- `fun is_ascii_alpha(c: int): bol`
- `fun is_space(c: int): bol`
- `fun is_name_start(c: int): bol`
- `fun is_name_char(c: int): bol`
- `fun name_end(bytes[bor]: vec[u8], pos: int): int`
- `fun range_is(bytes[bor]: vec[u8], start: int, stop: int, text: str): bol`
- `pro push_range(out[mut, bor]: vec[u8], bytes[bor]: vec[u8], start: int, stop: int): non`
- `pro push_text(out[mut, bor]: vec[u8], text: str): non`

---

## `libbash::tree` (`src/tree/`)

### Types
- `Element`: `{ kind: int, start: int, stop: int, first: int, count: int }`
- `Tree`: `{ source: source::Source, elems: vec[Element], kids: vec[int], root: int }`
- `Checkpoint`: `{ depth: int, index: int, offset: int }`
- `Builder`: `{ source: source::Source, offset: int, frames: vec[Frame], pending: vec[int], elems: vec[Element], kids: vec[int] }`

### Constants (`kind.fol`)
- **Trivia (`0..3`):** `WHITESPACE` (0), `NEWLINE` (1), `COMMENT` (2), `LINE_CONTINUATION` (3)
- **Word pieces (`4..24`):** `TEXT` (4), `ESCAPED` (5), `SINGLE_QUOTED` (6), `ANSI_C_QUOTED` (7), `DOUBLE_QUOTE` (8), `DOLLAR` (9), `DOLLAR_NAME` (10), `DOLLAR_SPECIAL` (11), `DOLLAR_BRACE` (12), `DOLLAR_PAREN` (13), `DOLLAR_PAREN_PAREN` (14), `PARAM_OP` (15), `L_BRACKET` (16), `R_BRACKET` (17), `BACKTICK` (18), `PROC_SUB_IN` (19), `PROC_SUB_OUT` (20), `TILDE` (21), `HEREDOC_TEXT` (22), `HEREDOC_END` (23), `UNKNOWN` (24)
- **Operators (`25..55`):** `AND_AND` (25), `PIPE_PIPE` (26), `PIPE` (27), `PIPE_AMP` (28), `SEMI` (29), `SEMI_SEMI` (30), `SEMI_AMP` (31), `SEMI_SEMI_AMP` (32), `AMP` (33), `L_PAREN` (34), `R_PAREN` (35), `R_PAREN_R_PAREN` (36), `L_BRACE` (37), `R_BRACE` (38), `L_BRACKET_BRACKET` (39), `R_BRACKET_BRACKET` (40), `LESS` (41), `GREAT` (42), `GREAT_GREAT` (43), `LESS_GREAT` (44), `LESS_AMP` (45), `GREAT_AMP` (46), `LESS_LESS` (47), `LESS_LESS_DASH` (48), `LESS_LESS_LESS` (49), `GREAT_PIPE` (50), `AMP_GREAT` (51), `AMP_GREAT_GREAT` (52), `EQUAL` (53), `PLUS_EQUAL` (54), `BANG` (55)
- **Reserved words (`56..72`):** `IF` (56), `THEN` (57), `ELIF` (58), `ELSE` (59), `FI` (60), `WHILE` (61), `UNTIL` (62), `FOR` (63), `IN` (64), `DO` (65), `DONE` (66), `CASE` (67), `ESAC` (68), `FUNCTION` (69), `SELECT` (70), `TIME` (71), `COPROC` (72)
- **Nodes (`73..113`):** `SCRIPT` (73), `COMMAND_LIST` (74), `LIST_ITEM` (75), `AND_OR_LIST` (76), `PIPELINE` (77), `SIMPLE_COMMAND` (78), `ASSIGNMENT` (79), `ARRAY_VALUE` (80), `WORD` (81), `COMMAND_SUBSTITUTION` (82), `PROCESS_SUBSTITUTION` (83), `PARAMETER_EXPANSION` (84), `SUBSCRIPT` (85), `ARITHMETIC_EXPANSION` (86), `REDIRECT` (87), `HEREDOC_BODY` (88), `FUNCTION_DEF` (89), `IF_COMMAND` (90), `ELIF_CLAUSE` (91), `ELSE_CLAUSE` (92), `WHILE_COMMAND` (93), `UNTIL_COMMAND` (94), `FOR_COMMAND` (95), `ARITH_FOR_COMMAND` (96), `SELECT_COMMAND` (97), `CASE_COMMAND` (98), `CASE_ITEM` (99), `CASE_PATTERN` (100), `SUBSHELL` (101), `GROUP` (102), `ARITH_COMMAND` (103), `COPROC_COMMAND` (104), `COND_COMMAND` (105), `COND_OR` (106), `COND_AND` (107), `COND_NOT` (108), `COND_GROUP` (109), `COND_UNARY` (110), `COND_BINARY` (111), `COND_WORD` (112), `ERROR` (113)

### Functions & Procedures
- `kind.fol`: `is_node`, `is_token`, `is_word_piece`, `is_redirect_operator`, `is_trivia`, `is_heredoc_piece`, `opens_paren`, `kind_name`, `static_text`, `reserved_word`
- `lib.fol`: `kind_of`, `span_of`, `element_is_node`, `child_count`, `child`, `element_text`, `children`, `nth_child_of`, `child_of`, `children_of`, `tokens_under` (pro), `has_errors`, `reconstruct_bytes` (pro), `reconstruct` (pro)
- `builder.fol`: `new_builder` (pro), `start_node` (pro), `add_token` (pro), `finish_node` (pro), `checkpoint` (fun), `start_node_at` (pro), `build` (pro)
- `dump.fol`: `push_quoted` (pro), `dump` (pro)

---

## `libbash::diag` (`src/diag/`)

### Constants
- `SEVERITY_ERROR: int = 0`
- `SEVERITY_WARNING: int = 1`
- `COMPLETE: int = 0`
- `UNFINISHED: int = 1`
- `INVALID: int = 2`

### Types
- `Diag`: `{ span: source::Span, message: str, expected: vec[int], opener: source::Span, unfinished: bol, severity: int }`

### Functions
- `fun new_diag(pos: source::Span, message: str): Diag`
- `fun has_opener(d[bor]: Diag): bol`
- `fun expected_text(d[bor]: Diag): vec[str]`
- `fun severity_name(severity: int): str`
- `fun completeness_name(state: int): str`

---

## `libbash::lex` (`src/lex/`)

### Types
- `Lexed`: `{ kind: int, length: int }`
- `Unclosed`: `{ opener: str, start: int }`
- `Lexing`: `{ tokens: vec[Lexed], unclosed: vec[Unclosed] }`
- `Enclosed`: `{ kind: int, length: int }`

### Functions & Procedures
- `pro lex_bytes(bytes: vec[u8]): Lexing`
- `pro lex(text: str): Lexing`
- `fun starts_operator(c: int): bol`
- `pro enclosed(text: str): Enclosed`

---

## `libbash::parse` (`src/parse/`)

### Types
- `Parsed`: `{ tree: tree::Tree, errors: vec[diag::Diag] }`

### Functions & Procedures
- `pro parse_bytes(bytes: vec[u8]): Parsed`
- `pro parse(text: str): Parsed`
- `fun is_clean(parsed[bor]: Parsed): bol`
- `fun completeness(parsed[bor]: Parsed): int`

---

## `libbash::ast` (`src/ast/`)

### Constants (`word.fol`)
- `PIECE_LITERAL = 0`, `PIECE_QUOTED = 1`, `PIECE_ANSI_C = 2`, `PIECE_DOUBLE_QUOTE = 3`, `PIECE_PARAMETER = 4`, `PIECE_EXPANSION = 5`, `PIECE_COMMAND = 6`, `PIECE_PROCESS = 7`, `PIECE_ARITHMETIC = 8`, `PIECE_TILDE = 9`

### Types
- `Branch`: `{ operator: int, command: int }`
- `Piece`: `{ form: int, id: int }`
- `Literal`: `{ known: bol, text: str }`

### Functions
- **Lists, chains & pipelines (`lib.fol`):** `script`, `items`, `script_items`, `is_command`, `is_compound`, `is_loop`, `is_for`, `command_of`, `list_of`, `word_of`, `and_or_of`, `pipeline_of`, `terminator`, `is_background`, `branches`, `is_negated`, `is_timed`, `pipeline_commands`
- **Simple commands, assignments & redirections (`command.fol`):** `assignments`, `words`, `redirects`, `arguments`, `assignment_name`, `assignment_operator`, `is_appending`, `array_of`, `redirect_operator`, `descriptor`, `descriptor_variable`, `is_heredoc`
- **Compound commands (`compound.fol`):** `condition`, `then_branch`, `elif_clauses`, `else_branch`, `loop_body`, `for_variable`, `for_items`, `arithmetic_text`, `case_items`, `patterns`, `arm_terminator`
- **Words & expansions (`word.fol`):** `pieces`, `expands`, `literal`, `is_backticked`, `reads_from_command`, `parameter_name`, `parameter_operator`, `subscript_of`, `subscript_text`, `expansion_expression`

---

## `libbash::format` (`src/format/`)

### Types
- `Options`: `{ indent: str }`

### Functions & Procedures
- `fun default_options(): Options`
- `pro format_with(text: str, options: Options): str / vec[diag::Diag]`
- `pro format(text: str): str / vec[diag::Diag]`
- `pro format_tree(t[bor]: tree::Tree, options: Options): str`

---

## `libbash::app` (`src/app/`)

### Constants
- `VERSION: str = "0.2.0"`

### Functions & Procedures
- `fun version_text(): str`
- `fun help_text(): str`
- `pro run_cli(args[bor]: vec[str]): int`
