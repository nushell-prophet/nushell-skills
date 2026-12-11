# dotnu — scripts that embed their own output, plus module tooling

Where numd makes markdown executable, dotnu goes the other way: a plain `.nu` script carries its own captured output as comments.
The file stays a valid, runnable Nushell script whether or not dotnu is installed — the literate layer is pure convention.

## The embed convention

The capture marker is a pipeline ending in `| print $in`.
To native Nushell that suffix is an ordinary print; to dotnu it marks "capture this line's output here".
The captured output is written below the line as `# => ` comments.

Before:

```nushell
40 + 2 | print $in

[[name type]; [foo file] [bar dir]] | print $in
```

After `dotnu embeds-update file.nu`:

```nushell
40 + 2 | print $in
# => 42

[[name type]; [foo file] [bar dir]] | print $in
# => ╭───┬──────┬──────╮
# => │ # │ name │ type │
# => ├───┼──────┼──────┤
# => │ 0 │ foo  │ file │
# => │ 1 │ bar  │ dir  │
# => ╰───┴──────┴──────╯
```

`embeds-update` strips all existing `# =>` lines first, then re-captures — so stale or hand-edited annotations are always overwritten and the operation is idempotent.
Annotations are placed by source-line identity, not execution order.

### The embed command family

- `dotnu embeds-update <file.nu>` — run the script, refresh every `# =>` block.
  `--echo` prints instead of saving; a piped-in string returns a string.
- `dotnu embeds-remove` — strip all `# =>` lines (markers stay).
- `dotnu embed-add` — from the REPL: append the pipeline you just ran, with its output, to a capture file.

`embed-add` reconstructs the command from sqlite history (errors on txt history).
It is an `--env` command: `--capture-path` sticks for the session (default file `dotnu-embeds-capture.nu`).
Typical REPL beat: you run something interesting, then `| dotnu embed-add --pipe-further` on the same line — the pipeline and its result are appended to the capture file while the data flows on.
The capture file accumulates a session's worth of proven pipelines, ready for `embeds-update` refreshes later.

### Rules for reliable embeds

- Keep `| print $in` on **top-level** lines only.
  A marker inside a `def` or a loop that fires more than once produces more captures than capture points, and dotnu fail-fasts on the mismatch.
- Captures run under `nu -n` in the script's own directory — your interactive `$env` and config are invisible.
  Output reflects a bare Nushell, which is what makes it reproducible.
  A script piped in with no file path runs in the working directory of the caller.
- The changed script runs as a file: a copy `.<stem>-dotnu-temp-<8 random chars>.nu` next to the script, deleted after the run, also when the script fails.
  So `$env.FILE_PWD`, `path self` and `use` of a module next to the script work as under `nu script.nu`,
  and a script with `def main` runs its top level and then `main`.
  The differences from `nu script.nu`:
  - `path self` and `$env.CURRENT_FILE` name the copy, not the script.
  - `glob` in the folder of the script finds the copy; on Linux and macOS `ls` and `fd` skip it, because its name starts with a dot.
  - `nu parent/script.nu` keeps the working directory of the caller, so a relative path can pass under `embeds-update` and fail under plain `nu`.
    A first line `cd $env.FILE_PWD` makes the two runs agree.
  - If `nu` stops before the end (Ctrl-C), the copy stays next to the script.

### One-shot side effects — keep writes out of the executable path

numd marks a block `run-once`; dotnu has no such fence — and doesn't need one.
A doc over a stateful system (an append-only store, a graph, a ledger) embeds only *reads*.
The writes ran once, outside the doc; quote each one as a comment at the point where its result is read:

```nushell
#   written once:  nu-cybergraph-git link add <new> <old>   (×22)
ls cybergraph/links | length | print $in
# => 30
```

The doc stays idempotent — `embeds-update` can re-run it forever — while the reader still gets the write → read story in source order.
If the underlying tool has its own idempotence guard (a duplicate write fails loudly), note that in the header comment: an accidental re-run of the quoted write then trips the guard instead of corrupting state.

## `dotnu expand-code` — pipelines that write code

The inverse of embeds: a `#** <pipeline>` directive line generates real code lines between itself and a `#**end` marker.
Re-running refreshes only the generated lines.

