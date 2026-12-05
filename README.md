# nushell-skills

[Claude Code](https://claude.ai/code) plugin marketplace with opinionated Nushell development skills.

## Installation

```
/plugin marketplace add nushell-prophet/nushell-skills
```

Then install the plugins you want:

```
/plugin install nushell-completions@nushell-skills
/plugin install nushell-style@nushell-skills
/plugin install nushell-literate-programming@nushell-skills
/plugin install nushell-history@nushell-skills
/plugin install claude-nu@nushell-skills
/plugin install nu-cmd-stack@nushell-skills
```

## Plugins

- **nushell-completions** — teaches Claude Code to write Nushell completions: inline lists, custom completers, `extern` definitions, module naming rules.
  Point it at `--help` output and it produces a ready-to-use completion file, or starts from what `generate completions` (Nushell 0.117) writes.
- **nushell-style** — opinionated Nushell style guide: pipeline patterns, command choices, formatting conventions, testing patterns.
  Activates automatically when editing `.nu` files.
- **nushell-literate-programming** — a common space for the user and the agent in the Nushell terminal: numd, dotnu, REPL capture; it bundles the Common Space output style.
- **nushell-history** — inspects and rewrites the Nushell sqlite command history: `history --long | where ...` recipes and `nu-history-tools` mutation flows (retag cwd, remove entries).
- **claude-nu** — reads Claude Code session transcripts with the `claude-nu` module instead of jq or python: what the user said, what agents ran and what came back, raw records, per-session numbers.
- **nu-cmd-stack** — hands commands to you as a [nu-cmd-stack](https://github.com/nushell-prophet/nu-cmd-stack) file instead of a code block to copy.
  You load it with `cmd-stack load` when you are ready and run the commands with `ctrl+alt+k`; the agent reads which history row ran them, with the exit status.

## Modules

Some skills drive Nushell modules by the same author, each published on GitHub:

- [claude-nu](https://github.com/nushell-prophet/claude-nu) — claude-nu and nushell-literate-programming
- [nu-cmd-stack](https://github.com/nushell-prophet/nu-cmd-stack) — nu-cmd-stack
- [nu-history-tools](https://github.com/nushell-prophet/nu-history-tools) — the write side of nushell-history
- [numd](https://github.com/nushell-prophet/numd), [dotnu](https://github.com/nushell-prophet/dotnu), [nu-goodies](https://github.com/nushell-prophet/nu-goodies), [nu-kv](https://github.com/nushell-prophet/nu-kv) — nushell-literate-programming

[cozy](https://github.com/nushell-prophet/cozy), a terminal environment for AI sandboxes, loads all of them out of the box, except nu-history-tools.

## Development

`toolkit.nu` provides convenience commands for skill development:

```nushell no-run
nu toolkit.nu vendor           # Copy from ~/.claude/skills into plugin directories
nu toolkit.nu install-locally  # Copy from plugin directories to ~/.claude/skills for testing
```

## Credits

The String Quoting ladder and the empty-check rule of nushell-style are adapted from [hustcer/nushell-pro](https://github.com/hustcer/nushell-pro) (MIT).

## License

MIT
