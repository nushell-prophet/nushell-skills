# NUON (Nushell Object Notation)

NUON is Nushell's native data format—close to a superset of JSON, and it supports most Nushell data types.
NUON code is valid Nushell code that describes data structures.
The format's specification lives in the Nushell repo at `crates/nuon/spec/nuon_formal_specification.md` (added in 0.116).
0.118 fixed the last known differences between Nushell and the specification, and removed the `bugs_to_fix.md` that listed them (source-checked).

## Overview

How each feature is written in JSON versus NUON:

- Strings — JSON `"text"`; NUON `"text"` or `'text'`
- Numbers — JSON `123`, `1.5`; NUON `123`, `1.5`, `0xff`, `0o755`, `0b1010`
- Booleans — JSON `true`/`false`; NUON the same
- Null — JSON `null`; NUON the same
- Lists — JSON `[1, 2, 3]`; NUON `[1 2 3]` (commas optional)
- Records — JSON `{"a": 1}`; NUON `{a: 1}`
- Dates — JSON not supported; NUON `2024-01-15T10:30:00Z`, or with a time zone `2025-11-02T01:30:00-05:00[America/New_York]`
- Durations — JSON not supported; NUON `5min`, `2hr`, `100ms`
- File sizes — JSON not supported; NUON `64mb`, `512kb`, `2gib`
- Binary — JSON not supported; NUON `0x[DEADBEEF]`
- Ranges — JSON not supported; NUON `1..5`, `0..<10`, `1..3..9`
- Comments — JSON not supported; NUON `# comment`
- Closures/Blocks — not applicable in JSON; **not supported** in NUON either

**Key point:** NUON cannot serialize closures or blocks.
Nearly all JSON is valid NUON, with two exceptions that `from nuon` rejects: a duplicate key (`{"a": 1, "a": 2}`), and a `\uXXXX` escape (NUON spells it `\u{41}`).
Parse such input with `from json` (a duplicate key there resolves to the last value).
(v0.118) `to json` writes a control character with no short escape, such as the ESC of an ANSI code, as `\u00XX` (`\n` and `\t` stay), so `to json | from nuon` fails on such a string.
`to nuon --serialize` is the escape hatch: it renders a closure as its source string (`{|| 1 } | to nuon --serialize` → `"{|| 1 }"`), so it survives the export but deserializes as a string, not a closure.

## Converting Data

```nushell
# Convert to NUON
{name: 'test' count: 42} | to nuon

# Convert from NUON
'{name: test, count: 42}' | from nuon

# Pretty print with indentation (0.114+: --pretty is shorthand for --indent 2)
$data | to nuon --pretty
$data | to nuon --indent 2

# The default is already one line; --raw (same as --indent 0) also drops the spaces
$data | to nuon --raw

# Use tabs instead of spaces (takes a count, like --indent)
$data | to nuon --tabs 1
```

(v0.117) `--raw --no-commas` is an error (`Incompatible parameters.`): the pair writes no separator at all, so `[1 2]` became `[12]`, one integer on the way back.
`--indent 0 --no-commas` and `--tabs 0 --no-commas` still write `[12]` with no error, so never combine `--no-commas` with zero indentation.

## Common Patterns

### Configuration Files

NUON is ideal for config files—more readable than JSON, native Nushell types:

```nushell
# config.nuon
{
    timeout: 30sec
    max_size: 10mb
    ports: [8080 8443]
    debug: false
    # Comments are allowed
    created: 2024-01-15T00:00:00Z
}
```

```nushell
# Reading config - types are preserved
let config = open config.nuon
$config.timeout  # => 30sec (duration type, not string or number)
```

### Inline Data in Scripts

```nushell
# Embed structured data directly (this IS valid NUON)
const endpoints = [
    {host: 'api.example.com' port: 443 timeout: 10sec}
    {host: 'backup.example.com' port: 443 timeout: 30sec}
]
```

### Data Serialization

```nushell
# Save structured data
$results | to nuon | save results.nuon

# Load and process
open results.nuon | where status == 'passed'
```

## Syntax Details

### Strings