```nushell
#** ls *.nu | where name != 'mod.nu' | get name | each { $"export use ($in) *" } | to text
#**end
```

After `dotnu expand-code mod.nu`:

```nushell
#** ls *.nu | where name != 'mod.nu' | get name | each { $"export use ($in) *" } | to text
export use config.nu *
export use greet.nu *
export use history.nu *
#**end
```

The classic use is exactly this one — a `mod.nu` whose re-export list maintains itself.
Relative paths in the directive resolve against the file's directory; the pipeline runs with `--no-config-file` so nothing leaks in.
Unclosed `#**`, empty pipeline, or stray `#**end` are hard errors.

## `dotnu examples-update` — living `@example` results

Finds every `@example { code } --result <value>` attribute in a file (via AST, so strings and comments can't false-positive), executes each example in a clean `nu -n`, and rewrites the `--result` value in place.
A failing example is skipped with a stderr warning — the file is never corrupted.
This keeps documentation examples honest the same way numd keeps READMEs honest: run the updater, read the diff.

## `dotnu set-x` — step-through with timings

The `bash set -x` analogue.
Splits a script on blank lines and generates `<file>_setx.nu` where each block is echoed (`nu-highlight`ed) before running and timed after:

```nushell
dotnu set-x slow-script.nu     # writes slow-script_setx.nu, pre-fills `source ...` in your prompt
dotnu set-x slow-script.nu --echo   # print the instrumented script instead
```

Each block prints its elapsed time in grey — the quickest way to find which stanza of a script eats the runtime.
`--regex` changes the block-splitting pattern.

## Module analysis and surgery

- `dotnu dependencies ...paths` — who calls whom.
  A table of `caller, filename_of_caller, callee, step` across module files, AST-based, transitive (`step` = call depth).
  `--keep-builtins` includes builtins; `--definitions-only` just lists defined commands.
- `dotnu filter-commands-with-no-tests` — pipe `dependencies` output in → commands no test reaches.
  A caller counts as a test when its name contains `test` or its file matches `^test.*\.nu$`.
- `dotnu list-module-exports <path>` — everything a module file exports, including through `export use` re-exports.
- `dotnu list-module-interface <path>` — the callable surface after `use`; resolves `def main` / `def 'main sub'` naming.
- `dotnu module-commands-code-to-record <path>` — record of `{command-name: source}` for every def in a module.
- `dotnu extract-module-command <module> <command>` — pull one command plus its whole custom-command dependency cascade out of a module into a single self-contained, parse-checked script.

Test-coverage audit as a one-liner:

```nushell
glob dotnu/*.nu | append [tests/test_commands.nu toolkit.nu]
| dotnu dependencies ...$in
| dotnu filter-commands-with-no-tests
```

### `extract-module-command --vars` — a debug scaffold

With `--vars` (or `--set-vars {flag: true}`), the target command's parameters become editable `let` bindings between `#dotnu-vars-start` / `#dotnu-vars-end` markers and the body is unwrapped to top level — sourcing the file runs the command's body with those variables in scope, so you can step through a module command as a plain script.
With `--output`, your edited values survive re-extraction (`--clear-vars` resets them).

Safety: extraction refuses modules with `export-env` blocks unless `--allow-export-env` (importing a module runs those blocks).
Even allowed, `export-env` content is not carried into the extract — env-dependent commands will extract but may break at runtime.

## `dotnu generate-numd` — the bridge to numd

```nushell
open script.nu | dotnu generate-numd | save script.md
```

Splits a script on blank lines and wraps each block in a ```` ```nu ```` fence — a `.nu` file becomes a numd markdown document, ready for prose between the blocks.
This is the promotion path: REPL capture → `.nu` script with embeds → markdown article.

## Gotchas

- Default is **save in place** for `embeds-update`, `expand-code`, `examples-update`; `set-x` saves `<name>_setx.nu` beside the file. Use `--echo` to preview; `embeds-update` and `expand-code` also return a string when a script is piped in.
  Same discipline as numd: commit first, run, read the diff.
- `embed-add` needs sqlite history and remembers `--capture-path` per session.
- All execution paths use a clean `nu -n` — reproducible, but blind to your config.
- On Windows, CRLF is normalized to LF; output always ends with a single trailing newline.
