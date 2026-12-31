# Command-Line Interface (`app`)

The `libbash` binary (`src/main.fol` -> `src/app/lib.fol`) exposes four subcommands for inspecting, linting, and formatting shell scripts from files or standard input.

## Synopsis

```sh
libbash parse [FILE]
libbash check [FILE...]
libbash fmt [FILE...] [--write | --check] [--indent N | --tabs]
libbash tokens [FILE]
```

Global flags:

| Flag | Description |
| :--- | :--- |
| `-h`, `--help`, `help` | Print usage help and exit `0` |
| `-V`, `--version` | Print `libbash 0.2.0` (`app::VERSION`) and exit `0` |

Invoking `libbash` with no arguments also prints help text and exits `0`.

## Input & Standard Input Handling

- With **no `FILE`**, or with **`-`**, input is read from standard input (`/dev/stdin`).
- All input is validated as UTF-8. Directories, missing files, unreadable files, and non-UTF-8 files print `libbash: <path>: <reason>` to stderr and set the exit code to `2`.
- Passing `--write` with `-` (or no file) is rejected as a usage error (`libbash: --write needs a FILE`, exit `2`).

## Exit Codes

| Exit Code | Meaning |
| :---: | :--- |
| `0` | Success: no findings (`check`/`parse`), all files formatted (`fmt`), or `tokens`/`--help`/`--version` completed |
| `1` | Findings reported (`parse`, `check`), script refused by `fmt`, or one or more unformatted files listed by `fmt --check` |
| `2` | Usage error (unknown command/option, invalid `--indent`, multiple files for `parse`/`tokens`, `--write` without file) or file I/O / UTF-8 error |

When multiple files are passed to `check` or `fmt`, every file is processed and the exit status is the maximum status across all files (`0 < 1 < 2`).

---

## Subcommands

### `libbash check [FILE...]`

Checks one or more scripts for syntax findings and prints one finding per line to stdout:

```
path:line:column: [warning: ]message[ (expected `tok1`, `tok2`)]
```

Examples:

```sh
libbash check script.sh lib/*.sh
echo 'if a; then b' | libbash check
# -:1:1: this `if` was never closed (expected `fi`)
```

- Exits `0` if every file is clean (`parse::is_clean`).
- Exits `1` if any file has errors or warnings.

### `libbash fmt [FILE...] [OPTIONS]`

Formats one or more shell scripts using `libbash::format`.

| Option | Behavior |
| :--- | :--- |
| *(default)* | Print the formatted script to stdout |
| `--write` | Rewrite each modified `FILE` in place (leaves already-formatted files untouched) |
| `--check` | Print the path of each file whose formatted output differs from disk and exit `1` if any differ |
| `--indent N` | Indent with `N` spaces, where `0 <= N <= 64` (default: `4`) |
| `--tabs` | Indent with a single tab character (`\t`) per level |

If a script has parse findings, `fmt` prints its findings to **stderr**, leaves the file unmodified, and exits `1`.

Examples:

```sh
libbash fmt script.sh
libbash fmt --write --indent 2 *.sh
libbash fmt --check --tabs ci/*.sh
```

### `libbash parse [FILE]`

Accepts at most one `FILE` (or stdin). Prints the full indented CST (`tree::dump`) followed by a blank line and either `no errors` (exit `0`) or `<N> error(s):` with indented diagnostics and opener locations when `opener.start != span.start` (exit `1`):

```sh
echo 'echo hi' | libbash parse
```

```text
Script@0..8
  CommandList@0..8
    ListItem@0..8
      SimpleCommand@0..7
        Word@0..4
          Text@0..4 "echo"
        Whitespace@4..5 " "
        Word@5..7
          Text@5..7 "hi"
      Newline@7..8 "\n"

no errors
```

### `libbash tokens [FILE]`

Accepts at most one `FILE` (or stdin). Prints every token emitted by `lex::lex_bytes` as `Kind@start..stop`, followed by any constructs left unclosed at EOF as `unclosed <opener>@<offset>`. Always exits `0` on valid UTF-8 input:

```sh
printf "echo 'abc" | libbash tokens
```

```text
Text@0..4
Whitespace@4..5
SingleQuoted@5..9
unclosed '@5
```

## Programmatic Access (`src/app/lib.fol`)

The CLI entrypoint is itself an exported FOL procedure, allowing tests or host tools to invoke it directly:

| Export | Signature | Description |
| :--- | :--- | :--- |
| `VERSION` | `con[exp] VERSION: str = "0.2.0"` | CLI version string |
| `version_text` | `fun[exp] version_text(): str` | `"libbash " + VERSION` |
| `help_text` | `fun[exp] help_text(): str` | Complete usage string |
| `run_cli` | `pro[exp] run_cli(args[bor]: vec[str]): int` | Execute the CLI with argument vector (excluding `argv[0]`) and return exit code |
