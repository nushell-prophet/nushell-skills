# Testing Infrastructure

## Running Nushell from Bash (Agent Escaping)

**⚠ `nu --commands` (`nu -c`) is broken for `!=` and `!~`** — the Bash tool escapes `!` → `\!` before the shell sees it.
Both single and double quotes are affected.
This is not a bash issue — it happens at the tool level.

```bash
# BROKEN: Bash tool turns != into \!=
nu --commands 'where status != "done"'     # → \!= → parse error
nu --commands "where name !~ 'test'"       # → \!~ → parse error

# SAFE: operators without ! work fine
nu --commands 'where status == "done"'     # ✓
nu --commands 'where name =~ "test"'       # ✓
nu --commands '"x" not-in ["y"]'           # ✓
```

**Fix 1 — inline heredoc** (preferred for short snippets):

```bash
nu --commands "$(cat << 'EOF'
if ($data | is-not-empty) { print 'has data' }
$data | where name !~ 'skip'
EOF
)"
```

**Fix 2 — temp file** (preferred for longer code):

```bash
cat > /tmp/test.nu << 'EOF'
let data = [{a: 1}, {a: 2}]
if ($data | is-not-empty) {
    print 'has data'
}
$data | where a != 1 | to nuon
EOF
nu /tmp/test.nu
```

Both use quoted heredoc (`<< 'EOF'`) which bypasses the escaping entirely.

## Unit Tests with nutest

