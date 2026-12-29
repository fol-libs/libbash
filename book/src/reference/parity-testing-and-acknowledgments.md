# Parity, Testing & Acknowledgments

## Test Suites (`test/`)

The test binary (`libbash-test`, root `test/main.fol`) runs nine suites covering every layer of the library plus exhaustive property sweeps and an optional real-world corpus runner:

| Suite | File | What It Verifies |
| :--- | :--- | :--- |
| `tree_suite` | `test/trees.fol` | `Source`, `Span`, UTF-8 line/col, syntax kinds, `Builder` clamping/checkpoints, and contiguity + exact reconstruction across every UTF-8 prefix of 23 representative scripts |
| `lexer_suite` | `test/lexer.fol` | 31 focused tests covering quotes, `$'...'`, `\\\n`, `${...}`, subscripts, `$(...)`, `$((...))`, `~`, here-documents, extglobs, token tiling over 59 scripts, unclosed opener tracking, and `lex::enclosed` |
| `parser_suite` | `test/parser.fol` | CST dump shapes, reserved-word context, assignments & declarations, all compound commands, deduplicated diagnostics, `completeness`, opener spans, substitutions, extglobs, trailing trivia, 26 unary tests, `(( ))` disambiguation, `[[ ]]` newlines & regex groups, brace-body loops, subscript assignments, and nesting limits (3,000 deep) |
| `view_suite` | `test/views.fol` | Typed `ast` queries across words/literals, statements/terminators, assignments/subscripts/arrays, redirections/FDs, chains/pipelines, compound commands, `coproc`, arithmetic headers, and expansions |
| `format_suite` | `test/formatter.fol` | Formatting rules, idempotence (`format(format(x)) == format(x)`), outline equivalence, custom indent/tabs, error refusal, and all 8 formatter refinements over `onix-os/rune` |
| `pieces_suite` | `test/pieces.fol` | Table-driven checks on `[[ ]]` precedence, assignment splitting, here-doc delimiter unquoting & backslash-continued lines, `{fd}` variables, arithmetic expressions, repeated `!`, and diagnostic spans/expected sets |
| `sweep_suite` | `test/sweeps.fol` | Exhaustive property checks over every 3-fragment combination from 37 grammar fragments (50,653 scripts) plus every UTF-8 prefix cut of 5 dense multi-line scripts (asserting reconstruction, token tiling, no unflagged error nodes, formatter validity/idempotence/outline equivalence, and non-`INVALID` completeness at line boundaries) |
| `cli_suite` | `test/cli.fol` | `app::run_cli` exit codes (`0`, `1`, `2`), `--check`, `--write`, `--indent`, `--tabs`, and refusing to overwrite broken scripts |
| `corpus_suite` | `test/corpus.fol` | Activated when `LIBBASH_CORPUS=/path/to/dir` is set: recursively checks every UTF-8 `.sh` and `.bash` file against `broken_rule` and prints token tallies, top diagnostic messages, and clean/already-formatted counts |

Run the full suite with:

```sh
oslo make test
LIBBASH_CORPUS=/path/to/scripts oslo make test
```

## Parity with Rust `onix-os/rune`

Tokens, lossless syntax trees, and error-recovery findings are verified **byte-for-byte identical** to the Rust `onix-os/rune` crate over:

- **2,576** real-world shell scripts
- **41,000** mutated scripts
- **47,000** generated scripts
- **219,000** exhaustive short scripts (every combination of up to 3 fragments from the full grammar and up to 4 from its core)

On `oslo`'s 1,585-script corpus, both implementations print identical corpus statistics.

## Known Grammar Differences from GNU Bash

Matching `onix-os/rune`, a few edge cases differ from GNU Bash itself:

- `time -p` before a compound command is not specially recognized as a `time` option flag.
- `coproc x=(...)` is misread/refused.
- `function f ( a )` on a single line reads `(` as the start of `f()`.
- An operator or assignment split across a backslash-newline (`\\\n`) may be misread or refused.
- A few constructs that GNU Bash rejects are accepted by the parser, such as a leading `;`.
- Nesting beyond `MAX_DEPTH = 96` (command lists) or `MAX_NEST = 1000` (recursive rules) is reported as `"this is nested too deeply to parse"` rather than overflowing the stack.

## Performance vs. Rust `onix-os/rune`

Best process wall-clock time across repeated runs (process startup included), comparing a `fol 0.6.1` release build (`0.54 MiB`) against Rust `opt-level = 3` on an i7-13700KF (note: repeats varied by up to 25% due to background host load, so treat these figures as parity rather than a strict ranking):

| Input | Command | Rust `onix/rune` | FOL `libbash` |
| :--- | :--- | ---: | ---: |
| 3.8 MB of joined scripts | `check` | 208 ms | 198 ms |
| 3.8 MB of joined scripts | `fmt` | 236 ms | 223 ms |
| 95 KB `git` completion | `check` | 6.2 ms | 6.0 ms |
| 95 KB `git` completion | `fmt` | 8.6 ms | 7.9 ms |
| 61 KB nixpkgs `setup` | `check` | 3.8 ms | 4.4 ms |
| 61 KB nixpkgs `setup` | `fmt` | 4.7 ms | 4.7 ms |
| `echo hi` | `check` | 1.0 ms | 1.0 ms |

Peak memory on the 3.8 MB input is 224 MB for `libbash`, compared with 123 MB for Rust `onix/rune`.

## Acknowledgments

`libbash` builds on the work of the following projects and standards (see `ACKNOWLEDGMENT.md`):

- **[`onix-os/rune`](https://github.com/onix-os/rune)** (MIT, Trim Bresilla / OnixOS) — the Rust parser and formatter from which `libbash` is directly ported.
- **GNU Bash** (Chet Ramey & Free Software Foundation) and the **POSIX Shell Command Language** (IEEE Std 1003.1) — for the shell grammar, quoting, redirection, expansion, and here-document specifications.
- **[`rust-analyzer`](https://github.com/rust-lang/rust-analyzer) / [`rowan`](https://github.com/rust-lang/rowan)** (MIT / Apache-2.0) — for pioneering the lossless CST and typed-view architecture where every source byte (including trivia and error nodes) lives in one unified tree.
- **[`reubeno/brush`](https://github.com/reubeno/brush)** (MIT, Reuben Olinsky & contributors) — for the `Complete` / `Incomplete` / `Invalid` interactive input-completeness model carried forward through `onix-os/rune`.

## License

`libbash` is distributed under the **MIT License** (`Copyright (c) 2026 bresilla`). See `LICENSE` in the repository root for the full text.
