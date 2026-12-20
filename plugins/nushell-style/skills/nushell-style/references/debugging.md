# Debugging with `--ide-check`

Use `nu --ide-check` for static analysis—outputs structured JSON diagnostics with precise spans.

## What It Catches

Caught statically:

- Undefined variable — `Variable not found.`
- Type mismatch — `Type mismatch.`
  Since 0.118 this includes a cell path: in `let x: string = $r.a` with `$r = {a: 5}`, the script fails before its first line runs; 0.117 ran the lines before it and failed at runtime.
  A `?` member does not turn the check off: `let x: string = $r.a?` fails too.
- Argument of the wrong type — `Parse mismatch: expected int.`
- Missing argument — `Missing required positional argument.`
- Wrong flag — ``The `ls` command doesn't have flag `nope`.``
- Pipeline type error — `Command does not support string input.`
- Unclosed delimiters — `Unclosed delimiter.`
- `else` at the start of a line (0.118) — `` `else` must directly follow the closing `}` of an `if` block. ``
  On 0.117 the `if` branch ran, and then `else` failed as an external command.
- A `def` with a declared output type whose `if` or `match` has no branch of that type (0.118) — `Command output doesn't match string.`
  This also holds for `let y = if ...` in the body and for branches that all `exit`.
  On 0.117 none of these was caught, and at runtime the command returned the wrong type with no error.
  One branch of the right type is still enough to pass: `if $x > 0 { 1 } else { 'a' }` under `-> string` is not caught, and at runtime it returns an `int` with no error.
- A `const` that runs a command that cannot run at parse time — `Not a const command: This command cannot run at parse time.`
  Since 0.118 such an error is one line, and its span is the failed part, such as `into int` in `const d = ('abc' | into int)`; 0.117 put the whole error report into `message`.

Not caught:

- Unknown command — runtime only (could be external)
- `break` or `continue` outside a loop (`nu::compile::not_in_a_loop`) — the script stops before its first line runs, yet `--ide-check` prints nothing.
  Since 0.117 this also holds for a closure inside `catch` or `finally`; 0.116 started such a script, and its `catch` failed only when it ran.
- An error in the code of an `@example` block (0.118).
  Nushell makes it the warning `nu::parser::invalid_example`: `use` and `def` still load, and running the file prints the warning.
  `--ide-check` prints only parse errors, never warnings (source-checked: `src/ide.rs` reads `parse_errors` alone), so `dotnu diagnose` reports such a file as clean.
  `nu-check` returns `false` on it, and `nu-check --debug file.nu` prints it.
  On 0.117 such an error stopped the file from loading, and `--ide-check` reported it.
- A range literal that counts down, as `5..1` (0.118).
  It is the warning `nu::parser::range_counts_up`: `--ide-check`, `dotnu diagnose` and `nu-check` all report the file as clean, and only a run of the file prints the warning.
  An example written as a string (`@example "description" "mymod sub"`) is not checked at all.

## Parsing Diagnostics

Don't run `--ide-check` raw: it floods stdout with type hints, and its spans are byte offsets.
`dotnu diagnose file.nu` keeps only real diagnostics and resolves each span to a line number, the source line, and the exact flagged text:

```nushell no-run
dotnu diagnose file.nu
# => ╭───┬──────┬──────────┬─────────────────────┬──────────────────┬────────────╮
# => │ # │ line │ severity │       message       │      source      │    span    │
# => ├───┼──────┼──────────┼─────────────────────┼──────────────────┼────────────┤
# => │ 0 │    2 │ Error    │ Variable not found. │ print $undefined │ $undefined │
# => ╰───┴──────┴──────────┴─────────────────────┴──────────────────┴────────────╯
```

To see how it works: `view source dotnu diagnose` (it's a short wrapper over `nu --ide-check 10`).
If dotnu isn't available, that source is trivial to inline.

## Agent Workflow

1. When you finish writing or editing a `.nu` file, run `dotnu diagnose` on it before considering it done
2. If the file has `@example` blocks, also run `nu-check --debug file.nu` (`--as-module` for a module): it prints the first parse error, and an example error only when the file has no other parse error.
   It exits 1 under `nu --commands` when it finds an error.
3. When both are clean, there are no static errors; then run the file for runtime errors

At runtime, a record, list or table that fails a type annotation gives `nu::shell::type_mismatch` with a `help:` line (0.118).
It names each missing field and each field or item of the wrong type, such as ``field `a`: expected int, got string``, `` missing field `h: int` ``, or ``item `tags.1`: expected string, got int``.
A list names only its first failing item.

An empty result means "no errors" only if the file was read.
Before 0.116, raw `nu --ide-check` on a path it could not read printed nothing and exited 0, which looks exactly like a clean file.
Since 0.116 it prints `File not found` and exits 1.
`dotnu diagnose` was already safe, because it opens the file itself first.
Note that `--ide-check` exits 0 even when it reports diagnostics, so check its output, not its exit code.

## Inspect a Block: `explain` and `debug profile`

`explain { ... }` returns one row per command call, with its arguments in `cmd_args`.
Since 0.118 it evaluates no argument, so it is safe on a block with side effects.
A literal, a constant or a bare variable shows its value, and any other argument shows its source text and parsed type: in `explain { print $r.a }` the `name` of the argument is `$r.a`.
On 0.117 it panicked on `else if`, ran the command of an `alias` line, and gave `1` as the `name` of `$r.a`.

`debug profile { ... }` returns one row per profiled element, with `depth`, `source` and `duration_ms`.
A multi-line `source` is cut to its first line and `...`, such as `{|x| ...`.
Since 0.118 `--expand-source` puts the whole text there; on 0.117 the flag had no effect.
