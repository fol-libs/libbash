# Acknowledgments

`libbash` is a pure-FOL lossless, error-recovering Bash and POSIX shell parser,
typed syntax tree, and formatter. It builds on the design and work of the
following projects and standards.

## onix-os/rune

- Repository: https://github.com/onix-os/rune
- License: MIT
- Author: Trim Bresilla / OnixOS

`libbash` is a direct FOL port of `onix-os/rune`, maintaining byte-for-byte
parity on tokens, lossless concrete syntax trees, and error-recovery findings
across shell corpora, plus formatting refinements.

## Design & Grammar Foundations

- **GNU Bash** (Chet Ramey & Free Software Foundation) and the **POSIX Shell
  Command Language** (IEEE Std 1003.1) for the shell grammar, quoting,
  redirection, expansion, and here-document specifications.
- **Lossless Concrete Syntax Tree (CST) & Typed View Architecture** popularized
  by [`rust-analyzer`](https://github.com/rust-lang/rust-analyzer) /
  [`rowan`](https://github.com/rust-analyzer/rowan) (MIT / Apache-2.0), which
  inspired storing every source byte (including trivia and error nodes) so
  formatting and recovery share one representation.
- **[`reubeno/brush`](https://github.com/reubeno/brush)** (MIT, Reuben Olinsky
  & contributors) for the `Complete` / `Incomplete` / `Invalid` interactive
  input-completeness model carried forward through `onix-os/rune`.