```nushell
# Double quotes (escape sequences work)
"line1\nline2"

# Single quotes (literal, no escapes)
'C:\path\to\file'

# Bare strings in records (no spaces/special chars)
{key: value}  # equivalent to {key: 'value'}
```

(v0.117) `to nuon` writes a NUL character as `\0` inside quotes (`{k: "\u{0}"} | to nuon` → `{k: "\0"}`).
0.116 wrote the raw byte, and left it unquoted in a bare word; both versions read `\0` back.
(v0.118) A raw NUL anywhere in the input, also in a comment, is an error in `from nuon`: the label says `raw NUL in nuon text; write it as \0 inside quotes`.
0.117 skipped it in a comment: `[1 #<NUL>` and a newline and `]` read as `[1]`.

(v0.118) `to nuon` escapes the other control characters too, as `\b`, `\a`, `\e` or `\u{..}` (`\u{7f}` for DEL), and the string reads back unchanged.
So an ANSI code comes out as text: `$"a(ansi red)b" | to nuon` → `"a\e[31mb"`, and printing the NUON no longer shows colors.
Run `ansi strip` before `to nuon` to drop the codes.
0.117 wrote the raw bytes.

### Dates

`to nuon` writes a date with its offset: `2024-01-15T10:30:00Z | to nuon` → `2024-01-15T10:30:00+00:00`.
(v0.118) A date with an IANA time zone keeps the zone in brackets, and `from nuon` reads it back as a `datetime` with that zone:

```nushell
2025-11-02T06:30:00Z | date to-timezone America/New_York | to nuon
# => 2025-11-02T01:30:00-05:00[America/New_York]
```

Nushell before 0.118 cannot read the bracket: its `from nuon` fails on such a date at the top level or in a record, and reads it as a string inside a list (checked on 0.117).
`date now` carries a zone too, so `date now | to nuon` writes `...+00:00[Etc/UTC]` on a machine set to UTC.
For a file that an older Nushell reads, convert first: `date to-timezone UTC` and `date to-timezone '-05:00'` write no bracket, but `date to-timezone '+00:00'` writes `[UTC]`.

(v0.118) `from nuon` also reads short forms as dates: `2001-02-03T04:05Z`, and `2024-01-15T10:00` with no offset; 0.117 read both as strings.

### Ranges

A range is `start..end`, `start..<end` or `start..second..end`.
The middle value is the **second element**, not the step: `1..3..9` counts by two.
(v0.118) Ranges only count up, so `5..1` is an empty range, equal to `[]`.

(v0.118) `to nuon` writes a range without its default step: `1..-1 | to nuon` → `1..-1`.
0.117 wrote a second element for each range whose end is below its start: `1..0..-1` for `1..-1`, `5..4..1` for `5..1`, `2.0..1.0..1.0` for `2.0..1.0`.
Such a second element counts down, and `from nuon` now rejects it with `error when loading nuon text`.
Edit such a file to drop the second element: `1..-1` loads, and it is an empty range.

### Numbers

```nushell
# Integers
42
-17
1_000_000  # underscores for readability

# Floats
3.14
1.5e-10

# Hex, octal, binary
0xff
0o755
0b1010

# Special floats (what `to nuon` writes)
inf
-inf
NaN
```

(v0.117) Only `inf`, `NaN` and `nan`, each with an optional sign, spell a special float.
Inside a list or record, `from nuon` reads `INF`, `Inf`, `Nan`, `Infinity` and other spellings as strings (`'[INF]' | from nuon` → `["INF"]`), and a bare `INF` as the whole document is an error (`calls not supported in nuon`).
0.116 read all of them as floats.

### Lists and Records

```nushell
# Lists - commas optional
[1 2 3]
[1, 2, 3]
['a', 'b', 'c']

# Nested structures
{
    users: [
        {name: 'alice' role: 'admin'}
        {name: 'bob' role: 'user'}
    ]
    settings: {
        theme: 'dark'
        timeout: 5min
    }
}
```

(v0.118) A bare word that looks like a redirection (`o>`, `e>|`, `2>&1`, `out+err>`) survives as a string in a list: `['o>' 'e>|' '2>&1'] | to nuon | from nuon` gives the same list back.
In 0.117 that round trip failed with `error when loading nuon text`.

