# Quickstart

This guide walks through the four most common tasks with `libbash` as a FOL library: parsing a script, checking cleanliness and completeness, walking the typed AST, and formatting shell code.

## Parsing a Script and Checking Cleanliness

Use `libbash::parse::parse` for a `str` (or `libbash::parse::parse_bytes` for a `vec[u8]`). The returned `libbash::parse::Parsed` record always contains both `.tree` and `.errors`.

```fol
use std: pkg = {"std"};
use libbash: loc = {"../libbash/src"};

pro[] main(): int = {
    var parsed: libbash::parse::Parsed = libbash::parse::parse("echo hello; ls -la");
    if (not libbash::parse::is_clean([bor]parsed)) {
        var[mut] i: int = 0;
        while (i < .len(parsed.errors)) {
            var err: libbash::diag::Diag = parsed.errors[i];
            var place: libbash::source::Place = libbash::source::line_col([bor]parsed.tree.source, err.span.start);
            std::io::echo_str(.int_to_str(place.line) + ":" + .int_to_str(place.column) + ": " + err.message);
            i = i + 1;
        };
        return 1;
    };

    // Lossless guarantee: reconstructing the tree always yields the exact input.
    std::io::echo_str(libbash::tree::reconstruct([bor]parsed.tree));
    return 0;
};
```

## Walking the Typed AST

Every element in a `libbash::tree::Tree` is addressed by an integer ID (`int`). When an optional element is absent, `libbash::ast` and `libbash::tree` return `-1`.

The following example lists the literal command name and arguments of every top-level simple command in a script:

```fol
use std: pkg = {"std"};
use libbash: loc = {"../libbash/src"};

pro print_commands(t[bor]: libbash::tree::Tree): non = {
    var items: vec[int] = libbash::ast::script_items(t);
    var[mut] i: int = 0;
    while (i < .len(items)) {
        var command: int = libbash::ast::command_of(t, items[i]);
        if (command >= 0 and libbash::tree::kind_of(t, command) == libbash::tree::SIMPLE_COMMAND) {
            var name: libbash::ast::Literal = libbash::ast::literal(t, libbash::ast::word_of(t, command));
            if (name.known) {
                std::io::echo_str("command: " + name.text);
            };
            var args: vec[int] = libbash::ast::arguments(t, command);
            var[mut] j: int = 0;
            while (j < .len(args)) {
                var arg: libbash::ast::Literal = libbash::ast::literal(t, args[j]);
                if (arg.known) {
                    std::io::echo_str("  arg (literal): " + arg.text);
                } else {
                    std::io::echo_str("  arg (dynamic): " + libbash::tree::element_text(t, args[j]));
                };
                j = j + 1;
            };
        };
        i = i + 1;
    };
    return;
};

pro[] main(): int = {
    var parsed: libbash::parse::Parsed = libbash::parse::parse("echo 'hello world' \"$USER\"; ls -l");
    print_commands([bor]parsed.tree);
    return 0;
};
```

Notice how `libbash::ast::literal` unquotes `'hello world'` into `known = true, text = "hello world"`, while `"$USER"` returns `known = false` because it expands at runtime.

## Interactive Prompt Completeness

If you are building a shell REPL or line editor, use `libbash::parse::completeness` to decide whether to run the buffer, ask for a continuation line, or show a syntax error:

```fol
use std: pkg = {"std"};
use libbash: loc = {"../libbash/src"};

pro check_prompt(line: str): non = {
    var parsed: libbash::parse::Parsed = libbash::parse::parse(line);
    var state: int = libbash::parse::completeness([bor]parsed);
    if (state == libbash::diag::COMPLETE) {
        std::io::echo_str("ready to run");
    } else if (state == libbash::diag::UNFINISHED) {
        std::io::echo_str("read another line (PS2)");
    } else {
        std::io::echo_str("syntax error: " + parsed.errors[0].message);
    };
    return;
};
```

For example:
- `"if a; then b"` -> `diag::UNFINISHED` (missing `fi`, hit end of input)
- `"a &&"` -> `diag::UNFINISHED` (trailing operator at end of input)
- `"echo 'abc"` -> `diag::UNFINISHED` (unclosed single quote)
- `"done"` -> `diag::INVALID` (unexpected reserved word; appending more lines cannot fix it)

## Formatting Shell Scripts

`libbash::format::format` formats a script with the default 4-space indentation, returning `str / vec[diag::Diag]`. Scripts with parse errors are refused rather than silently corrupted:

```fol
use std: pkg = {"std"};
use libbash: loc = {"../libbash/src"};

pro[] main(): int = {
    // Default 4-space indentation
    var clean: str = libbash::format::format("if a;then b;fi") || "";
    std::io::write(clean);
    // Output:
    // if a; then
    //     b
    // fi

    // Custom indentation (e.g., tabs or 2 spaces)
    var opts: libbash::format::Options = { indent = "  " };
    var two_spaces: str = libbash::format::format_with("while x; do y; done", opts) || "";
    std::io::write(two_spaces);
    return 0;
};
```

If you already hold a parsed `libbash::tree::Tree` (even one containing `ERROR` nodes), you can call `libbash::format::format_tree([bor]parsed.tree, opts)` directly; any `ERROR` node is copied verbatim.

## Inspecting Trees and Tokens from the CLI

Once built, the `libbash` executable provides instant inspection commands:

```sh
echo 'if a; then echo "hi $name"; fi' | libbash parse
echo 'echo a > out.txt' | libbash tokens
echo 'if a;then b;fi' | libbash fmt --indent 2
libbash check script.sh
```

See [Command-Line Interface](../cli.md) for the complete CLI reference.
