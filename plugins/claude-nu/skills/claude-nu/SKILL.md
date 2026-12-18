---
name: claude-nu
description: This skill should be used whenever you need something out of Claude Code session transcripts (`~/.claude/projects/**/*.jsonl`) — what the user said and when, the session where something was decided, what an agent ran and what it returned, which tool calls failed, the raw shape of a record type, token or tool counts per session, the duration and the tokens of each turn. Reach for it before writing jq, python or grep over those files: the user's `claude-nu` Nushell module already does the parsing, the filtering and the scoping. Load it before the first `claude-nu` command of a session: it names the columns each command returns, and a guessed name fails.
---

# claude-nu — Claude Code sessions as tables

Every Claude Code session is a JSONL file under `~/.claude/projects/<encoded project path>/`, subagents under `<session>/subagents/`.
Past agents on this machine wrote 3,191 jq, python and shell commands against these files and the corpora built from them, and each one rewrote the same filters: keep `type == "user"`, drop tool results and the wrappers Claude Code writes itself, join `tool_use` to `tool_result` by id.
`claude-nu` is those filters, once.
Do not parse the transcripts by hand; when claude-nu cannot answer, `claude-nu records` still hands you every raw line as a row.

## Load it

Clone [claude-nu](https://github.com/nushell-prophet/claude-nu), then `use /path/to/claude-nu/claude-nu`.
A one-shot `nu --commands` from the Bash tool loads no config, so put that `use` at the top of a script file and run `nu file.nu` — nu inside bash quotes is painful.
In cozy, the autoloads load it in an interactive nu and in the nushell MCP `evaluate` tool; from Bash, `nu --config ~/.config/nushell/autoload/modules-core.nu --commands '...'` loads it, and the clone is `~/repos/claude-nu/claude-nu` (a bare `use claude-nu` is not found: `~/repos` is not in `NU_LIB_DIRS`).
End every pipeline you are going to read with `| to nuon`.

## The one rule: scope is to the left of the pipe

Every command reads the sessions piped into it; with no input, the current project's top-level sessions.

- The current project: nothing piped.
- One session: `claude-nu sessions --session <selector> | ...`. The selector is a UUID, a unique id prefix (`'9787e004'`, quoted — bare, it parses as a file size), a subagent id (`agent-a1b2...`), a `/rename` name, or a path.
  `--session` already looks in every project, so an `--all-projects` beside it changes nothing, and a `claude-nu projects |` before it is an error.
  Inside `each {|r| ... }` over records, the item is piped in too, and `--session` is an error there as well: write `[$r.id] | claude-nu messages`.
  Over a list of ids, `each {|id| claude-nu sessions --session $id }` works:
  a piped string equal to `--session` is one scope.
- The whole machine: `claude-nu projects | ...` — each project row stands for its top-level sessions.
  Not `claude-nu sessions --all-projects | ...`: the same set, but it parses every file for session columns first (40 s against 2.4 s).
- Subagent transcripts too: `claude-nu sessions --subagents | ...`.
- Any list: `glob .../*.jsonl | ...`, `['9787e004' 'agent-a1'] | ...`.
- Any result: every row of `messages`, `tool-calls` and the others carries `session`, so `claude-nu messages 'x' | claude-nu tool-calls` reads the sessions where x was said.

## Commands, by what you want

- **What the user said**: `claude-nu messages 'regex'`.
  The regex ignores case, as in `tool-calls`, `timeline` and `records`; `--case-sensitive` matches the case as written.
  Rows `{text, kind, timestamp, uuid, session, project, project_name}`.
  The text is in `text`, the name `timeline` uses too: not `message` (the raw record's envelope), not `content`.
  `where kind == typed` keeps the user's own words; the other kinds are `bash-input` and `bash-output` (a `!` command and its output), `file` (a file attached with `@`, or changed on disk during the session), `system`, `response`.
  Already dropped: tool results, slash-command and hook wrappers, turns that open with `<system-reminder>`, `[Request interrupted by user]`, and the copies a resumed session makes of its parent's records.
  `--include-responses` adds the assistant's text (a `role` column), `--include-system` keeps the wrappers, `--raw` gives the records.
  `--context N` also returns the N rows before and after each hit in its session; `hit` marks the matches.
- **What the agent did**: `claude-nu tool-calls 'regex'` — the regex matches the tool name or the input rendered as JSON.
  Rows `{tool, input, timestamp, id, uuid, ...}`.
  One tool: `--tool Bash` or `--tool [Read Edit]`, exact names with their own rg pre-filter, so a rare tool is found 5x faster than with `where tool == ...` machine-wide.
  The nushell MCP tool keeps its command in `input.input`.
- **What came back**: `claude-nu tool-calls --results` adds `result` and `is_error`; the regex then searches results too.
  It parses whole files, so ask for it when you need it.
- **Both, in file order**: `claude-nu timeline` — one row per text, thinking, tool_use or tool_result block, `{role, kind, text, tool, id, is_error, ...}`; for "what came right before this call".
- **Workflow tool runs**: `claude-nu workflows` — one row per run, `{id, status, duration, error, name, phases, agents, ...}`.
  A subagent row of `sessions --subagents` names itself with the columns `agent_id`, `agent_type`, `workflow`, `agent_label`, `phase`.
- **Duration and tokens per turn**: `claude-nu turns` — one row per turn, `{turn, prompt, ended, seconds, requests, input, output, cache_read, cache_write, context, uuid, ...}`.
  A turn ends at the `turn_duration` record that Claude Code writes when the agent stops; `seconds` is its `durationMs`, rounded.
  A turn with no such record — the running one, or one stopped with Esc — has a null `seconds`, and `sort-by seconds --reverse` puts it first: `where seconds != null` before the sort.
  `prompt` is empty for a turn that a background task started; such a turn can count `seconds` from the start of an earlier turn, and `--stale-timer` adds the column `stale_timer` that marks it.
  The tokens of a subagent are in its own transcript, not in the turn of its parent.
  It takes no `--since`/`--until`: scope it with `sessions --since`.
- **What the user typed as commands**: `claude-nu slash-commands` (`--all` keeps /clear, /model ...).
- **Anything else in a transcript**: `claude-nu records` — one row per line, `{type, uuid, timestamp, record, ...}`, the whole line under `record`; its regex matches the line as JSON (`records '"permissionMode":"plan"'`).
  Many record types carry no time, so their `timestamp` is null, and `where timestamp > … and timestamp < …` fails with `and` on `nothing`: take a time window with `records --since … --until …`.
- **The sessions themselves**: `claude-nu sessions` rows are `{summary, last_timestamp, user_messages, path, session, parent_session_id}`.
  `session` is the key every other command uses (`agent-<id>` on a subagent row); `session_id` names the parent there.
  `user_messages` is the list of the messages, not a count; the count is the column `user_msg_count`.
- **Numbers per session**: `claude-nu sessions --columns a,b` (tab-completes; `--all-columns` for every one).
  `--columns` replaces the default set: only `path`, `session` and `parent_session_id` stay, so name `summary` or `last_timestamp` too if you need them.
  `tool_counts`, `token_usage`, `turn_count`, `first_timestamp`, `edited_files`, `git_branch` (the first branch alone; `records` holds the `gitBranch` of each line), `plan_mode_used`, `canvases` (the canvases `md-canvas open` bound the session to) ...
  `size` and `modified` come from the file listing and open no file; `projects` rows carry `size` too.
- **A session as markdown**: `... | claude-nu export-session` (`--tools` keeps the calls).
- **Recent work below a directory**: `claude-nu recents` — the sessions of the last 4 days that started in the current directory or below it, one list across every project there, oldest first.
  Rows `{summary, user_msg_count, canvas, last_timestamp, session, dir}`: `session` is the first 8 characters of the id, which every session input reads as a prefix, and `dir` is relative to the current directory.
  A session that the model never answered shows only with `--include-empty`.
  The worktrees of a monorepo often sit beside it, not below it: run it from the directory that holds both.
  `claude-nu recents <session>` pastes into the command line the command that continues the session (`md-canvas open <canvas> --editor`, else `claude --resume`); it needs the REPL.
- **Where a hash was named**: `claude-nu hash-sessions <hash>`
  — a git sha or a Change-Id (or a prefix of either), or an IPFS CID;
  one row per session where it appeared.
  Rows `{session, user, shell, assistant, tool_use, tool_result, first, last, ...}`:
  each count says where the hash stood,
  so `where user > 0` keeps the sessions where the user typed it.
  It reads the sessions piped in, as `timeline` does;
  a hash that a subagent printed needs `claude-nu sessions --subagents |` in front.
- **What runs now**: `claude-nu live-sessions`
  — one row per Claude Code process on this machine, `{session, name, status, cwd, pid, kind, started, updated, ...}`, from every project;
  `where cwd == (pwd)` narrows it.
  `cwd` is where the session started.
  A row pipes on into `messages`, except for a session that has no transcript yet.
- **Message a running session**: `claude-nu send <session> <text>`
  — the session is an exact id or name, else a unique id prefix;
  one JSON line goes into the inbox socket of cross-session messaging, the `socket` column of `live-sessions`.
  A zero exit means the line reached the socket, not that the session took it:
  a session that bypasses permission prompts holds a message from a shell until the user approves it.

`--since`/`--until` take a duration (`1wk`, meaning ago), a date or a datetime, on `sessions`, `messages`, `tool-calls`, `slash-commands`, `timeline`, `records`, `workflows`, `recents` and `hash-sessions`.
A message, call or record is compared by its own timestamp, a workflow run by its `started`, a session by its file mtime.
For a session, `--active-since`/`--active-until` compare its record span instead: it keeps a session that was open inside the window.

## Recipes

Each of these is a past intent from the transcripts, redone; `references/recipes.md` has more.

```nu
# Where did the user say it, across every project
claude-nu projects | claude-nu messages 'semantic.feed' | select timestamp project_name text

# The turns around a hit: the reply the user was answering, and the one after
claude-nu projects | claude-nu messages 'dropped --rename' --context 1 --include-responses

# Which session ran a command, and what it printed. --results parses whole
# files: one project takes seconds, the whole machine a minute.
claude-nu projects | where name =~ 'claude-nu' | claude-nu tool-calls --results --tool Bash 'git commit'
| where input.command =~ 'git commit' | select timestamp session result

# What failed in the last session
claude-nu sessions --last | claude-nu tool-calls --results | where $it.is_error | select tool input result
```

## Pitfalls

- A datetime column renders as "4 months ago"; `format date '%F %T'` when you quote it.
- Rows come session by session, newest session first; `sort-by timestamp` for one timeline.
- `sessions` rows carry both `path` and `session`; `messages`, `tool-calls` and `records` rows name it `session`. Both pipe onward.
- A regex with a line anchor or a JSON-escaped character can hide from the rg pre-filter over the raw file; `--no-rg` matches in-engine.
- A plain `rg` over `~/.claude` can return nothing, silently: on this machine `~/.claude` is a git repo whose `.gitignore` is `*`. claude-nu passes `--no-ignore`; a hand-rolled rg needs it too.

The worked chapters with their real outputs are the claude-nu repo's `guide/*.nu` (dotnu embeds).