### Tables

Tables are lists of records with consistent keys:

```nushell
# Compact table syntax
[
    [name age];
    ['Alice' 30]
    ['Bob' 25]
]

# Or as list of records
[
    {name: 'Alice' age: 30}
    {name: 'Bob' age: 25}
]
```

## Best Practices

### Use NUON for Nushell-Specific Data

```nushell
# Preferred: native types preserved
{timeout: 30sec size: 10mb} | to nuon
# => {timeout: 30000000000ns, size: 10000000b}

# Avoid: loses type information
{timeout: 30sec size: 10mb} | to json --raw
# => {"timeout":30000000000,"size":10000000}
```

The writer always emits durations in `ns` and file sizes in `b`, so a hand-written `30sec` comes back as `30000000000ns`.
The type survives; the spelling and any `#` comments do not — keep that in mind before rewriting a hand-edited config file with `to nuon`.

(v0.117) A duration or file size that does not fit in 64 bits is an error in `from nuon`: the label says `duration too large` or `filesize too large`, while `$e.msg` is only `error when loading nuon text`.
0.116 often returned a wrong value with no error: `ns`, `us`, `b`, `kb` and `kib` saturated to the maximum, and `ms` through `day` wrapped, so `[1e30sec]` read back as `[-1000000ns]`.

### Use `--indent` for Human-Readable Files

```nushell
# Config files - readable
$config | to nuon --indent 2 | save config.nuon

# Data interchange - compact
$data | to nuon --raw | save data.nuon
```

### Validate with `from nuon`

```nushell
# Check if string is valid NUON
def is-valid-nuon []: string -> bool {
    try {
        $in | from nuon | ignore
        true
    } catch {
        false
    }
}
```

(v0.118) An empty document is not valid NUON: `'' | from nuon` fails with `nuon text is empty`, and `'' | is-valid-nuon` returns `false`.
Input that holds only whitespace, comments or a byte-order mark fails the same way, and so does `open` on an empty `.nuon` file.
0.117 read all of them as `null`.
`$e.msg` is only `error when loading nuon text`; the reason is in `$e.details.inner.0.msg`, and its help says to write `null` for nothing.
To store nothing, write `null` in the file.

## NUON vs JSON

Use NUON when:

- the workflow is Nushell-only
- you need durations, sizes, dates
- it is a config file for Nu scripts
- the data file is human-edited

Use JSON when:

- you need interoperability with other tools
- an external API requires it
- it is a web API or cross-language data
- it is standard data exchange

Deep nesting differs between the two readers.
(v0.118) `from json` fails with `Error while parsing JSON text` on lists and objects nested more than 1024 levels deep, and `from json --strict` fails at 128 levels, as in 0.117.
`from nuon` has no such limit: at about 2000 levels it crashes the whole `nu` process with a stack overflow (8 MiB stack, Linux), so do not pass untrusted NUON to `from nuon`.

## Common Commands

```nushell
# File operations
open file.nuon              # parse as NUON (auto-detected by extension)
$data | save file.nuon      # auto-detects format from extension

# Explicit conversion
$data | to nuon             # convert to NUON string
'...' | from nuon           # parse NUON string

# Pretty printing
$data | to nuon --pretty    # 0.114+: --indent 2 shorthand
$data | to nuon --indent 4  # indented output
$data | to nuon --tabs 1    # use tabs instead of spaces
```

(v0.118) `from ndnuon` of `std/formats` keeps a line that holds `null`: `[1 null] | to ndnuon | from ndnuon` → `[1, null]`, where 0.117 returned `[1]`.

(v0.117) `from nuon` and `open` skip one leading UTF-8 byte-order mark, which PowerShell's `Out-File` and some Windows editors write; 0.116 failed to parse such a file.

(v0.118) With `--indent` or `--tabs`, an empty list or record is `[]` or `{}`, with no blank line between the brackets.

With any indentation flag, `to nuon` (0.114+) aligns table columns:

```nushell
[[name age]; [Alice 30] [Bob 25]] | to nuon --pretty
# [
#   [name,  age];
#   [Alice, 30],
#   [Bob,   25]
# ]
```
