# `tui`: Terminal Interfaces from a Pipeline

Nushell 0.116 added the `tui` command family ([#19025](https://github.com/nushell/nushell/pull/19025)).
It builds a picker, a small form or a multi-pane browser from a pipeline, with no Rust project.
The examples below were run on Nushell 0.118.
0.116.1 changed streams, borders and titles; 0.117 changed what a closure follows, and the colors.
0.118 added images, app state (`tui context`), themes (`tui theme`), key sequences and new hook actions, and made `action` a reserved key in hook results.

## When to use it

- A single pick from a list: `input list --fuzzy` is still simpler.
- A pick with a preview, a form with several fields, panes, tabs, a live log, an image browser: `tui`.
- A full application with its own state machine: still a Ratatui project.

## The model

- Builders (`tui table`, `tui split`, `tui textbox`, …) each append a widget to a `tui` value and pass it on.
  A builder always outputs a `tui` value: `[1 2 3] | tui table | first` does not give back the rows.
- `tui run` shows it on the alternate screen and blocks until the user submits or quits.
- `tui debug` paints the same value into a string, with no terminal, and can replay keys first.
- Both return one record: `{action, focused, selected, page, values, rows, live, context}`.
  - `action` is `submit` or `quit` (`tui debug` also gives `render` when the keys ended without either).
  - `selected` is the focused widget's selection: a table row, the checked rows with `--multi`, a text box's text, a button's label.
  - `values` holds the state of every widget by id: `values.table-0` is `{index, row}` for a table or select, `values.name` is the text of `tui textbox --id name`.
  - `context` is the app state of `tui context` (see *Hooks*); it is `null` without one.
- `tui debug` adds `screen`, `widgets` (the tree with each `rect`), `focus` (`{order, default}`) and `pages`.

```nushell
ls | tui label --titlebar 'files' | tui table | tui run | get selected.name
tui textbox --id name | tui run | get values.name
```

## Commands

- `tui label` — static text; `--titlebar` goes to the top bar, `--status` to the bottom bar; a closure follows the highlighted row
- `tui menu [items]` — menu bar; entries are strings or `{name, items?, action?}`; `&` marks the mnemonic
- `tui textbox` — editable field; `--placeholder`, `--value`
- `tui table` — navigable rows; `--columns`, `--column-sizes`, `--multi`, `--index`, `--capture-keys`, `--on-select`, `--icons`, `--path-columns`
- `tui select [items]` — radio list, checkbox list with `--multi`; `--display` like `input list --display`
- `tui button label hook?` — runs the hook, or submits its label when there is none
- `tui progress` — one-line gauge, the label before the bar (`half 50% ████`); from `--value`, the data, or a `--from` row; values above 1 are read out of `--total`
- `tui log` — append-only view that follows the tail of a stream; `--max-lines`
- `tui tree` — nested records, or a directory walk with `--walk`
- `tui search` — filters the lists in its scope; `--bind /`, `--fuzzy`, `--case-sensitive`, `--columns`
- `tui preview` — text or an image for the highlighted row: a file by default, or what a closure returns; `--threads`, `--on-change`, `--max-bytes`, `--image-fit`, `--image-width`, `--image-height` (see *Previews and images*)
- `tui image source` — one fixed image, from a path or bytes (v0.118)
- `tui split [children]` — panes; `--vertical`, `--sizes`, `--ratio`
- `tui box title [children]` — titled, bordered group
- `tui tab title [children]` — a page in the tab bar
- `tui bind key hook` — a key or a key sequence that works anywhere; `--when <id>`, `--label`
- `tui context record` — app state that every hook reads as `$state.context` (v0.118)
- `tui theme record` — styles and glyphs for this TUI, laid over `$env.config.tui` (v0.118)
- `tui run hook?` — the event loop; `--dialog`, `--size`, `--refresh`, `--no-mouse`
- `tui debug hook?` — the headless render; `--keys`, `--until`, `--size`, `--dialog`

Every widget takes `--id` and `--focus`.
`tui table`, `tui tree`, `tui select`, `tui log`, `tui preview`, `tui image`, `tui search` and `tui textbox` take `--title`, which replaces the default name on the border: `tui table --title files` draws `files (12)`.
These and `tui box` take `--border` (see *Colors and borders*).
The list widgets, `tui label`, `tui log` and `tui progress` also take `--data` or `--from`, not both (see *Data flow*); `tui preview` takes `--from`.

## Layout

- Widgets in the outer pipeline stack top to bottom, one row each.
- Adjacent `tui button`s are the exception: they share one row, left to right.
- `tui split`, `tui box` and `tui tab` take a list of child widgets, each built in parentheses.
- Chrome — `tui label --titlebar`, `tui label --status`, `tui menu` — goes in the outer pipeline only and stays visible on every page.
- `tui tab` is outer-pipeline only and cannot nest; for a titled group inside a split use `tui box`.
- `tui search` works in both places, and its position is its scope: in the outer pipeline it filters every list, inside a container only that container's lists.

```nushell
ls
| tui label --titlebar 'files'
| tui split --sizes [60% 1fr] [
    (tui box 'list' [ (tui search --bind /) (tui table --columns [name type size]) ])
    (tui preview { nu-highlight })
  ]
| tui label --status 'enter: pick  /: filter  q: quit'
| tui run
```

`--sizes` takes one entry per child: an int is cells (`30`), `"30%"` a share of the split, `"1fr"` a share of what is left, `"min:10"` and `"max:40"` bounds.
Missing entries are `1fr`; `--ratio 60` means `--sizes [60% 1fr]`.

`tui table --column-sizes` takes the same entries, one per shown column (v0.118).
Columns without an entry share the rest; without the flag, all columns share the width equally.
Extra entries are ignored, and an entry that is not a size is a type error.

```nushell
[{time: '12:34:56', entry: 'A very long entry that does not fit the screen.'}] | tui table --column-sizes [10 1fr] | tui debug --size [40 4] | get screen
# => ┌ table (1) ───────────────────────────┐
# => │time       entry                      │
# => │12:34:56   A very long entry that does│
# => └──────────────────────────────────────┘
```

### Ids

- Auto ids number the widgets of each kind in tree order: `table-0`, `table-1`, `search-0`.
- When two children both contain a `table-0`, the second is renumbered `table-1`, and a `--from table-0` inside that child follows it.
- An explicit `--id` is never renumbered; the same explicit id twice is an error.
- Pass `--id` whenever something reads the widget by name: a `--from`, a hook action with `id`, `tui bind --when`, or `values.<id>` in the result.
  `tui debug | get widgets` shows the resolved ids.
- Default focus is the first focusable widget; `--focus` moves it (`tui debug | get focus.default` shows which).

### Search and the selection

Since 0.118 the selection belongs to the rows, not to the filtered view; 0.117 lost a check that the filter hid:

- A check made with `--multi` stays on its row when the `tui search` query changes or a tree node collapses, and a checked row that the filter hides is still submitted.
- The highlight of a `tui table` or `tui select` stays on its row when the query changes.
- `--index` and `values.<id>.index` count rows of the input, not of the filtered view.
- Enter in a search box submits the selection of the list it filters, so a `--multi` list returns its checked rows.
- The search matches the text that a cell shows, not its ANSI escape codes.

```nushell
[apple banana cherry] | tui search --bind / | tui table --multi | tui debug --keys '/,type:an,tab,space,shift+tab,backspace,backspace,type:ch,tab,space,enter' | get selected
# => [banana, cherry]
[apple banana cherry] | tui search --bind / | tui table --index | tui debug --keys '/,type:ch,enter' | get selected
# => 2
```

## Data flow

A widget with a closure or `--from` shows what it gets from the row it follows (see below).
Any other widget shows the first of these that exists:

1. its own `--data`, or the value piped into it inside a child list (`[(ls | tui table)]`);
2. the data of the nearest container above it;
3. the outer pipeline's data.

```nushell
ls | tui split [ (tui table) (tui tree) ] | tui run            # both read ls
tui split [ (ps | tui table) (ls | tui table) ] | tui run       # each has its own rows
tui split [ (tui table --data (ps)) (tui table --data (ls)) ] | tui run  # the same, spelled out
```

- A stream stays live: the builder returns at once, and rows appear while `tui run` is open.
  This holds for an external command (`tail -f log`), a bare range (`1..`) and a slow Nushell stream (`1.. | each {|n| sleep 1sec; $n }`) alike.
- A stream piped into a widget in a child list is live too: `tui split [(tail -f app.log | tui log) (ls | tui table)]`.
- A stream keeps about its newest 100,000 rows; `tui log --max-lines` raises the limit.
- A `tui` value saved with `let` reads its stream on the first run; a later run shows the same rows of a finished stream.
- A hook that returns data replaces the piped data for the rest of the run, and no more rows arrive from the stream.
- Data piped into a child list that no widget shows is an error, `piped data has no widget to show it`: every widget there has its own `--data` (`tui split [([x] | tui table --data [a])]`), or, since 0.117, follows a row with a closure.
- When the TUI closes, a still-running external command is stopped.

`--from <id>` makes a widget follow the highlighted row of a table, tree or select, with a closure over that row:

```nushell
ls | tui split [(tui tree --walk) (tui table --from tree-0 {|node| ls $node.name })] | tui run
ls | tui table | tui label {|row| $'size: ($row.size)' } | tui run
$env.config.keybindings | tui split [(tui table) (tui preview {|row| $row.event | to nuon })] | tui run
```

`tui preview` reads its closure by arity: no parameter transforms the file text (`$in`), one parameter gets the row and nothing is read from disk, two parameters get the row and the context (see *Previews and images*).

Without `--from`, a closure follows the focused table, tree or select, else the nearest one.
Since 0.117 it also follows one on another `tui tab` page when the shown page has none; 0.116 drew the widget empty:

```nushell
[{name: alpha} {name: beta}]
| tui tab pick [(tui table)]
| tui tab detail [(tui label {|row| $'row: ($row.name)' })]
| tui debug --keys [down '2'] | get screen | lines | get 1
# => row: beta
```

- `--data`, and `--value` on `tui progress`, cannot be combined with `--from` or a closure (v0.117): `Incompatible parameters.`, labelled `use either --data or --from/a closure, not both` (`--value` for `tui progress`).
  0.116 accepted the pair: `tui label` showed the closure output and ignored `--data`, and `tui log` showed `--data` and ignored the closure.
- Inside a child list, a widget with a closure shows the closure output, not the data piped into the child list (v0.117).
- A closure on `tui label`, `tui log`, `tui table`, `tui tree` or `tui progress` with nothing to follow is an error at the widget's builder (v0.117).
  0.116 drew the widget empty and hid the piped data.
  `tui preview` with a closure still draws without an error.
  `tui run` raises the error before it needs a terminal, so a script sees it too.

```nushell
try { [a b c] | tui log {|row| $'got ($row)' } | tui debug } catch {|e| $e.msg }
# => nothing for the closure to follow
```

The same error comes when the only candidates also follow a row: a widget never follows another follower.
`--from` that names the widget itself fails with `a widget cannot follow itself`.
`--from` that names a text box, a label or another widget without rows fails with `--from must name a table, tree, or select`.

## Hooks

One contract covers every closure that reacts to the user: `tui bind`, menu `action`s, `tui button`, `--on-select`, and the `tui run` / `tui debug` closure.
The hook gets the state record (the same one `tui run` returns) as `$in`, and as its first parameter when it declares one.
Its output decides what happens:

- nothing — nothing changes
- `{action: submit, selected: ...}` — the TUI closes with that selection
- `{action: quit}` — the TUI closes without one
- `{action: select, index: N}` — the highlight of a table, tree or select moves to row `N`, counted as `values.<id>.index` counts; `id` names the list, else the focused list moves; `data: [...]` replaces the rows first (v0.118)
- `{action: focus, id: ...}` — that widget takes focus (v0.118)
- `{action: resize, id: ..., sizes: [0 1fr]}` — a split gets new `--sizes` (v0.118)
- `{action: columns, id: ..., columns: [...]}` — a table shows other columns (v0.118)
- `{action: scroll, id: ..., line: N}` — a preview scrolls its text; a negative line counts from the end (v0.118)
- `{action: context, value: {...}}` — merges into the app state; with `id`, into that widget's part of it (v0.118)
- `{action: data, value: [...]}` — replaces the data, also inside a list of actions (v0.118)
- `{action: suspend, hook: {|state| ... }}` — gives the terminal to the hook, for an editor or `fzf`; `area: <id>` keeps the TUI on screen around it (v0.118; not run: it needs a terminal)
- a list of action records — each one applies in turn (v0.118)
- anything else — it replaces the shared data list, and every widget reading it redraws

```nushell
ls
| tui table
| tui bind ctrl+r {|| ls }                                              # reload
| tui bind s {|state| {action: submit, selected: $state.selected.name} } # submit the name
| tui run

ls | tui table | tui run --dialog --refresh 1sec { ls }                  # re-run the hook every second
tui textbox --id name | tui button Save {|s| $s.values.name | save name.txt; {action: quit} } | tui run

[a b c] | tui table --id t | tui bind g {|| {action: select, id: t, index: 2} } | tui debug --keys [g] | get values.t
# => {index: 2, row: c}
[a b c] | tui table --id t | tui bind x {|| [{action: data, value: [p q r s]} {action: select, id: t, index: 3}] } | tui debug --keys [x] | get values.t.row
# => s
```

Since 0.118 `action` is a reserved key in a hook result.
A record whose `action` names no action is an error, and so is a list that mixes action records with other values.
A list of rows with a string `action` column is read as a list of actions: `[{action: quit, b: 2}]` closes the TUI, and `[{action: build}]` fails with ``unknown action `build` ``.
Return such rows as `{action: data, value: $rows}`.

### Keys

- A key is a chord string (`ctrl+s`, `alt+r`, `f5`, `x`) or a reedline record `{modifier: control, keycode: char_s}`.
- Chords with spaces between them are a sequence (v0.118): `tui bind 'm s'` fires on `m`, then `s`.
  After the first key, a panel lists the keys that can follow, each with its `--label`.
  A key that continues no sequence cancels it.
- A key cannot both fire alone and start a sequence: `tui bind m` beside `tui bind 'm s'` is an error, `key bound both alone and as a sequence`.
  Two such binds are allowed only when both have a `--when` and the ids differ.
- A space around a modifier is an error since 0.118: `'ctrl + s'` fails with `a modifier is not a key`; write `ctrl+s`.
- `--when <id>` makes the bind work only while that widget has focus; an id that no widget has is an error, `unknown --when id`.
  When such a hook returns nothing, the key goes on to the widget, so a bind can take a key for some rows and leave it for others.
- Binds win over the built-in keys, except Ctrl+C.
  A bind with no modifier does not fire while typing in a search or text box.
- A menu item without an `action` submits `{menu, item, row}`, where `row` is the highlighted row.

```nushell
[a b c] | tui table --id t
| tui bind 'm s' --label last {|| {action: select, id: t, index: 2} }
| tui bind 'm f' --label first {|| {action: select, id: t, index: 0} }
| tui debug --keys [m] --size [40 8] | get screen | lines | get 6
# => │ f → first  s → last                  │
```

### App state: `tui context`

`tui context {...}` gives the TUI a record that no widget holds: the directory of a file browser, a counter, a flag (v0.118).
Every hook reads it as `$state.context`, and `tui run` returns it as `context`.
A hook changes it with `{action: context, value: {...}}`, which merges key by key; a second `tui context` also merges over the first.
A change that a hook makes to `$env` ends with the hook, so app state goes here.

```nushell
[a b] | tui table | tui context {n: 1} | tui bind x {|s| {action: context, value: {n: ($s.context.n + 1)}} } | tui debug --keys [x x] | get context
# => {n: 3}
```

### A dialog from a hook

A hook can run `tui run --dialog` to ask for a value (v0.118).
The dialog opens over the running TUI, which stays in view and goes on when the dialog closes; 0.117 did not redraw the outer TUI after the dialog (release notes only).
Esc quits a TUI whose only focusable widget is a text box, so Esc cancels a one-field dialog; with another widget to focus, Esc first leaves the text box.
Here `g` asks for a row number and moves the highlight there (not run: it needs a terminal, and under `tui debug` the inner `tui run` fails with `I/O error`):

```nushell
0..99 | tui table --id t | tui bind g {||
    let n = tui textbox --placeholder "row" | tui run --dialog --size [30 8]
    if $n.action == submit { {action: select, id: t, index: ($n.selected | into int)} }
} | tui run
```

## Previews and images

`tui preview` shows the file of the highlighted row (its `name`, or the row itself when it is a string), up to `--max-bytes` (default 65536).
A closure changes that, by its arity:

- `{ nu-highlight }` — no parameter: it transforms the file text, which comes as `$in`.
- `{|row| ... }` — one parameter: its output is shown, and nothing is read from disk.
- `{|row, ctx| ... }` — two parameters (v0.118): `ctx` is the `tui context` record with the pane's own part laid over it.

`--on-change` sets the pane's own part each time the previewed file changes, and a hook `{action: context, id: <pane>, value: {...}}` merges into it.
The closure runs again when a key that it reads changes.
So a key can turn the page of a document:

```nushell
ls | tui split [
    (tui table --columns [name])
    (tui preview --id view --on-change {|| {page: 1} } {|row, ctx| $'page ($ctx.page) of ($row.name)' })
  ]
| tui bind --when view pagedown {|s| {action: context, id: view, value: {page: ($s.values.view.context.page + 1)}} }
| tui debug --keys [tab pagedown pagedown] | get values.view.context
# => {page: 3}
```

- `--threads` reads the file or runs the closure on a thread, and the pane shows `(loading...)` until it is done, so the list keeps moving over slow sources.
  When the highlight moves on first, the closure is interrupted and its external command is stopped (source-checked: `help tui preview`).
  Since 0.118 a finished preview is drawn within a few milliseconds, where 0.117 waited up to 50 ms (release notes only).
  `tui debug` painted the threaded result in a run here, after a `sleep 100ms` in the closure.
- Bytes that are neither text nor an image show as `(binary, N bytes)` (v0.118).
- An image file (PNG, JPEG, GIF, WebP, BMP, ICO, TIFF), or image bytes from a closure, is drawn as a picture (v0.118).
  The terminal protocol is Kitty, Sixel or iTerm2, else colored half blocks; `$env.config.tui.image_protocol` is `auto` (the default), `kitty`, `sixel`, `iterm2`, `halfblocks` or `none`, which describes the image as text.
- `--image-fit` is `fit` (the default: shrink, never grow), `scale` or `crop`; `--image-width` and `--image-height` cap the size in cells or as `"50%"` of the pane.
- A focused image zooms with `+` and `-`, pans with the arrows or `hjkl`, and `0` resets it.
- `tui image <path or bytes>` shows one fixed image with the same flags, with no list to follow.

`tui debug` draws images as half blocks, and `values.<id>.image` gives the facts to check, here for a 4x2 PNG:

```nushell
tui image logo.png | tui debug | get values.image-0.image | select width height format protocol zoom
# => {width: 4, height: 2, format: png, protocol: halfblocks, zoom: 1.0}
```

## Testing and agent use: `tui debug`

`tui run` needs a real terminal.
Without one (the Bash tool, a script in CI) it fails with `nu::shell::io::uncategorized_error`.
So build and check the interface with `tui debug`, then hand the user the same pipeline ending in `tui run`.
Both take the same input, so only the last command changes.
Since 0.118 a piped stdout is not a problem when a terminal is there: the TUI draws on the terminal itself, so `nu browse.nu | get name` gets only what `tui run` returns (source-checked; not run: it needs a terminal).

```nushell
[{name: a} {name: b}] | tui table | tui debug --keys [down enter] | select action selected
# => {action: submit, selected: {name: b}}

[{name: alpha} {name: beta}] | tui search --bind / | tui table | tui debug --keys '/,type:be,tab,enter' | get selected.name
# => beta

tui label 'Delete everything?' | tui button Yes | tui button No | tui debug --keys [tab enter] | get selected
# => No

[a b c] | tui table | tui debug --keys [down down down] --until {|s| $s.values.table-0.index == 1 } | get values.table-0.index
# => 1

{a: {b: 1, c: 2}, d: [3, 4]} | tui tree | tui debug --size [30 5] | get screen
# => ┌ tree (2) ──────────────────┐
# => │▸ a                         │
# => │▸ d                         │
# => │                            │
# => └────────────────────────────┘
```

- `--keys` takes a list or a comma-separated string of tokens: `enter`, `esc`, `tab`, `shift+tab`, arrows, `home`, `end`, `pageup`, `pagedown`, `backspace`, `delete`, `space`, `ctrl+c`, `alt+a`, `f1`, one character, `type:hello`, `click:COL,ROW`, `drag:COL,ROW`, `scroll-up`, `scroll-down`.
  A key sequence of `tui bind` is one token per key: `--keys [m s]`.
- `--size [w h]` sets the canvas (default `[80 24]`); `--dialog` paints the popup frame.
- A live stream is read for up to 5 seconds before painting; a hook closure runs once.
- `get widgets` answers "why does it look like this": each widget's `rect`, a table's `resolved_columns` and filtered `rows`, a search's `query`, the `source` a `--from` widget follows.

## Pitfalls

- A hook error goes to the status bar as `error:<msg>`, and the TUI stays open.
  Since 0.118, with no `tui label --status`, it goes on the bottom border of the screen instead, `└ error: <msg> ──┘`; 0.117 showed it nowhere.
  A later hook that succeeds clears it.
- A hook that returns rows with an `action` column must wrap them as `{action: data, value: $rows}` (see *Hooks*).
- `q` quits only when no text field has focus; inside a search or text box it is a character, and Esc leaves the field first.
  When a text box is the only focusable widget, Esc quits at once (v0.118).
- Enter on a text box submits the whole TUI with the text as `selected`; to read several fields, take `values` from the result instead.

## Colors and borders

`$env.config.tui` holds the styles and glyphs (`config nu --doc` documents them).
The color slots are `border`, `border_focused`, `highlight`, `selected`, `status_bar`, `button`, `title_bar`, `muted`, `progress`, `tab_inactive`, `tab_active`, `header`, `surface`, `backdrop`.
Each takes a color name, `#rrggbb`, or `{fg, bg, attr}`.
Since 0.118 there are also `border_type`, `image_protocol`, `file_styles`, and the glyph slots `check`, `radio`, `tree_open`, `tree_closed`, `progress_fill` and `title_caps`, `status_caps`, `tab_caps`, `selected_caps`.

```nushell
$env.config.tui.highlight = {fg: magenta, attr: b}
```

- Since 0.118 a key of `$env.config.tui` that does not exist is an error when a TUI starts, `invalid $env.config.tui.<key>`; before, it was ignored.
  A glyph or `file_styles` value of the wrong shape fails the same way, for example a `check` whose `on` and `off` differ in width.
  A color value is not checked: `highlight = 'notacolor'` and `highlight = 5` both start.
- In any color slot, `default` is the terminal's own color; before 0.117 a `bg: default` still gave a near-black fill (measured under `tui run` in a pseudo-terminal).
- Since 0.117 `tui` draws on the terminal's own background, so text reads on a light terminal too.
  0.116 filled every widget with near-black `#121216`, and the area around a `--dialog` with `#08080c`.
- `surface` (behind the widgets) and `backdrop` (around a `--dialog`) set that fill.
  0.116 read them too; 0.117 changed their defaults to the terminal background and lists them in `$env.config.tui`.
  They use only a fill color: the `bg` of a record, or a bare color.
  To keep the 0.116 look:

```nushell
$env.config.tui.surface = {bg: "#121216"}
$env.config.tui.backdrop = "#08080c"
```

- `tui theme {...}` lays slots over `$env.config.tui` for one TUI, so a script can keep its own look apart from the user's config (v0.118).
  It takes every slot but `image_protocol`; an unknown slot is an error, `Invalid value`.
  A slot left out keeps the config value, and a `file_styles` list replaces the list of the config.
- The `*_caps` glyphs take `{open, close}`, one cell each, drawn at the ends of the title bar text, each status segment, each tab title and the highlighted row.
  `check` and `radio` take `{on, off}` (defaults `[x]`/`[ ]` and `(•)`/`( )`).
- `file_styles` is a list of rules for path cells; the first rule that a file matches wins.
  A rule matches on `kind` (`dir`, `file`, `symlink`, `orphan`), `mime_type`, `mode` and `ext`, and sets `fg`, `bg`, `attr` and, with `--icons`, `icon`.
  What a rule does not set follows `LS_COLORS`, as `ls` does.
- `tui table --icons` puts a file icon (it needs a Nerd Font) before each path cell; `--path-columns [file]` makes a column of bare names a path column too (v0.118).

```nushell
ls | insert file { $in.name | path basename } | tui table --columns [file size] --icons --path-columns [file] | tui theme {file_styles: [{ext: txt, icon: 'T'}]} | tui run
```

- The highlighted row of a table is drawn reversed; since 0.118 it has no `▶` marker, so the `tui debug` screen does not show it.
  Read `values.<id>.index` instead.
- Since 0.118 table cells and the `tui label --status` bar draw ANSI colors, so `ansi` and `nu-highlight` output shows in color; 0.117 showed the escape codes as text in a cell (`[36mcall[0m`).
  The title bar drops the colors (source-checked: `help tui label`), and with `use_ansi_coloring` off all widgets drop them (release notes only).
- Since 0.118 a terminal hyperlink (`ansi link`, or the links in rendered markdown) shows as its text, not as its escape codes, in previews, logs, labels, selects, trees and menus.
  The links are not clickable, and a `tui menu` item submits its name without escapes.
- `tui table`, `tui preview` and `tui log` draw a scrollbar on the right border when the content does not fit (v0.118).
- The status bar shows a key hint only for a key that does something (v0.118): `tab:focus` needs two focusable widgets, `[:page` needs tab pages, and a key that a `tui bind` takes loses its hint.
- `tui debug` paints plain text with no colors, so check a color change with `tui run` in a real terminal.

`--border <name>` sets the outline of one widget; `$env.config.tui.border_type` sets the default for all of them, menu dropdowns and dialog frames included.
The names are the `table --theme` names: `single` (the default), `rounded`, `double`, `heavy`, `basic`, …
As a border name, `none` and `default` are errors, unlike `default` as a color; `frameless` draws no lines but keeps the one-cell margin and the title.

```nushell
[a b] | tui table --border rounded | tui debug --size [30 5] | get screen
# => ╭ table (2) ─────────────────╮
# => │item                        │
# => │a                           │
# => │b                           │
# => ╰────────────────────────────╯
```
