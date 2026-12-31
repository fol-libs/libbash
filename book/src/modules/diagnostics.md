# Diagnostics & Completeness (`diag`)

The `diag` module (`src/diag/lib.fol`) defines the structured finding type produced by the parser and the three-state completeness model used by interactive shells.

## Data Types & Constants

```fol
con[exp] SEVERITY_ERROR: int = 0;
con[exp] SEVERITY_WARNING: int = 1;

con[exp] COMPLETE: int = 0;
con[exp] UNFINISHED: int = 1;
con[exp] INVALID: int = 2;

typ[exp] Diag: rec = {
    span: source::Span,
    message: str,
    expected: vec[int],
    opener: source::Span,
    unfinished: bol,
    severity: int,
};
```

### Fields of `Diag`

| Field | Type | Meaning |
| :--- | :--- | :--- |
| `span` | `source::Span` | Byte range of the offending token or unclosed opener |
| `message` | `str` | Human-readable finding message |
| `expected` | `vec[int]` | Syntax kind IDs that would satisfy the construct (e.g., `tree::FI`, `tree::R_PAREN`) |
| `opener` | `source::Span` | Byte span of the matching opener, or `source::span(-1, -1)` when none applies |
| `unfinished` | `bol` | `true` if the error occurred because input ended while the construct was open |
| `severity` | `int` | `SEVERITY_ERROR` (`0`) or `SEVERITY_WARNING` (`1`) |

### Exported Functions

| Function | Signature | Behavior |
| :--- | :--- | :--- |
| `new_diag` | `(pos: source::Span, message: str): Diag` | Create an error `Diag` with empty `expected`, `opener = -1..-1`, `unfinished = false`, `severity = SEVERITY_ERROR` |
| `has_opener` | `(d[bor]: Diag): bol` | `d.opener.start >= 0` |
| `expected_text` | `(d[bor]: Diag): vec[str]` | Render each kind in `d.expected` that has a non-empty `tree::static_text` |
| `severity_name` | `(severity: int): str` | `"Warning"` for `SEVERITY_WARNING`, `"Error"` otherwise |
| `completeness_name` | `(state: int): str` | `"Complete"`, `"Unfinished"`, or `"Invalid"` |

## Severity Levels

Almost all syntax findings carry `SEVERITY_ERROR`. One special case uses `SEVERITY_WARNING`:

- **EOF-delimited here-document:** when a script contains `cat <<EOF\nbody\n` without a closing `EOF` line, the lexer notes `("<<", opener_offset)` and the parser produces:
  - `message`: `"this here-document was delimited by the end of the input"`
  - `severity`: `diag::SEVERITY_WARNING`
  - `opener`: the `<<` span
  - `unfinished`: `true`

This mirrors GNU Bash's behavior, which warns about EOF-delimited here-documents while still executing them. Note that `parse::is_clean` returns `false` whenever `.len(parsed.errors) > 0`, including warnings, so `libbash check` reports the warning and `libbash fmt` refuses to rewrite the script.

## Opener Tracking & Expected Tokens

For every unclosed construct, `libbash` points `span` and `opener` directly at the opening token and populates `expected` with the closing kind when it has a fixed spelling:

| Input | `span` | `opener` | `unfinished` | `severity` | `expected_text` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `if a; then` | `0..2` | `0..2` | `true` | Error | `["fi"]` |
| `while a; do b` | `0..5` | `0..5` | `true` | Error | `["done"]` |
| `case x in a) b` | `0..4` | `0..4` | `true` | Error | `["esac"]` |
| `{ a` | `0..1` | `0..1` | `true` | Error | `["}"]` |
| `f() {` | `4..5` | `4..5` | `true` | Error | `["}"]` |
| `x=$(ls` | `2..4` | `2..4` | `true` | Error | `[")"]` |
| `echo ${x` | `5..7` | `5..7` | `true` | Error | `["}"]` |
| `echo "a` | `5..6` | `5..6` | `true` | Error | `[]` |
| `(( 1 + ` | `0..2` | `0..2` | `true` | Error | `[")"]` |
| `[[ -f x` | `0..2` | `0..2` | `true` | Error | `["]]"]` |
| `cat <<EOF\nunterminated\n` | `4..6` | `4..6` | `true` | Warning | `[]` |
| `done` | `0..4` | `-1..-1` | `false` | Error | `[]` |
| `a )` | `2..3` | `-1..-1` | `false` | Error | `[]` |

If an unclosed construct fails *before* EOF (for instance, `echo $(if)` hits `)` before `then`), `opener` still points at `if` and `expected` still contains `then`, while `unfinished` is `false` because the parser was not at the end of input.

## Interactive Prompt Integration (`COMPLETE` / `UNFINISHED` / `INVALID`)

`parse::completeness([bor]parsed)` classifies the entire parse result in a single pass:

```fol
fun[exp] completeness(parsed[bor]: Parsed): int = {
    var n: int = .len(parsed.errors);
    if (n == 0) { return diag::COMPLETE; };
    var[mut] i: int = 0;
    while (i < n) {
        if (not parsed.errors[i].unfinished) { return diag::INVALID; };
        i = i + 1;
    };
    return diag::UNFINISHED;
};
```

- **`COMPLETE` (`0`)**: zero findings—execute the command.
- **`UNFINISHED` (`1`)**: one or more findings, and *every* finding has `unfinished == true`. Examples include unclosed quotes (`'`, `"`, `$'`), unclosed compounds (`if`, `while`, `for`, `case`, `{`, `(`, `[[`, `((`), unclosed expansions (`$(`, `${`, `$((`, `` ` ``), unclosed array literals (`a=(1\n`), EOF-delimited here-documents, and trailing joining operators (`a &&`, `a |`).
- **`INVALID` (`2`)**: at least one finding has `unfinished == false` (such as a stray `done`, `fi`, or `)`, or an unclosed construct inside a closed wrapper like `echo $(if)`). More input cannot repair the syntax error, so an interactive shell should immediately display the diagnostic rather than showing a continuation prompt.

### Formatting Diagnostics for Display

Combining `source::line_col`, `diag::has_opener`, `diag::expected_text`, and `diag::severity_name` reproduces the exact diagnostic format used by `libbash check` and `libbash parse`:

```fol
fun format_finding(src[bor]: libbash::source::Source, found[bor]: libbash::diag::Diag): str = {
    var place: libbash::source::Place = libbash::source::line_col(src, found.span.start);
    var[mut] out: str = .int_to_str(place.line) + ":" + .int_to_str(place.column) + ": ";
    if (found.severity == libbash::diag::SEVERITY_WARNING) {
        out = out + "warning: ";
    };
    out = out + found.message;
    var wanted: vec[str] = libbash::diag::expected_text(found);
    if (.len(wanted) > 0) {
        out = out + " (expected `" + std::strn::join([bor]wanted, "`, `") + "`)";
    };
    return out;
};
```