Use the [nutest](https://github.com/vyadh/nutest) framework for unit tests.
The tags nutest looks for — `@test`, `@ignore`, `@before-each`, `@after-each`, `@before-all`, `@after-all` — are defined by the standard library's `std/testing` (each one an alias of `echo`).
A test file must `use std/testing *`: without it the first tag is an unknown command, and nutest reports the whole suite as a `nu::parser::unknown_command` error.
`@example` is different — it is built into Nushell (`attr example`) and needs no import.

### Test File Structure

```nushell
# tests/test_commands.nu
use std/assert
use std/testing *

# Import all custom commands (including internals) for testability
use ../module/commands.nu *

@test
def 'command-name handles specific case' [] {
    let result = 'input' | command-name

    assert equal $result 'expected'
}

@test
def 'command-name with edge case' [] {
    let result = '' | command-name

    assert equal ($result | length) 0
}
```

### Test Naming Convention

Use descriptive names with the command being tested:

```nushell
@test
def 'extract-command-name handles export def' [] { ... }

@test
def 'extract-command-name handles simple def' [] { ... }

@test
def 'dependencies excludes calls inside attribute blocks' [] { ... }
```

**A test name is prose: letters, digits, spaces and hyphens only.**
A test name is a command name — see "A command name is prose, not code" in SKILL.md — and nutest re-parses it.
Its suite descriptor interpolates the name twice:

```nushell
{ name: "the record signer's endorsement", type: "test", execute: { the record signer's endorsement } }
```

The second one is a bare command call inside a block, so the parser reads every character.
An apostrophe there opens a string that never closes, and **every test in the file** fails with `nu::parser::unclosed_delimiter` / "Unclosed delimiter."
The error dump is the generated suite line, which holds every test name of the file.
Only the `opens here` label under that line points at the quote that caused it:

```nushell
# WRONG — takes the whole suite file down, 19 tests failing on one name
def "the endorsement reported is the record signer's" [] { ... }

# CORRECT
def 'the endorsement reported belongs to the record signer' [] { ... }
```

Measured on 0.117 and 0.118, one bad name next to one good test in the file:

- every test in the file fails: `'` `` ` `` `"` `)` `]` and an unbalanced `{`;
- only the test with that name fails: `|`;
- both pass: a balanced `{a: 1}` and a `$var`, because the parser matches the longest defined command name first.

A name that passes is still bad naming when it carries a code fragment, and the next generator that reads that name need not be so forgiving.

In other cases the `def` itself fails, and nutest reports the whole file as an error before any test runs:

- `(` or `[` in the name: `no space between name and parameters`;
- `#`, `^` or `%` in the name: `Command name not supported.`;
- since 0.117, also `Command name not supported.` when the first word is a number, a file size, a duration, a date or a range: `'2 items are merged'`, `'10kb file'`, `'1sec timeout'`, `'2024-01-01 report'`, `'1..3 range'`, `'nan handling'` — write `'merges 2 items'` (a word such as `null` or `true` is fine);
- since 0.117, also when a space is doubled, leading or trailing: `'a  b'`, `'a b '`.

Descriptive names are prose, and prose wants possessives and contractions.
Rewrite them: `X's Y` → `the Y of X`, `doesn't` → `does not`, `cannot`/`is not` instead of `can't`/`isn't`.
Say what is tested in words rather than pasting the value under test: `a record {a: 1} round-trips` → `a single-field record round-trips`.

Nushell's own standard library answers the same constraint the other way — its test runner re-emits names too, and it sidesteps the whole class by using bare identifiers (`str-dedent_leave_blankline_tab` in `crates/nu-std/tests/`).
That is safe, and unreadable in a failure report.
We keep the prose form: spaces and hyphens are not in the failure set, so the readable option costs nothing as long as the character rule above is followed.

### Setup and Teardown

Use `@before-each` and `@after-each` for test fixtures:

```nushell
@before-each
def setup [] {
    let temp = mktemp --directory
    {temp: $temp}
}

@after-each
def cleanup [] {
    let context = $in
    rm --recursive $context.temp
}

@test
def 'suite files with default glob' [] {
    let temp = $in.temp  # Access context from setup
    touch ($temp | path join 'test_foo.nu')
    # ... test logic
}
```

### Running Tests

```nushell
# Via toolkit
nu toolkit.nu test
nu toolkit.nu test-unit

# Direct nutest invocation
use nutest
nutest run-tests --path tests/ --match-suites 'test_commands' --returns table
```

A well-built runner auto-detects its consumer: a terminal gets a human view (failures + a summary), a pipe or redirect gets JSON.
Force with `--json` / `--pretty`; `--all` lists passing tests too.
See `toolkit.md`, "Output Mode: auto-detect, failures-only", for the pattern and why `is-terminal --stdout` (not `$nu.is-interactive`) is the right signal.

## Example Tests (`@example --result`)

Since 0.118, `nu-check examples <module>` runs each `@example` of a module that has a `--result`, and returns one row per example.
It takes a file, a directory or a module name, as `use` does.
The columns are `command`, `description`, `example`, `status`, `expected` and `actual`.
`status` is `pass`, `fail` (the output is not the `--result`) or `error` (the example did not parse or run; `actual` holds the error report).

```nushell
# mymod.nu
@example "adds one" { 1 | add-one } --result 2
@example "wrong result" { 1 | add-one } --result 3
@example "has no result" { 1 | add-one }
export def add-one [] { $in + 1 }
```

```nushell no-run
nu-check examples mymod.nu | select command description status expected actual | to nuon
# => [[command, description, status, expected, actual]; ["mymod add-one", "adds one", pass, 2, 2], ["mymod add-one", "wrong result", fail, 3, 2]]
```

- An example without `--result` does not run, so it is not tested.
- `--result null` means that the example returns `null`.
  Before 0.118 it counted as no `--result` (release notes only).
- An example on a command that the module does not export gives no row.
- An example that runs is real: it runs in the current directory, so a file that it writes stays on disk.
- The command returns rows and exits 0 even when an example fails.
  To fail a run, filter the rows.

One nutest test can cover every example of a module, so a broken example fails the suite with the unit tests:

```nushell
use std/assert
use std/testing *

const MODULE = path self ../module  # the directory: a path to mod.nu would name the module `mod`

@test
def 'every example of the module returns its result' [] {
    let bad = nu-check examples $MODULE | where status != pass
    assert equal ($bad | get description) []
}
```

The assertion names the descriptions of the examples that do not pass.
An example with a parse error, such as a flag that the command does not have, gets the status `error` when it has a `--result`.
Without a `--result` it gives no row, and only `nu-check` finds it: see "Not caught" in `debugging.md`.

## Snapshot/Integration Tests

Snapshot tests run commands and save output to files committed to git.
`git diff` reveals behavioral changes.

### Pattern

1. Define test as closure capturing the command to run
2. Save output with embedded source code as header
3. Use `git status --porcelain` to detect changes, a new untracked snapshot included
4. Optionally `--update` to stage changed files

```nushell
# Pure: collects rows and prints nothing. The entry point picks the output mode
# and renders — see toolkit.md "Output Mode: auto-detect, failures-only".
def collect-integration-results [--update]: nothing -> table {
    let results = [
        (
            run-snapshot-test 'dependencies' 'tests/output/deps.yaml' {
                glob tests/assets/*.nu | dependencies ...$in | to yaml
            }
        )
        (
            run-snapshot-test 'embeds-remove' 'tests/output/clean.nu' {
                open tests/assets/dirty.nu | embeds-remove
            }
        )
    ]

    if $update {
        $results | where status == 'changed' | each {|r|
            ^git add $r.file
            # stderr, so the note never corrupts JSON on stdout in machine mode
            print --stderr $'(ansi green)Staged:(ansi reset) ($r.file)'
        }
    }

    $results
}
```

### Snapshot Test Helper

For integration tests that compare output against committed files:

```nushell
def run-snapshot-test [name: string output_file: string command_src: closure] {
    # Embed source code as header comment for self-documentation
    let command_text = view source $command_src
        | lines | skip | drop | str trim
        | each { $'# ($in)' }
        | str join (char nl)

    try {
        # save --force creates missing parent directories (0.116+)
        $command_text + (char nl) + (do $command_src)
        | save --force $output_file

        # Not `git diff --quiet`: it exits 0 for an untracked file, so a new snapshot would pass without ever being staged.
        # Only the worktree column counts: an index-only entry (`M `, `A `) is a snapshot already accepted with --update.
        let status = if (^git status --porcelain -- $output_file | str substring 1..1) in ['' ' '] { 'passed' } else { 'changed' }
        {type: 'integration' name: $name status: $status file: $output_file message: null}
    } catch {|err|
        {type: 'integration' name: $name status: 'failed' file: $output_file message: $err.msg}
    }
}
```

### Lightweight Integration Test Helper

For tests that don't need embedded source headers:

```nushell
def run-integration-test [name: string command_src: closure] {
    try {
        do $command_src

        let status = if (^git status --porcelain -- $name | str substring 1..1) in ['' ' '] { 'passed' } else { 'changed' }
        {type: 'integration' name: ($name | path basename) status: $status file: $name message: null}
    } catch {|err|
        {type: 'integration' name: ($name | path basename) status: 'failed' file: $name message: $err.msg}
    }
}
```

### Parallel Integration Tests

Use `par-each --keep-order` for concurrent test execution with deterministic output:

```nushell
glob z_examples/*/*.md --exclude [*/*_with_no_output* */*_customized*]
| par-each --keep-order {|file|
    run-integration-test $file {
        numd render $file --eval (open --raw config.nu)
    }
}
# Chain additional test variants
| append (
    run-integration-test 'variant_width20' {
        numd render $file --echo --eval '$env.numd.table-width = 20' | save --force $target
    }
)
```

## Test Organization

```
repo/
├── toolkit.nu              # Development utilities
├── module/
│   ├── mod.nu              # Public API
│   └── commands.nu         # Implementation (export all for testing)
└── tests/
    ├── test_commands.nu    # Unit tests
    ├── assets/             # Test input files
    │   ├── example.nu
    │   └── edge-case.nu
    └── output/             # Snapshot outputs (committed to git)
        ├── deps.yaml
        └── clean.nu
```

## Assertion Patterns

```nushell
# Equality
assert equal $result 'expected'
assert equal ($result | length) 3

# Boolean conditions
assert ($result | str starts-with '# => ')
assert ($result =~ 'pattern')
assert ($result !~ 'unwanted')

# Negative assertions
assert ('item' not-in $list)
assert ($filtered | is-empty)

# With custom message
assert ($errors | is-empty) 'should have no errors'
```

## Test Grouping with Comments

Group related tests with section comments:

```nushell
# =============================================================================
# Tests for extract-command-name
# =============================================================================

@test
def 'extract-command-name handles export def' [] { ... }

@test
def 'extract-command-name handles simple def' [] { ... }

# =============================================================================
# Tests for dependencies
# =============================================================================

@test
def 'dependencies returns table with expected columns' [] { ... }
```

## Embedded Output Tests (dotnu embeds)

For interactive development and inline documentation, use dotnu's embeds system.
Commands ending with `| print $in` become capture points where output is embedded as `# => ` comments.

### Capture Point Pattern

```nushell
# Script with capture points
ls | length | print $in
# => 42

[a b] | str join ', ' | print $in
# => a, b
```

### Workflow

```nushell
# 1. Add capture point interactively (from REPL after running a command);
#    --capture-path names the target file once, later calls remember it
some-command | dotnu embed-add --capture-path my-script.nu

# 2. Update all embedded outputs in a file
dotnu embeds-update my-script.nu

# 3. Remove all embedded outputs (clean script)
open my-script.nu | dotnu embeds-remove
```

### Use Cases

- **Self-documenting scripts**: Output embedded next to commands that produce it
- **Regression detection**: `git diff` shows when output changes
- **Interactive exploration**: Capture REPL experiments directly into scripts

## Test Coverage Analysis

Use dotnu's `dependencies` command to analyze which commands call which, then `filter-commands-with-no-tests` to find untested code.

### Basic Coverage Check

```nushell
# Find untested commands in a module
glob module/*.nu
| dependencies ...$in
| filter-commands-with-no-tests
| select caller filename_of_caller
```

### Coverage in toolkit.nu

```nushell
run-snapshot-test 'coverage' 'tests/output/coverage.yaml' {
    # Public API from mod.nu
    let public_api = open module/mod.nu
        | lines
        | where $it =~ '^\s+"'
        | each { str trim | str replace --regex '^"([^"]+)".*' '$1' }

    # Find untested public commands
    let untested = glob module/*.nu tests/*.nu
        | dependencies ...$in
        | filter-commands-with-no-tests
        | where caller in $public_api
        | select caller

    {
        public_api_count: ($public_api | length)
        tested_count: (($public_api | length) - ($untested | length))
        untested: ($untested | get caller)
    }
    | to yaml
}
```

### How It Works

1. `dependencies` parses `.nu` files using AST to build caller→callee graph
2. `filter-commands-with-no-tests` removes commands that are:
   - Named with 'test' in the name
   - Defined in files matching `test*.nu`
   - Called by test commands (transitive coverage)

## CI/CD Integration

```yaml
# GitHub Actions example
- name: Run tests
  run: |
    nu --commands "use nutest; nutest run-tests --fail --report {type: junit, path: results.xml}"

# GitLab CI example
test:
  script:
    - nu --commands "use nutest; nutest run-tests --fail --report {type: junit, path: results.xml}"
  artifacts:
    reports:
      junit: results.xml
```

## Common Pitfalls

### Missing @test annotation
```nushell
# ❌ Test not discovered
def 'my test' [] { ... }

# ✅ Correct
@test
def 'my test' [] { ... }
```

### Context comes from pipeline, not function call
```nushell
# ❌ Wrong
@test
def 'test' [] {
    let ctx = setup
}

# ✅ Correct — context piped from @before-each
@test
def 'test' [] {
    let ctx = $in
}
```

### Serial execution for shared state
```nushell
# A suite whose tests must run one at a time.
# `#[strategy]` is a description tag: std/testing defines no `strategy` attribute, so `@strategy` is an unknown command.
#[strategy]
def threads []: nothing -> record {
    { threads: 1 }
}

@test
def 'test 1' [] { ... }

@test
def 'test 2' [] { ... }
```

The strategy covers the whole suite file.
For one run instead, pass `--strategy {threads: 1}` to `nutest run-tests`.
