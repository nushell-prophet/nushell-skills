# Formatting Conventions

These follow Topiary formatter conventions.

## Empty Blocks with Space

```nushell
# Preferred
} else { }
| if $in == null { } else { str join (char nl) }

# Avoid
} else {}
```

## Closure Spacing

Single-expression closures have spaces inside braces:

```nushell
# Preferred
| update line { str join (char nl) }
| each { $in.items.row_type.0 }

# Avoid
| update line {str join (char nl)}
```

## Flag Spacing

Declare a short alias only when the user explicitly asks for one.
When present, separate it from the long name with a space:

```nushell
# Preferred
--keep-order (-k)
--restore (-r)

# Avoid
--keep-order(-k)
```

## Document Flags and Parameters

A `#` comment right after a flag or parameter becomes its description in `help <command>`, `<command> --help`, and tab-completion — Nushell reads it straight out of the signature, so it's the only place to write the description; a doc comment above `def` does not cover individual flags.
Add one whenever the name alone doesn't say what the flag does or when it takes an argument:

```nushell
# Preferred
export def 'main test-unit' [
    --json   # force machine-readable JSON even on a terminal
    --pretty # force the human view even when piped
    --all    # human view: also list passing tests (default: failures only)
] { ... }

# Avoid — reader has to guess what --all means from the name alone
export def 'main test-unit' [--json --pretty --all] { ... }
```

Skip the comment when the name is already the whole explanation (`--force`, `--verbose`).
Keep it to one line.
A comment-only line right below is appended to the description, and `help` prints that second line flush left, outside the `Flags:` layout.

## Multi-line Records

```nushell
# Preferred
return {
    filename: $file
    comment: "the script didn't produce any output"
}

# Avoid
return { filename: $file,
    comment: "the script didn't produce any output" }
```

## External Command Parentheses

Avoid unnecessary parentheses around external commands:

```nushell
# Preferred
^$nu.current-exe ...$args $script
| complete

# For multi-line, use parentheses with proper formatting
(
    ^$nu.current-exe --env-config $nu.env-path --config $nu.config-path
    --plugin-config $nu.plugin-path $intermed_script_path
)
```

## Variable Declarations

No `$` prefix on left-hand side:

```nushell
# Preferred
let original_md = open --raw $file

# Avoid (older style)
let $original_md = open --raw $file
```

### Destructuring Patterns

(v0.118) `let`, `mut`, `const`, `for`, closure parameters and assignment take patterns.
A pattern is the exception to the rule above: each binding inside it takes `$`.
Without the `$`, `let {name, age} = $r` is a parse error (`expected record`).
Commas are optional, as in list and record literals, so space a pattern like the literal it takes apart:

```nushell
let {$name $age} = $person
let [$head ..$tail] = $items
let {$host $port = 8080} = $server     # a default
let {$x}: record<x: int> = $r          # a type covers the whole pattern
$rows | each {|{$name $size}| $"($name)=($size)" }
```

`def` parameters take no pattern (`A command's parameter can't be a pattern`): take a record parameter and destructure it with `let` in the body.

Topiary cannot format such a file yet.
The tree-sitter-nu grammar does not parse a pattern in `let`, `for`, a closure parameter or an assignment, nor `..$rest` in a record pattern of `match`, so `topiary format` fails on the whole file (checked 2026-12-20 with topiary 0.8.0 and tree-sitter-nu `d694570`).

## Parameter Defaults

Write the type before the default: `count: int = 1`, `--name: string = "x"`.
(v0.118) The other order, `a = "x" : int`, is a parse error (`expected type`), and so are two defaults (`a = 1 = 2`) and a default with no name (`= 1`).
In 0.117 all three parsed with no error, and of two defaults the last won.

## Raw Strings

One `#` is enough, also when the body starts with `#`:

```nushell
let heading = r#'## Heading'#
```

(v0.118) 0.117 failed on that line with `Unclosed delimiter`: the delimiter needed more `#` than the start of the body, as in `r###'## Heading'###`.
