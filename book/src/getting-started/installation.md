# Installation & Building

`libbash` is written in pure [FOL](https://github.com/fol-lang/fol) with no third-party dependencies beyond the internal FOL `std` package. It requires a FOL toolchain of version **0.6.1 or newer**.

## Development Shell with Nix Flake

The repository includes a `flake.nix` that provisions the `fol` toolchain alongside `clang`, `mold`, `pkg-config`, and `git-cliff`:

```sh
nix develop
```

If you use `direnv`, allow the repository environment so the flake shell activates automatically when entering the directory.

## Building with `oslo make`

Project recipes are defined in `.make.lua` for [oslo](https://github.com/termworks/oslo). Run `oslo make` to list available recipes, or invoke them directly:

```sh
oslo make build            # release binary -> .fol/install/bin/libbash (alias: b)
oslo make test             # run all unit, sweep, CLI, and optional corpus suites (alias: t)
oslo make check            # typecheck and verify proofs without building (alias: vet)
oslo make verify           # full local gate: fmt-check + check + test (alias: v)
oslo make fmt              # format all .fol sources with `fol tool format`
oslo make fmt-check        # fail if any .fol source is unformatted
oslo make clean            # remove .fol and build outputs
oslo make compile          # clean, then build (alias: c)
oslo make install          # build and install into $PREFIX/bin (default ~/.local/bin)
oslo make uninstall        # remove $PREFIX/bin/libbash
oslo make version          # print checkout version (from git tag or build.fol)
```

### Environment Variables for `oslo make`

- `PROFILE` — build profile passed to `fol code --profile <PROFILE> build` (defaults to `release`).
- `PREFIX` — installation prefix for `oslo make install` / `uninstall` (defaults to `$HOME/.local`).
- `LIBBASH_CORPUS` — directory of `.sh` and `.bash` files scanned by `corpus_suite` during `oslo make test`:

```sh
LIBBASH_CORPUS=/path/to/shell/scripts oslo make test
```

### Running via `oslo make run`

To execute `libbash` directly through the build system, pass bare arguments normally and dashed flags inside `--args`:

```sh
oslo make run check script.sh
oslo make run fmt --args "--indent 2 script.sh"
```

## Building Directly with `fol`

You can bypass `oslo make` and invoke the FOL compiler directly using the project's `build.fol`:

```sh
# Release executable -> .fol/install/bin/libbash
fol code --profile release build

# Run the test executable (`libbash-test`, root `test/main.fol`)
fol code test

# Typecheck without emitting a binary
fol code check

# Run the CLI binary directly
fol code run -- parse script.sh
```

`build.fol` configures both the `libbash` executable (`src/main.fol`) and the `libbash-test` test target (`test/main.fol`) using the `memo` memory model (`fol_model = "memo"`) and the internal `std` dependency:

```fol
pro[] build(): non = {
    var build = .build();
    build.require_fol({ minimum = "0.11.1" });
    build.meta({ name = "libbash", version = "0.2.1" });
    build.add_dep({ alias = "std", source = "internal", target = "standard" });
    var graph = build.graph();
    var app = graph.add_exe({
        name = "libbash",
        root = "src/main.fol",
        fol_model = "memo",
    });
    graph.install(app);
    graph.add_run(app);
    var tests = graph.add_test({
        name = "libbash-test",
        root = "test/main.fol",
        fol_model = "memo",
    });
    return;
};
```

## Using `libbash` as a FOL Library

To import `libbash` from another FOL package, declare a local path dependency pointing at `libbash/src`:

```fol
use std: pkg = {"std"};
use libbash: loc = {"../libbash/src"};
```

Once imported, all submodules are accessible under the `libbash::` namespace:

- `libbash::source`
- `libbash::tree`
- `libbash::diag`
- `libbash::lex`
- `libbash::parse`
- `libbash::ast`
- `libbash::format`
- `libbash::app`
