# Repository Utilities (toolkit.nu)

Use a `toolkit.nu` file at the repository root for development commands.
This provides a unified interface via subcommands.

## Structure

```nushell
# toolkit.nu - repository development utilities
use module/commands.nu *
use module

export def main [] { }  # Help message or list subcommands

# Subcommands use 'main <name>' pattern
export def 'main test' [
    --json   # force machine-readable JSON even on a terminal
    --pretty # force the human view even when piped
    --all    # human view: also list passing tests
    --update # accept changes: stage modified files
    --fail   # exit with non-zero code if any tests fail (for CI)
] {
    # collect-* are pure: they return rows and print nothing. Rendering happens once, here.
    let results = (collect-unit-results) | append (collect-integration-results --update=$update)
    if (machine-mode --json=$json --pretty=$pretty) {
        print ($results | to json --raw)
    } else {
        print-human $results --all=$all --update=$update
    }
    if $fail and ($results | where status == 'failed' | is-not-empty) { exit 1 }
}

export def 'main test-unit' [--json --pretty --all] { ... }
export def 'main test-integration' [--json --pretty --all --update] { ... }
export def 'main release' [--major --minor] { ... }
```

Split compute from rendering: `collect-*` functions return flat rows and print nothing, so every entry point (`test`, `test-unit`, `test-integration`) shares one renderer and one output-mode decision.
See [Output Mode](#output-mode-auto-detect-failures-only) below.

Since 0.118, `nu toolkit.nu <subcommand> <args>` gives each argument to `main` as text, never as code.
On 0.117 an argument such as `'--x;print INJECTED'`, `'o>' out.txt` or `'...$env.PATH'` ran or expanded: the first printed `INJECTED`, the second wrote a file; now each one arrives as the same string.
A typed parameter still converts its argument: `nu toolkit.nu test 5` gives an `int`, and `'(1 + 2)'` there is a parse error, not `3`.

`exit` inside a closure ends the script, whatever command reads the stream: `[1 2 3] | each {|x| if $x == 2 { exit 7 }; $x } | last` exits with 7 (0.118); 0.117 printed `3`, ran the rest of the script and exited 0.
`do --ignore-errors` does not hide an `exit` either; on 0.117 it ignored the `exit` and the script went on.
An error in an item that `last`, `skip`, `get` or a similar command drops also stops the script now; on 0.117 the run went on with exit code 0.

A `try` without `catch` sets `$env.LAST_EXIT_CODE` to the code of the failure that it handled, or 1 when the error has none (0.118): after `try { ^sh -c 'exit 7' }` it is 7, where 0.117 kept the old code.
A subcommand that reads `$env.LAST_EXIT_CODE` after such a `try` sees that failure, so reset it with `$env.LAST_EXIT_CODE = 0` where the failure is expected.
The exit code of the script does not change: a script that ends with `try { ^false }` still exits 0.

## Common Subcommands

- `main test` — run all tests (unit + integration)
- `main test-unit` — run unit tests with nutest
- `main test-integration` — run snapshot/integration tests
- `main release` — version bump, tag, and push

## Test Result Format

Return consistent structures for machine processing:

```nushell
{type: 'unit' name: $row.test status: 'passed' file: null message: null}
{type: 'integration' name: $name status: 'changed' file: $output_file message: null}
```

- Status values: `passed`, `failed`, `changed` (for snapshot tests).
- `status` is your own vocabulary — note it is **not** nutest's `result` column (`PASS`/`FAIL`).
  Document this next to the schema; guessing `result` is a common trip.
- `message` holds the assertion text on failure (`null` otherwise), so the machine channel tells a consumer not just *what* failed but *why*.
  For unit tests read it from nutest's `output.msg`; for integration tests from the caught error's `msg`.

## Output Mode: auto-detect, failures-only

The default consumer of a test runner is often an agent, not a human at a terminal.
Design the output for both — without making either pass a flag in the common case.

**Detect the consumer with `is-terminal --stdout`, not `$nu.is-interactive`.**
A terminal means a human is watching; a pipe or redirect means an agent or CI is capturing.
`$nu.is-interactive` is the wrong signal — it reports REPL-ness, not human-ness: it is `false` for *any* `nu toolkit.nu ...` script run, a human at the terminal included, so it cannot tell the two consumers apart.
Under `nu --mcp` it is `false` since 0.117 and was `true` before (source-checked, #19153), so it does not mark an agent either.

```nushell
def machine-mode [--json --pretty]: nothing -> bool {
    if $pretty { return false }  # force the human view even when piped
    if $json { return true }     # force JSON even on a terminal
    not (is-terminal --stdout)   # else: pipe/redirect -> machine, terminal -> human
}

export def 'main test-unit' [
    --json   # force machine-readable JSON even on a terminal
    --pretty # force the human view even when piped
    --all    # human view: also list passing tests (default: failures only)
] {
    let flat = collect-unit-results  # pure: returns rows, prints nothing
    if (machine-mode --json=$json --pretty=$pretty) {
        $flat | to json --raw
    } else {
        print-human $flat --all=$all
    }
}
```

**The human view shows only non-passing tests, then a summary — and returns nothing.**

```nushell
def print-human [flat: table --all] {
    let to_show = if $all { $flat } else { $flat | where status != 'passed' }
    $to_show | each {|r| print-test-result $r }
    print-summary $flat  # "N passed, M failed" — always, even on all-pass
}
```

Two rules make this safe:

- **Return nothing in the human branch.**
  A returned table auto-renders through the implicit `table` command and truncates to 80 cols when stdout is not a wide terminal — cutting the `status` column, the one verdict that matters.
  The `print` lines are the human view; don't *also* return the table.
- **Flag polarity: failures are always loud; `--all` only *un-hides* passes.**
  Never a `--failures` flag that implies passes show by default — that could suppress a failure by accident.
  The summary always prints the pass count, so an all-pass run is one reassuring line, not silence.

**The JSON channel always carries every row.**
Failures-only trimming is a human-view choice; a machine consumer filters itself.
Serialize to JSON (not a bare Nushell table) because structured values don't survive crossing the `nu toolkit.nu ...` subprocess boundary.
Route status notes (`Staged: …`, "nutest not found") to stderr with `print --stderr` so they never corrupt the JSON on stdout.

## Conditional Module Availability

Check if optional module is available before using it:

```nushell
def update-dotnu-embeds [] {
    scope modules
    | where name == 'dotnu'
    | is-empty
    | if $in { return }

    dotnu embeds-update tests/dotnu-test.nu
}
```

## Const for Module Path Construction

Use `const` with `path join` for cross-platform module imports:

```nushell
# Cross-platform path to internal module
const numdinternals = ([numd commands.nu] | path join)
use $numdinternals [ build-modified-path compute-change-stats ]
```

## Commit Messages

Use Conventional commit format:

```
refactor: simplify closures using $in instead of named parameters
feat: add --ignore-git-check flag and error on uncommitted changes
fix: preserve existing $env.numd fields in load-config
```

- `feat:` — new features
- `fix:` — bug fixes
- `refactor:` — code changes without behavior change
- `test:` — test changes
- `docs:` — documentation only
- `chore:` — maintenance tasks
