# Regex Flavor: fancy-regex

Nushell's built-in regex engine is [`fancy-regex`](https://docs.rs/fancy-regex) (0.21 as of Nushell 0.118, source-checked in its `Cargo.lock`), **not** the Rust `regex` crate.
Nushell switched in 0.67 ([#6227](https://github.com/nushell/nushell/pull/6227)) and has stayed on it since.

This matters because most "Rust regex" advice says lookaround and backreferences are impossible.
In Nushell they work.
fancy-regex is a superset: it hands plain patterns to the `regex` crate and runs a backtracking engine only for the extra features.

## Features you can use (that plain Rust `regex` rejects)

- Lookahead — `foo(?=bar)` matches `foo` in `foobar`, not in `foobaz`
- Negative lookahead — `foo(?!bar)` matches `foo` in `foobaz`
- Lookbehind — `(?<=hello )world` matches `world` after `hello `
- Negative lookbehind — `(?<!foo)bar` matches `bar` in `xbar`
- Variable-length lookbehind — `(?<=a+)b`, `(?<=x|yy)b` work; not limited to fixed width
- Backreference — `(abc)\1` matches `abcabc`
- Named backreference — `(?<p>ab)\k<p>` matches `abab`
- Atomic group — `(?>a*)ab` matches nothing in `aaab`, since there is no backtracking inside
- Possessive quantifier — `a++b` matches `aaab`
- Conditional — `(a)?(?(1)b|c)` matches `ab`
- Keep-out — `foo\Kbar` makes the match start after `foo`
- Recursion — `\((?:[^()]|\g<0>)*\)` matches balanced parens: `\g<0>` calls the whole pattern, `\g<1>` or `\g<name>` one group.
  Nesting deeper than 20 levels silently matches a shorter, inner span.
  Not `(?R)`: fancy-regex reads it as the CRLF flag, so the same pattern with `(?R)` matches only a pair with no parens inside (`(b)` in `x(a(b)c)y`), with no error.

Everything from the `regex` crate still works: inline flags `(?i)` `(?s)` `(?m)` `(?x)`, unicode classes `\p{Lu}`, named captures in both `(?<name>…)` and `(?P<name>…)` spellings.

```nushell
# Filter a list to lines that do NOT start with a comment, without `not (...)`
$lines | where $it =~ '^(?!\s*#)'

# Rename only the second field, using a lookbehind instead of a capture + rebuild
'a:b:c' | str replace --regex '(?<=a:)b' 'B'   # => a:B:c

# Deduplicate a doubled word
$text | str replace --all --regex '\b(\w+) \1\b' '$1'
```

## Changed in 0.118 (fancy-regex 0.20.0 → 0.21.0)

The new engine version fixes several features above, so the same pattern can match differently than in 0.117:

- An inline flag inside a group ends with the group: `'aBC' =~ '(a(?i)b)c'` is `false`, and was `true`.
- A positive lookahead is atomic, as in PCRE: once it matched, a later failure does not try it another way.
  `'xx' =~ '(?=x|(x))\1x'` is `false`, and was `true`.
- In a conditional, a group of alternatives is the whole true branch: `(x)?(?(1)(?:a|b))` matches `xb` and not `b`, where 0.117 read it as `(?(1)a|b)`.
- A repeated group that a backreference reads is no longer folded into one iteration: `'aaaa' | parse --regex '(a+)+\1'` captures `a`, and captured `aa`; `'12,2' =~ '^(?:(\d+)+,)\1$'` is `true`, and was `false`.
- A backreference or a conditional inside the group that it refers to sees the previous capture of the group: `'a' =~ '^((?(1)b|a))$'` is `true`, and was `false`.
- `'abc' =~ '(b*)(?<!\1)c'` and `'aaa' =~ '(z)?(?>a*(?(1)x))a'` are `false`, and were `true`.

## Where the fancy engine applies

`=~` / `!~` (and their `like` / `not-like` aliases), `where` with those operators, and every `--regex` flag in the core commands:

`find --regex`, `parse --regex`, `split row --regex`, `split column --regex`, `split list --regex`, `str replace --regex`.

(v0.117) `find --regex … --only-matching` returns only the matched text, one string per match, across all input rows — the `grep -o` of Nushell.
It returns the whole match, so a capture group does not narrow it; `\K` and lookaround do: `'key=val; key=other' | find --regex 'key=\K\w+' --only-matching` → `[val, other]`.

(v0.118) An alias that ends with `--regex` takes the pattern from the first word after it: after `alias myfind = find --no-highlight --regex`, `["file.txt" "x"] | myfind "txt$"` returns `["file.txt"]`.
In 0.117 the flag got no value, so `myfind` searched for the literal text `txt$` and returned `[]` with no error.

`str escape-regex` escapes a literal string for all of the above — use it whenever a pattern is built from user input or a file path.

## Exception: `idx search --regex`

`idx search` (the built-in indexed grep, 0.113+) runs on the ripgrep engine (`fff-search` → the `regex` crate), **not** fancy-regex.
Lookaround and backreferences there match nothing — and fail **silently**, with no error:

```nushell
idx search --regex 'foo\w+'      # => hits
idx search --regex 'foo(?=bar)'  # => [] even when foobar is indexed
```

If you need lookaround over indexed files, filter afterwards with `where line =~ '…'`.

## Cost note

Plain patterns keep the `regex` crate's linear-time guarantee.
A pattern using lookaround, backreferences, or recursion drops to backtracking, so its worst case is exponential in the input length.
Fine for lines and filenames; think twice before pointing one at a multi-megabyte string.

Compiling the pattern is not a per-call cost: since 0.115 the built-in commands with a `--regex` flag reuse compiled patterns from an LRU cache ([#18797](https://github.com/nushell/nushell/pull/18797)), so the same pattern in a tight loop is built once, not once per iteration.

## Errors

An invalid pattern is a **runtime** error, not a parse error — `nu --ide-check` / `dotnu diagnose` will not catch it.
The error is `Invalid value`, and the label carries the engine's reason (`Parsing error at position 1: Could not parse group name` for `(?<`), so test a new pattern against a sample before wiring it into a script.
