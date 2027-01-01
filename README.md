# libbash

A lossless, error-recovering bash and POSIX shell parser, with a formatter and a typed syntax tree, written in [FOL](https://github.com/fol-lang/fol) — ported from [onix-os/rune](https://github.com/onix-os/rune).

## Features

- **Lossless tree:** every byte of the input is a token in the tree, comments and whitespace included, so a script can always be rebuilt exactly from its tree.
- **Error recovery:** parsing never fails. What went wrong comes back beside the tree with a position, the opener it belongs to, what was expected, and whether another line of input would finish it.
- **Bash grammar:** pipelines and `&&`/`||` lists, every compound command, `[[ ]]` with regex operands, `(( ))`, arithmetic `for`, `coproc`, arrays and subscripts, here-documents and here-strings, process substitution, extended globs, and nested expansions.
- **Typed view:** `src/ast` reads a tree back as statements, commands, words, assignments, redirections and expansions.
- **Formatter:** rewrites only the space between tokens. Quotes, words, tests, comments and here-document bodies are copied as they were.
- **No dependencies** beyond the bundled FOL `std`.

## Usage

```sh
libbash check script.sh lib/*.sh        # one finding per line: path:line:column: message
libbash fmt script.sh                   # print the script formatted
libbash fmt --write --indent 2 *.sh     # rewrite files in place
libbash fmt --check *.sh                # list files that are not formatted
libbash parse script.sh                 # print the syntax tree and its findings
libbash tokens script.sh                # print the lexer's tokens
```

With no file, or with `-`, a script is read from standard input. The exit status is 0 when there is nothing to report, 1 when there are findings or unformatted files, and 2 when a file or an option is wrong.

As a library:

```fol
use std: pkg = {"std"};
use libbash: loc = {"../libbash/src"};

// The name of every simple command at the top of a script.
pro print_commands(t[bor]: libbash::tree::Tree): non = {
    var items: vec[int] = libbash::ast::script_items(t);
    var[mut] i: int = 0;
    while (i < .len(items)) {
        var command: int = libbash::ast::command_of(t, items[i]);
        var name: libbash::ast::Literal = libbash::ast::literal(t, libbash::ast::word_of(t, command));
        if (name.known) { std::io::echo_str(name.text); };
        i = i + 1;
    };
    return;
};

pro[] main(): int = {
    var parsed: libbash::parse::Parsed = libbash::parse::parse("echo one; ls -l");
    if (not libbash::parse::is_clean([bor]parsed)) { return 1; };
    print_commands([bor]parsed.tree);
    std::io::write(libbash::format::format("if a; then b; fi") || "");
    return 0;
};
```

Elements of a tree are integer ids, and `-1` stands for a part that is not there. `parse::completeness` tells a prompt whether to read another line (`diag::UNFINISHED`) or report a mistake (`diag::INVALID`).

## Project Layout

| Module | Role |
| :--- | :--- |
| `src/source/` | Source text, spans, line and column lookup, UTF-8 byte helpers |
| `src/tree/` | Token and node kinds, the flat tree, its builder, and the dump |
| `src/diag/` | Findings: severity, opener, expected tokens, completeness |
| `src/lex/` | The mode-stack lexer: words, quotes, expansions, `[[ ]]`, here-documents |
| `src/parse/` | Recursive descent parser: lists, commands, compounds, words, recovery |
| `src/ast/` | Typed view over tree ids |
| `src/format/` | The formatter |
| `src/app/` | The `libbash` command line |
| `test/` | Suites for the tree, lexer, parser, typed view, formatter and command line, sweeps over every short script, and the corpus check |

## Parity with Rust `onix/rune`

Tokens, trees and findings are byte-for-byte identical to the Rust crate over 2,576 real scripts, 41,000 mutated ones, 47,000 generated ones and 219,000 short scripts: every combination of up to three fragments from the whole grammar, and of four from its core. On oslo's 1,585 scripts both print the same corpus statistics.

The formatter differs only where the Rust output changes or breaks the script:

- a statement ended by `&` gets no `;` after it: `{ a & b; }`, not `{ a &; b; }`
- what follows a here-document operator stays on its line: `cat <<E; echo hi` is not split, which would move `echo hi` into the body
- a header ended by a comment or a here-document gets no `;` on the next line
- a `!` with no command keeps its `;` before a closing bracket: `( ! ; )`
- `function f` followed by a subshell keeps the subshell on its own line
- statements with nothing between them are not split onto separate lines
- a backslash-newline with no blank around it stays that way: `x=\⏎y` is not `x= y`
- a script ending in a bare `\`, or in a here-document with no body yet, gets no newline after it

The parser also limits how deeply constructs nest, and reports input beyond that as a finding.

Some bash is read differently from bash itself, as in the Rust crate: `time -p` before a compound command, `coproc x=(…)`, `function f ( a )` and an operator or assignment split by a backslash-newline are misread or refused, and a few scripts bash refuses are accepted, such as a leading `;`.

## Performance vs Rust `onix/rune`

Best process time over repeated runs, startup included: `fol 0.6.1` release build (`0.54 MiB`) against Rust `opt-level = 3`, on an i7-13700KF that was busy with other work. Repeats differed by up to 25%, so read these as parity rather than as a ranking.

| Input | Command | Rust `onix/rune` | FOL `libbash` |
| :--- | :--- | ---: | ---: |
| 3.8 MB of joined scripts | `check` | 208 ms | 198 ms |
| 3.8 MB of joined scripts | `fmt` | 236 ms | 223 ms |
| 95 KB `git` completion | `check` | 6.2 ms | 6.0 ms |
| 95 KB `git` completion | `fmt` | 8.6 ms | 7.9 ms |
| 61 KB nixpkgs `setup` | `check` | 3.8 ms | 4.4 ms |
| 61 KB nixpkgs `setup` | `fmt` | 4.7 ms | 4.7 ms |
| `echo hi` | `check` | 1.0 ms | 1.0 ms |

Peak memory on the 3.8 MB input is 224 MB, against 123 MB for Rust.

## Building & Testing

Requires the [FOL](https://github.com/fol-lang/fol) toolchain (`>= 0.11.1`, provided by `flake.nix`). Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make build            # release binary -> .fol/install/bin/libbash
oslo make test             # run the test suites
LIBBASH_CORPUS=DIR oslo make test   # and check every .sh and .bash file under DIR
oslo make check            # typecheck and verify proofs
oslo make verify           # fmt-check + check + test
oslo make install          # install into $PREFIX/bin (default ~/.local/bin)
```

Or invoke `fol` directly:

```sh
fol code --profile release build
fol code test
```

## License

MIT. See [LICENSE](LICENSE).
