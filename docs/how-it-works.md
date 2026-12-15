# How it works

The replacement chain in depth. [design.md](design.md) is the contract between the parts; this page explains why each part is shaped the way it is. Where the two differ, this page follows the code.

## 1. Where the system prompt comes from

| Layer | Written by | Reached by |
| :- | :- | :- |
| Billing header and identity line | the CLI, fixed | nothing, on purpose |
| The engine's sections: the main body, then the session mechanics (memory, environment, background jobs, focus view and the others a session needs) | the CLI's engine (the part of Claude Code that assembles the system prompt), in `prompt.compose` | the mod: the body always, other engine sections only when `drop-sections` lists them |
| Conditional sections for the tools in play | the CLI, after compose | nothing |
| The host's appended block | Desktop (`appendSystemPrompt` on stdin), the VS Code extension | the shim, for Desktop |
| Server-side blocks | the API, after the request arrives | their text is out of reach; one safety block appears only while the tool list holds Desktop's browser, computer-use or simulator tools, so `drop-servers` on those servers keeps it out |

Outside the system prompt the request also carries the tool definitions, CLAUDE.md and the memory index in the first message, MCP server instructions, skills and deferred tool names in the next, and system reminders throughout. souffleur touches none of them. The one other thing the mod changes is the query of a built-in WebSearch call, which `websearch.md` can put text in front of (section 3).

## 2. The config directory

Mod, hook and shim read one directory:

1. `$SOUFFLEUR_DIR`, when it holds an absolute path. A leading `~/` is expanded against `HOME`; any other relative value is ignored as if unset, because the hook runs in the session's working directory and would otherwise scatter state into projects.
2. Otherwise `$HOME/.claude/souffleur`. The hook and the shim fall back on the account database's home directory when `HOME` is empty. The mod cannot reach it and passes through instead, and `launch.sh`, which needs the config directory only when Claude Code does not set `CLAUDE_PLUGIN_DATA`, then exits without running the hook.

Nothing lives in the plugin's own directory, which moves to a new path on every plugin update.

**Who sees `SOUFFLEUR_DIR`.** Desktop starts the shim, so the shim sees only the environment Desktop itself was started with. A value in Claude Code's own settings reaches the CLI, and so the mod and the hook, but never the shim. On macOS, put it where Desktop starts (`launchctl setenv SOUFFLEUR_DIR /path`, then quit and reopen Desktop), or leave it unset everywhere. The shim writes a hash of the directory it uses into the marker (`dir`, below); the hook compares it with its own, records the result as `sameDir` in the session report, and adds an explanation to the report's `error` when they differ. A shim older than that key sets no `dir`; then nothing can be told, and the report has no `sameDir`. `/souffleur status` repeats it on the `Shim` line.

**How a file is read.** The Go side (shim, hook and manager) reads every config file through one reader: open without blocking, require a regular file, read at most 4 MiB, drop a leading UTF-8 BOM. A FIFO, a device, a directory or a larger file reads as missing for that call, so a stray file can never hang a session. The shim additionally treats text that is not valid UTF-8 as missing.

The mod makes the same checks, a regular file of at most 4 MiB with the BOM dropped, and asks the engine for a byte range, which the engine serves only from a regular file, so a FIFO is refused at once. It sorts what fails them differently: such a file is unreadable, not missing. An unreadable `prompt.md` passes the session through (`why` is `unreadable-prompt`) and says so in the transcript and in `/souffleur status`; the other files show as unreadable in `status`. The mod does not check that the text is valid UTF-8, so a `prompt.md` saved as UTF-16 or GBK goes in as whatever characters the engine decodes from those bytes.

## 3. The body: the mod

`plugin/hooks/register.ts` registers four hooks: `prompt.compose`, `tool.call` (for WebSearch only), `session.start` and `command.run` for `/souffleur`.

**`prompt.compose`** runs where the engine assembles its sections. The handler calls `next(e)` to get them, each with an `id`, `text` and `scope` (`shared`: placed before the cache boundary and the same in every session; or `session`), and returns a new list:

1. **The body goes.** The engine's main body is the short layout's one section `lean_body` (the short layout is called lean, and `/souffleur status` shows `layout lean`), or the full layout's six: `intro`, `system`, `doing_tasks`, `actions`, `tools`, `tone`. An id is matched whole.
2. **What `drop-sections` lists goes too.** One engine section id per line, `#` starts a comment, and a line matches the whole id: `brief` drops the section `brief` and nothing else. It is absent by default and is applied only when the body is swapped.
3. **Everything else stays**: the engine's session mechanics, and every section another plugin added. The engine's own ids have no `:`; none of the ids in the compose records of real sessions has one. An id with a `:` belongs to a plugin (plugins name theirs `<plugin>:<name>`) and is never dropped, even when `drop-sections` names it, so a plugin that shares its name with an engine section loses nothing to the body rule or to `drop-sections`.
4. **Your `prompt.md`** becomes one section, `souffleur:body`, with `scope: "session"`: your text differs from everyone else's, so it belongs after the cache boundary. An earlier `souffleur:body` in the list is replaced, never doubled.
5. **Order**: every shared section, then `souffleur:body`, then every other session section. The engine skips a compose hook that puts a shared section after a session one.

The engine section names the mod knows. Every id seen in the compose record of a real session is on the list:

```
bare  lean_body  intro  system  doing_tasks  actions  tools  tone
memory_static  communication  pronouns  action_caution  user_privacy  task_continuity
fable_identity  llm_rnd_capabilities  tool_param_json  session_guidance  memory
env_info_static  env_info_simple  bg-session  context_management  brief  focus_mode
act_dont_rederive  delivering_work_max  overcorrection  subagent_steer_delegation
opus5_reduced_delegation  original_games  heron_brook  brook_heron  finishing_work
notes_and_feedback  willow_tern  autonomy_append  endconv_deferred_hint  total_tokens
repl_working
```

A session composes only some of them. The ids one session actually composed are in its compose record (below), which is the list to pick `drop-sections` entries from.

**Which sessions swap.** Decided from what the engine passes (`e.surfaces`, `e.traits`), `CLAUDE_CODE_ENTRYPOINT` and `CLAUDECODE` in the CLI's own environment; this session's hook report is a second signal, consulted in one case only:

| Session | Surfaces | Traits | Entrypoint | `CLAUDECODE` | Hook report | Result |
| :- | :- | :- | :- | :- | :- | :- |
| Terminal, background session, VS Code | non-empty | | | | | swap |
| Desktop with a client attached | `["desktop"]` | | `claude-desktop` | | | swap |
| Desktop with none attached yet (claimed from the prewarmed spare, started by another session) | empty | `print` | `claude-desktop` | unset | `desktop`, `ssh`, or none readable | swap |
| A `claude` started inside a Desktop session whose environment has lost `CLAUDECODE` | empty | `print` | `claude-desktop` (inherited) | unset | `other` | pass through |
| `claude -p` from a Desktop session's Bash tool | empty | `print` | `claude-desktop` (inherited) | set | | pass through |
| `claude -p` | empty | `print` | `sdk-cli` | | | pass through |
| Agent SDK | empty | `print` | `sdk-py`, `sdk-ts` | | | pass through |
| In-process teammate | any | `teammate` | any | | | pass through |
| Teammate in a tmux or iTerm pane | non-empty | | | | | swap |

`surfaces` is the list of clients attached when this render ran, and the CLI version does not decide it. On one machine, with the same CLI 2.1.345, 14 of 21 Desktop sessions composed with `["desktop"]` and 7 with `[]`: the empty ones were claimed from the prewarmed spare or started by another session. Without surfaces, a Desktop session looks like `-p` and the Agent SDK. Desktop and VS Code carry the `print` trait (the CLI's stdout is a pipe), and a `claude -p` started in a Desktop session's Bash tool inherits `CLAUDE_CODE_ENTRYPOINT=claude-desktop`, so neither traits nor entrypoint tell them apart.

`CLAUDECODE` does. Claude Code sets it for the commands a session runs, its Bash tool among them; Desktop starts its own CLI without it, and none of the Desktop CLI processes running on the test machine had it. The mod reads it with the same host call as the entrypoint. It was checked with CLI 2.1.332 and 2.1.346 against a local stand-in API, with `CLAUDECODE` set and unset, and in one run end to end: a session started the way Desktop starts its CLI swapped, and the `claude -p` its Bash tool started passed through.

The hook report is the second signal. A session whose entrypoint is `claude-desktop` and whose `CLAUDECODE` is unset swaps unless its report says `other`: the hook classifies the CLI by its executable's path, so it can tell a CLI that is not the Desktop app's even when the environment says otherwise. A report that is missing (hooks switched off, a Desktop session over SSH that leaves plugin hooks out, `launch.sh` exiting quietly, a hook stopped before it wrote anything), unreadable or already pruned does not stop the swap. Once a report has said `desktop`, `ssh` or `other`, the mod keeps that answer for the rest of the process. `-p` and the SDK have `--system-prompt` and `system_prompt` of their own; an in-process teammate's job comes from the prompt that spawned it.

**The record.** Compose writes `state/compose/<session id>.json`: `v`, `at`, `entrypoint`, `surfaces`, `traits`, `model`, `sections` (every id the engine composed, in order), `dropped` (the engine ids left out), `pluginSections` (the ids other plugins added), `layout` (`lean` when `lean_body` is present, `full` when `intro` is, `unknown` otherwise), `swapped`, and `why` (`ok`, `off`, `no-config-dir`, `teammate`, `headless`, `no-prompt`, `blank-prompt`, `unreadable-prompt`). A record written by an earlier build can hold `no-report`, a Desktop session passed through for want of a hook report; `/souffleur status` explains it, and the next request writes the record again. The session id comes from `$.session.id()` at the time of the call, so it changes on `/clear`, resume and fork. The file is rewritten only when one of those facts changes or the file is gone. Renders with the `teammate` or `analysis` trait (an in-process teammate, a `/context` measurement) do not write it, since they are not what the session sends; an `analysis` render is still swapped. A layout the mod has not seen is still swapped, and both the transcript and `/souffleur status` warn about it.

**What the record says.** It holds the result of the latest compose, and `/souffleur status` repeats it on its `Prompt` line. The thread that is already running can be sending something else: it keeps the system prompt it recorded at its first request until its next compaction. So after `off` is created, or `prompt.md` or `drop-sections` changes, in the middle of a session, the record and `status` describe the new render and the thread keeps sending the old prompt until it compacts. When two composes in one process come out differently, `status` adds a line saying so. What went out is in the transcript's `prompt_snapshot` attachment ([verify.md](verify.md#the-transcript)).

**`tool.call`**, for the built-in WebSearch only, puts the text of `websearch.md` in front of the search query. WebSearch hands its query to a small model that does the searching, and the query is the one part of that model's prompt a mod can reach. The query becomes the file's text with its leading and trailing whitespace removed, a blank line, and then the query the model wrote. The file is read at every WebSearch call, so an edit applies to the next search in the same session. The query goes on as it came when `off` exists, when the file is missing, unreadable or only whitespace, when the query itself is blank, and when it already begins with that text and a blank line, so a second pass through the chain does not double it; a failure inside the handler leaves it as it came as well. This hook works in every session, `-p`, the Agent SDK and subagents included, whether or not the session's body is swapped. MCP search tools are not touched.

Three things follow from where the text lands:

1. It reaches the main model again. WebSearch's result opens with `Web search results for query: "…"`, which now holds the whole extended query, and the permission prompt for the search shows it as well.
2. The file has no length limit besides the 4 MiB every config file shares, while WebSearch's result is capped at 100,000 characters. Keep it short.
3. A `PreToolUse` hook of your own sees the query with the text already in front.

Checked with real CLIs 2.1.332, 2.1.345 and 2.1.346 against a local stand-in API; no run has gone through the real search model. [versions.md](versions.md) lists what was checked against what.

**`session.start`** prunes `state/compose/` to 200 records, the current session's and the newest 199 others, as the hook does (this needs `$.fs.remove`, Claude Code 2.1.345; the hook prunes as well), and registers `/souffleur` last, without `isTerminalOnly`, so the command works in Desktop and VS Code too.

**`/souffleur`** takes `status` (the default), `on`, `off`, `desktop on`, `desktop off` and `help`:

1. `off` creates `off`; `on` deletes it.
2. `desktop on` deletes a pending `uninstall` first (it outranks consent in the hook), creates `consent`, and deletes every `state/heal/*.json`, so a Desktop version the hook had given up on is tried again (the same files hold the times of a successful fresh install, which go with them). While `off` exists it says the install waits for `/souffleur on`.
3. `desktop off` creates `uninstall` and deletes `consent`, which would otherwise put the shim back once the restore is done. It says that `off` does not hold the restore back.
4. Deleting a file needs `$.fs.remove`, from Claude Code 2.1.345. On older versions each command prints the `rm` to run by hand.
5. `status` is described in [verify.md](verify.md#souffleur-status).

**What it cannot reach.** Text added after compose: `--append-system-prompt` (where Desktop's block lands), MCP server instructions, output style instructions (an output style's text goes with every request). And everything, when `--system-prompt`, an SDK string `systemPrompt` or `--agent` replaces the default prompt wholesale.

**What it does not do.** It never starts processes and never makes network requests (`plugin.json` declares no network hosts). Claude Code reads a mod's host calls off its source before loading it and refuses one that uses `$` or its members as values, so every call is spelled in full, `$.env.get('HOME')` rather than `$.env.get(name)`.

## 4. Desktop's block: what Desktop sends its CLI

Desktop never passes a system prompt on the command line. It starts its bundled CLI with `--output-format stream-json --input-format stream-json --verbose --await-initialize …` and then talks to it with `control_request` messages on stdin, one JSON object per line. Desktop 19.9903.1 can also, behind a server-side flag, pass those arguments as a JSON list in `CLAUDE_CODE_ARGS_FROM_ENV`, with only `--args-from-env` in argv; the shim reads both forms.

| Message | When | Fields the shim looks at |
| :- | :- | :- |
| `initialize` | a CLI starts | `appendSystemPrompt`, `appendSubagentSystemPrompt`, `sdkMcpServers`, `sdkMcpServerConfigs`, `sdkMcpServerManifests` |
| `claim_session` | a new session claims the prewarmed spare | `append_system_prompt`, `sdk_mcp_servers` |
| `mcp_set_servers` | each time Desktop reconciles its servers | `servers` |

Desktop keeps one CLI started ahead of time (the spare), and a new session claims it, so most sessions receive their block through `claim_session`. The CLI appends the block after the mod's compose has run, which is why the mod cannot reach it, and Desktop checks its download, so the block cannot be changed at the source. That leaves stdin.

## 5. The shim

**Three roles, one binary.** Which role the binary plays is decided by its name and by one environment variable, never by its arguments:

1. **Filter**, when `SOUFFLEUR_FILTER=1` is set: the shim's helper process, below.
2. **Shim**, when its name is not `souffleur` and a regular file `<its own path>.real`, or `<its own directory>/claude.real`, exists and is not the binary itself (`os.SameFile`, so a link back to the shim never counts as the real CLI). The first name covers Desktop's bundle (`claude` → `claude.real`) and an SSH host's one file per version (`2.1.345-…` → `2.1.345-….real`); the second is the name every earlier shim used.
3. **Manager**, when it is named `souffleur`: `hook`, `install`, `uninstall`, `status`, `doctor`, `version`, `help`.

Under any other name with no real CLI beside it, the binary is a shim that lost its CLI. It prints `souffleur: the real Claude Code CLI is missing beside <path>; reinstall this Desktop version or run souffleur uninstall` to stderr and exits 127, the status of a missing executable. It never runs manager commands under another name, so `claude doctor` can never reach souffleur's doctor.

**Paths.** In this order:

1. `--args-from-env` comes first and `CLAUDE_CODE_ARGS_FROM_ENV` does not hold a JSON list of strings: exec the real CLI, which refuses to start and says so, marker `why=args-env-unparsed`.
2. No `--input-format stream-json` in the arguments, argv's or that list's (`--version`, `mcp`, `plugin` and the other subcommands): exec, `why=not-stream`.
3. The config directory is not a directory: exec, `why=no-config`. The shim never creates it.
4. `off` exists: exec, `why=off`.
5. `schema` is a regular file holding a number above 1, or text that is not one integer: exec, `why=schema`. A `schema` the reader refuses (a directory, a FIFO, a larger file) reads as missing, that is 1, like every config file.
6. Otherwise rewrite: `mode=rewrite`, `why=ok`. If the filter cannot be started, exec with Desktop's stdin untouched, `why=spawn-failed`.

Every path ends in `exec`: the real CLI replaces the shim in the same process, with argv[0] set to the real CLI's path. In passthrough the shim writes its `shim.jsonl` record just before. When the exec itself fails (the real CLI is not executable, say), the shim writes `exec <path> failed (<errno>)` to `shim.log` and the cause to stderr, and exits 127, which is what Desktop sees.

**The topology.** For a rewrite the shim creates a pipe and starts the filter: its own binary again, with `SOUFFLEUR_FILTER=1`, Desktop's stdin as its stdin, the pipe's write end as its stdout and `/dev/null` as its stderr. It then makes the pipe's read end its own fd 0 and execs the real CLI. The CLI therefore keeps the pid Desktop started: Desktop's SIGTERM and SIGKILL reach the CLI itself, its exit status is Desktop's to read, and nothing has to be forwarded. stdout and stderr are the CLI's own throughout. `SOUFFLEUR_FILTER` and the record the shim hands the filter are removed from the shim's own environment before the exec, so neither the CLI nor anything it starts sees them.

Before this layout, the shim spawned the CLI as a child and forwarded signals; a SIGKILL to the shim then left the real CLI running its turn as an orphan.

**The filter** forwards stdin line by line and lives exactly as long as stdin flows and its CLI is there. It ignores SIGPIPE, SIGINT, SIGTERM, SIGHUP and SIGQUIT, so a Ctrl-C in a terminal or a signal to the whole process group cannot cut the CLI's stdin off under it. It stops for one of three reasons, logged as `end: <reason>` and kept in its record:

1. `stdin closed`: Desktop closed stdin. The CLI sees EOF once the filter is gone.
2. `pipe broken`: the CLI closed its stdin or is gone.
3. `parent gone`: the CLI exited while Desktop's stdin was still open. The filter checks its parent pid every 250 ms; on Linux the kernel also signals it (`Pdeathsig`, `SIGWINCH`, whose default action is to be ignored, so a CLI that dies before the filter has set up its handler cannot kill it unrecorded) when the thread that started it, the one that became the CLI, ends. It never outlives its CLI, and it writes its record on the way out.

The filter writes its record to `shim.jsonl` before it exits, and the pipe closes only then, so whoever reads `shim.jsonl` after the CLI has exited finds the record there.

**What is parsed.** A line is parsed only if it contains `appendSystemPrompt`, `append_system_prompt`, `sdkMcpServers`, `sdk_mcp_servers`, `mcp_set_servers`, or the quoted words `"initialize"` or `"claim_session"` (inside a JSON string a quote is escaped, so those can only be a whole string). base64 has no quotes, so a 5 MB image line is never parsed. Parsing is strict (one JSON object and nothing after it, valid UTF-8, no unpaired surrogate escapes), numbers are kept exactly as written, and the result is re-encoded without HTML escaping. A line that fails any of this, or is not a `control_request` of the three subtypes, goes through byte for byte. A line that cannot be encoded after rewriting goes through as it came.

**`off` and `schema`, again for every control request.** A prewarmed CLI may have been started minutes before the session that claims it. So before it rewrites a control request, the filter checks `off` and `schema` again; when either says pass through, that line goes out as Desktop sent it, `shim.log` says `<subtype> passthrough (off)` or `(schema)`, and the record lists it under `passed`. The marker still says `rewrite`, because it was set when the CLI started.

**`append.md`.** Read for every control request.

1. With text, it replaces the field. Sections of Desktop's original that belong to this one session, from a line starting with `## The user forked this session` or `## You are a session started from another session` up to the next line starting with `#` or `<`, are carried over after it verbatim; `append.md` cannot know them.
2. With only whitespace, the field is removed when nothing is carried over; when there are carried sections, they become the whole field.
3. Missing (or unreadable, or not UTF-8): the field passes, and only the original is saved.

**`subagent-append.md`** (experimental). When non-blank, its text is set as `initialize.appendSubagentSystemPrompt`, whether or not Desktop sent one. The CLI ignores that field unless `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT` is set, so on the rewrite path the shim sets it to `1` before the exec, unless Desktop already set it, and only when the file is non-blank at that moment. The environment is fixed when the CLI starts, so a file created later applies from the next CLI process on. The variable is set before the filter is started, so when the filter cannot be started and the shim falls back to the real CLI with Desktop's stdin untouched (`spawn-failed`), the CLI still has it.

**`drop-servers`** (experimental). One server name per line, `#` starts a comment. Names are compared lowercased, with every character that is not a Unicode letter, mark or number turned into `_`, so `Claude Browser` and `claude_browser` are the same name (a combining mark, `²` or `Ⅷ` is kept, not turned into `_`). The listed names are removed from `sdkMcpServers`, `sdkMcpServerConfigs`, `sdkMcpServerManifests`, `sdk_mcp_servers` and `servers`. Desktop's own servers run inside Desktop and the CLI only knows their names, so a removed name is a server the CLI never connects to, whose tools and instructions never reach the request.

**What it keeps.**

1. `originals/<sha12>.md` for every distinct block Desktop sent (`subagent-<sha12>.md` for the subagent field), plus `latest.md` and `subagent-latest.md`. The newest 50 content files stay, and seeing a text again refreshes its file's time, so what is pruned is what Desktop stopped sending.
2. `log/shim.log`, one line per decision, prefixed with the time and the pid: the shim's lines carry the CLI's pid (it is the same process), the filter's lines its own.
3. `log/shim.jsonl`, one record per shim: written by the shim just before it execs on a passthrough path, by the filter when it ends on the rewrite path. The record type is `shim.Record` in `internal/shim/logs.go`; [verify.md](verify.md#the-records) lists its fields. Neither record knows whether the exec worked. When it fails, a rewrite session leaves a record that looks like a normal one (`rewrite`, `ok`, and `end` `parent gone`, the filter's parent being the shim that has exited, or `stdin closed` if Desktop closes stdin first) and a passthrough session the record it wrote before; only `shim.log` has the failure.
4. Both logs rotate to `.1` past 1 MiB. Rotation and every append take an `flock` on `log/.lock`, so concurrent shims and filters neither lose the rotated file nor append to a file another has just renamed away. The lock is waited for at most 500 ms. A process that does not get it in time, because another was stopped while holding it, appends without it and leaves rotation alone: a log must never hold up a session, and the price is that such a line can land in a file another process is renaming away.

A failure to read config, save an original or write a log never blocks the session.

**The marker.** On every path the shim puts `SOUFFLEUR_SHIM` in the environment the real CLI gets, replacing one it inherited: one line of ASCII, `key=value` pairs joined by `;`, at most 256 bytes.

| Key | Value |
| :- | :- |
| `v` | the protocol number, `1` |
| `build` | `<version>+<short commit>`, for example `0.1.0+3c91ecc` |
| `mode` | `rewrite` or `passthrough` |
| `why` | `ok`, `off`, `no-config`, `schema`, `not-stream`, `args-env-unparsed`, `spawn-failed` |
| `pid` | the CLI's own pid: the shim execs the CLI, so the two are the same |
| `schema` | the highest config schema this shim understands |
| `dir` | the first 12 hex digits of the sha256 of the config directory the shim uses |

The name avoids words such as `TOKEN` and `KEY`, which `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` strips from hook environments. A process inherits the marker from whatever started it, so a `claude` started from a Desktop session's Bash tool carries its parent session's marker. Readers classify a marker for one CLI process:

1. `none`: no marker.
2. `inherited`: present, but its `pid` is not this CLI's, or the value cannot be parsed (longer than 256 bytes, or without a numeric `v`).
3. `unknown-protocol`: `pid` matches, `v` is not one this build understands. A marker that does not parse never gets here; it reads as `inherited`.
4. `newer-schema`: `pid` matches, `v` known, `schema` above this build's.
5. `ours`: `pid` matches, `v` known, `schema` not above this build's. Only this one is valid.

## 6. The hook

`plugin/hooks/hooks.json` declares the mod under `"modules"` and a SessionStart command hook under `"hooks"`. The `"hooks"` wrapper matters: a SessionStart key outside it passes `claude plugin validate` and is then silently dropped. The matcher is `startup|resume|clear|fork`, so every new session id gets a report (`compact` keeps the id). The command is `sh "${CLAUDE_PLUGIN_ROOT}/launch.sh"`, so the script needs no exec bit; synchronous, with a 30 second timeout. A command hook runs even when a guard skips the mod's compose, which is why installing is the hook's job.

**`launch.sh`** points stdout and stderr at `/dev/null` first, because a SessionStart hook's stdout becomes model context. It picks `dist/souffleur-<os>-<arch>` and exits quietly when there is none (anything but macOS and Linux on arm64 or amd64). It copies the binary through a temporary name to `${CLAUDE_PLUGIN_DATA}/<build>/souffleur`, or `<config directory>/bin/<build>/souffleur` when Claude Code does not set `CLAUDE_PLUGIN_DATA`, since the plugin's own directory moves on every update; with no config directory either (no `HOME` and no absolute `SOUFFLEUR_DIR`), it exits quietly. It keeps the build it is about to run and the newest other one; it never deletes its own build, whatever the clock says about the others, touches its own directory with `touch -c` so a concurrent prune cannot turn it into an empty file, and removes a stray file where a build directory belongs. Then it runs `souffleur hook` as a child with the hook input on stdin, and exits 0 whatever happens.

**`souffleur hook`** points its own fd 1 and 2 at `/dev/null` as well and does not rely on `launch.sh` having done it. It reads `session_id` and `source` from the hook input (at most 1 MiB, giving up after 2 seconds) and sets a deadline 25 seconds ahead: every lock wait and every external tool the installer runs is cut to what is left of it, so a slow step rolls back before Claude Code's 30 second timeout kills the hook. A rollback's own tools may run up to 4 seconds past the deadline. Then:

1. **Find the CLI.** Walk up from its parent, skipping `sh`, `bash`, `zsh`, `dash`, `fish`, `busybox` and `env` (also as login shells, `-zsh`). The first process that is not a shell is the CLI. On macOS each ancestor costs one `ps -ww -o pid=,ppid=,comm= -p <pid>`, about 3 ms (listing the whole table costs tens of milliseconds); `comm` there is argv[0], and Desktop and the shim always start the CLI with its absolute path. On Linux it reads `/proc`. The walk stops at the first CLI on purpose: a terminal `claude` started inside a Desktop session has the Desktop CLI as a grandparent.
2. **Read the marker** from its own environment, which it inherited from the CLI, and classify it against the CLI's pid.
3. **Classify the path.** `<version>/<hash>/claude.app/Contents/MacOS/claude` or `claude.real` under Desktop's own directory, `~/Library/Application Support/Claude/claude-code` (compared with symlinks resolved), is `desktop`, keyed `<version>-<hash>`; the same shape anywhere else is not, since housekeeping keeps a backup only while its version directory is under Desktop's directory. `claude-code-fixed/<a or b>/claude.app/…` beside it, the copy Desktop runs a new version from until the shim is installed, is `desktop` too and leads to the version directory with the same `Info.plist`; when two version directories share it (two builds of one version), the one whose program or backup is the same. A single match is taken without comparing the program. When none matches, the surface is still `desktop` (a report saying `other` would make the mod pass the session through), `key` is empty, the action is `none`, and `error` says the copy's version directory is not there and nothing can be installed. `$HOME/.claude/remote/ccd-cli/<name>` or `<name>.real` is `ssh`, comparing directories with symlinks resolved; anything else is `other`, reported as `none` and done. Terminal, background sessions and VS Code end here, as would any other CLI that is not Desktop's. The reports of real terminal and `-p` sessions say 11 to 14 ms for the whole hook, and the one VS Code session's says 55 ms.
4. **Decide.** An SSH host stops with `none`: it is set up by hand. For Desktop, the first rule that applies:
   1. `uninstall` exists: restore this version directory if it holds a shim, ours or an earlier tool's; once no version directory on the machine holds one, delete `uninstall`. This comes first, before `off` (an opt-out agrees with everything passing through) and before the next rules, which every session of a working install would otherwise stop at.
   2. `off` exists: `off`. The hook installs and upgrades nothing.
   3. The marker is `unknown-protocol` or `newer-schema`, or the `schema` file is not one this build reads: `none`, with the reason in `error`. A newer shim is never replaced by an older hook.
   4. The marker is `ours` and its build is this build: `none`.
   5. The version directory holds an installed shim of ours (below) and the marker is not `ours`: this CLI started before the install, which Desktop's prewarmed spare does: `spare`.
   6. The version directory holds our shim and the marker is `ours`, with another build. If the build on disk is already this one, this CLI started before an upgrade: `none`. Versions are compared before the `+`, and only a strictly older one is replaced automatically. A newer one: `none`, with `error` saying it is left alone. The same version from another commit: `none`, with `error` saying `souffleur install` replaces it by hand, so two plugin copies of one version cannot replace each other's shim at every session. Without `consent`, `none`, with `error` "installed build X, not upgraded: Desktop is not opted in". Otherwise upgrade, unless back-off says stop.
   7. No `consent`: `no-consent`.
   8. Install, unless back-off or the give-up rule says stop. This covers a clean directory, an earlier tool's install (adopted), and a directory whose original Desktop put back under a stale record (recovered).

   Install and upgrade take the version directory's lock, and may wait for another session that holds it. The hook hands the installer the build it saw installed before it waited (or "none" when there was no shim). Once the installer has the lock it reads the directory again, and when what is installed no longer matches, another run changed it in the meantime: the installer does nothing, the action is `none`, `installs.jsonl` gets no line, and the shim stays as the other run left it. Without this, a session of an older build that waited for the lock would put its shim back over a newer one. A manual `souffleur install` passes no such expectation and works as before.
5. **Back-off.** A failed install or upgrade is recorded in `state/heal/<key>.json`: the step, the count of failures in a row, the CLI file's size, the souffleur build that failed, and the time. After three failures in a row at the same step, with the CLI file the same size and the same souffleur build, the hook stops trying (`gave-up`, the step and the file to delete in `error`) until the file's size changes, a different souffleur build runs, `/souffleur desktop on` runs again, or the heal file is deleted. A different build starts its own count, because the usual remedy for a shim that fails its own preflight is a fixed shim; a heal file with no build recorded counts as another build. A success resets the count; a busy lock does not count. Without this, a lasting cause (a re-signed copy that fails the preflight, a full disk) would cost seconds and a re-sign of Desktop's bundle at every session.
6. **Give-up rule.** Each successful fresh install of a version directory is timestamped (the newest two are kept). A third fresh install needed within 7 days of the first of those two means something keeps undoing it, Desktop putting its files back for example: the hook stops reinstalling and reports `gave-up`, and `error` names `state/heal/<key>.json` as the file to delete to try again. Adopting an earlier tool's install is not a fresh install, so the rule does not stop it. `/souffleur desktop on` and an uninstall clear the state.
7. **Report** to `state/sessions/<session id>.json`, written in one rename. Before an install, upgrade or uninstall starts, the hook writes the report with action `installing` and that operation (`install`, `upgrade` or `uninstall`) as the step, so a hook killed anyway still leaves a report saying where it was.
8. **Housekeeping**, after the final report: keep 200 session reports and 200 compose records, the current session's, however old, and the newest 199 others (the mod cannot delete files before Claude Code 2.1.345); and, in Desktop sessions only, delete backups whose version directory Desktop has removed (below).

**When it fires.** Measured with a real Desktop CLI and `--await-claim`: after `initialize` alone the hook did not fire in 3 seconds; after `claim_session` it fired at once with `source=startup`. So after a Desktop update, the first session opened is the one whose hook installs the shim, and only that session (and a spare already started) runs without it.

**The report.**

```json
{
  "v": 1,
  "at": "2026-12-14T05:00:00Z",
  "build": "0.1.0+3c91ecc",
  "source": "startup",
  "surface": "desktop",
  "cli": "/Users/you/Library/Application Support/Claude/claude-code/2.1.345/e2e7c90ab5e3/claude.app/Contents/MacOS/claude.real",
  "key": "2.1.345-e2e7c90ab5e3",
  "marker": { "present": true, "state": "ours", "valid": true, "v": 1, "schema": 1, "pid": 4242,
              "build": "0.1.0+3c91ecc", "mode": "rewrite", "why": "ok", "sameDir": true },
  "action": "none",
  "step": "",
  "error": "",
  "ms": 12
}
```

1. `surface`: `desktop`, `ssh`, `other`, or empty when the hook failed before it could classify the CLI.
2. `cli`: the executable path the walk found; `key`: the version directory's key (empty for one of Desktop's fixed-path copies whose version directory is not found).
3. `marker`: `present`; `state`, one of the five above (empty when the hook failed before it found the CLI); `valid`, true only for `ours`; `v`, `schema`, `pid`, `build`, `mode`, `why` as the marker gave them (zero values without a marker); `sameDir`, whether its `dir` is the hash of the hook's own config directory, left out when the marker has no `dir`.
4. `action`: `none`, `off` (Desktop sessions only), `no-consent`, `spare`, `installing` (provisional: the hook was stopped mid-install, mid-upgrade or mid-uninstall, which `step` names), `installed`, `upgraded`, `uninstalled`, `busy` (another process held the lock), `gave-up`, `failed`.
5. `step`: where a failure happened, the hook's own stage or the installer's step.
6. `error`: may be set with any action, and may hold several lines: the decision's own message first, then notes such as a config directory mismatch; for a failure, the tail of the installer's output after `--- output ---`. Readers show it whenever it is not empty, prefixed with `step` when that is set (except on `installing`, whose step is the operation), say "failed at" only for `failed`, and check `failed` before `surface`.
7. `ms`: how long the hook took.

## 7. The process chain and the disclaimer layer

```
Claude.app                                             Desktop
└─ Contents/Helpers/disclaimer --pgroup -- <cli> …     starts the CLI as its own responsible process
   └─ …/claude.app/Contents/MacOS/claude.real          the pid Desktop started: the shim ran here, then exec'd Desktop's CLI
      ├─ …/claude.app/Contents/MacOS/claude            the filter (souffleur, SOUFFLEUR_FILTER=1): Desktop's stdin in, the CLI's stdin out
      └─ /bin/sh -c 'sh "…/launch.sh"'                  the SessionStart hook
         └─ sh launch.sh
            └─ …/<build>/souffleur hook                walks up past the shells, stops at claude.real
```

Desktop does not start its CLI directly. Every Desktop CLI process seen in testing was a child of `Contents/Helpers/disclaimer --pgroup --`, which disclaims responsibility: macOS privacy checks then treat the CLI as its own responsible process rather than attributing it to Claude.app.

That raised the question the hook depends on. Desktop's version directory is app files, and changing app files needs the App Management permission; would a process that macOS does not attribute to Claude.app be allowed to write there? Tested on Desktop 19.9903.1 with CLI 2.1.345: a SessionStart command hook found its CLI by walking up the process tree, and created, renamed and deleted files both in `claude.app/Contents/MacOS` and in the version root, on a cold start and after claiming a spare, as a synchronous and as an asynchronous hook. Those CLIs were started by hand from Desktop's bundle; processes inside a real, disclaimer-started Desktop session made the same kind of writes. A launchd job was refused. A terminal is allowed once its app is listed under System Settings › Privacy & Security › App Management, which is what `souffleur install` says when it is refused.

## 8. Installing into the bundle

**Installed** means three things together: `.souffleur.json` beside the bundle can be read, `claude.real` is a regular file, and `claude` is a regular file of at most 50 MB (the shim is a few MB; Desktop's CLI is about 300 MB). Every other combination is named. A shim without its `claude.real` is broken even when nothing else of ours is left: Desktop cannot start it (it exits 127), so `status` and `doctor` flag it, and `souffleur uninstall` takes it.

| State | What is there | What install does | What uninstall does |
| :- | :- | :- | :- |
| clean | no record, no `claude.real`, and no shim-sized `claude` (the original, or nothing yet while Desktop unpacks) | installs | nothing, or removes staged leftovers when there are any |
| installed | record, `claude.real`, shim-sized `claude` | upgrades another build; nothing for this build | restores |
| adopted | `claude.real` and a shim-sized `claude`, no readable record | an earlier tool's install: takes it over; with a verified backup of ours, an install of ours that stopped before its record: recovers it from the backup and installs again | restores |
| put back | a record or `claude.real` beside an original-sized `claude` | Desktop or another tool put the original back: recovers and installs fresh | removes the leftovers |
| broken | a shim-sized `claude` without `claude.real`, record or not; or a record or `claude.real` with no `claude` | fails at `check` and says to run `souffleur uninstall` | restores from the backup when one verifies; without one, says the version needs reinstalling from Desktop |

In `<root>/claude.app/Contents/MacOS/`, where `<root>` is `…/claude-code/<version>/<hash>`, under the version directory's lock:

| Step | What | Why |
| :- | :- | :- |
| `lock` | `flock` on `<root>/.souffleur.lock`, waiting at most 5 seconds or what is left of the hook's deadline; `busy` otherwise | the lock sits beside the record rather than in the config directory, so every process takes the same lock whatever config directory it uses; the holder removes the file as it unlocks |
| `recover` | only when the directory is not clean, or a verified backup of this key exists: remove a stale record, restore the bundle from the verified backup, or remove a leftover `claude.real` | the check below must look at Desktop's bytes, not at what an earlier run or another tool left |
| `check` | the binary to install exists; leftover `*.staged` files are removed; `claude` is a regular Mach-O file over 50 MB; `claude.real` does not exist; `codesign -dv` reports a team identifier | a smaller file is a shim; an ad hoc signature means some tool re-signed it, and backing that up as the original would make uninstall give back the wrong bytes |
| `backup` | keep a backup of this key that verifies against its manifest; otherwise clone `claude.app` into `state/originals/<key>/` (`cp -c`, free on APFS; a plain copy if cloning fails), write `manifest.json` with every path's type, mode, size and sha256, and check the copy against it | uninstall restores byte for byte |
| `entitlements` | `codesign -d --entitlements - --xml claude` | the re-signed CLI needs them |
| `stage-real` | create `<root>/claude.staged/` with `Mkdir` (and only that directory), clone `claude` to `claude.staged/claude.real`, `codesign -f -s - --options runtime --entitlements <file> -i claude.real` | outside the bundle: macOS calls a notarized bundle with files its signature does not list damaged, at the first launch of anything in it; why re-signed, see below. If Desktop has deleted the version directory by now, `Mkdir` fails and the step says the directory is gone; nothing recreates it |
| `stage-shim` | copy this binary to `<root>/claude.staged/claude`, mode 755, sign it the same way | |
| `preflight` | run `claude.staged/claude --version` with a 10 second limit; it must exit 0 and print a version | the staged shim finds `claude.real` beside it and execs it, so this tests both |
| `swap` | move `claude.real`, then `claude`, from `claude.staged/` into the bundle, its first change | a running CLI keeps the inode it started from |
| `seal` | sign `claude.app` the same way and check `codesign -v --deep --strict` | the check some tools use to decide whether a bundle is intact |
| `record` | write `<root>/.souffleur.json`, append to `state/installs.jsonl` | outside the bundle, so the seal is untouched; it disappears with the version directory |

External tools run with absolute paths (`/usr/bin/codesign`, `/bin/cp`) and a 2 minute limit, cut to the hook's deadline when the hook runs them. Each step's line in the output carries its duration, which shows where the budget goes. A fresh install run by hand (`souffleur install`, build 0.1.0+1bafa1c) in a sandbox home, over a copy of Desktop's folders holding Desktop's original CLI 2.1.345, took 6.6 seconds in all. On the real Desktop the hook has adopted an earlier tool's shim and upgraded it, and a manual `souffleur install` that upgraded the shim to 0.1.0+4ca51c9 took 2.3 seconds. The hook has not made a fresh install there: that waits for the next CLI update.

**Why the real CLI is re-signed ad hoc.** Desktop's CLI arrives signed by Anthropic as the main executable of `claude.app`. A bundle's main executable signature also covers the bundle as it was signed: its `Info.plist` and its sealed resources. Installing the shim changes the bundle (a new main executable, a new file beside it), so that signature no longer describes where the file sits. In testing, an Anthropic-signed CLI started outside its bundle, or as the main executable of a copied bundle, was killed at launch (SIGKILL, exit 137, 0.02 seconds in), and the copied bundle drew a Gatekeeper warning. Those copies came from a directory that had already been modified, so the test does not settle what an untouched copy would do; the layout that has been verified to run is the one here. The copy is signed again ad hoc, which needs no certificate; with the hardened runtime and the original's entitlements, because the CLI's runtime needs them and a re-signed CLI without them is killed by the hardened runtime. An unsigned original is an error rather than signed with an empty set. The shim and the bundle are signed the same way.

**`.souffleur.json`:**

```json
{ "v": 1, "build": "0.1.0+3c91ecc", "layout": "resign", "installedAt": "2026-12-14T05:00:00Z",
  "original": { "sha256": "…" }, "backup": "/Users/you/.claude/souffleur/state/originals/2.1.345-e2e7c90ab5e3" }
```

`layout` is `resign`, `resign-adopted` (an earlier tool's install, no byte-for-byte backup) or `rename` (an SSH host). `backup` is the absolute path of the backup, so a later run finds it whatever config directory it uses.

**Upgrade** replaces only the shim: `check` (that `claude.real` is there), `entitlements` (read from `claude.real`), `stage-shim`, `preflight`, `swap`, `seal`, `record`. If it fails before the swap, the staged files are removed and the installed shim stays (when the failure is that Desktop has deleted the version directory, there is nothing to undo, and the output says so). After the swap the previous shim is gone, so the known good state left is the original CLI: it is restored from the backup (or moved back), the record and the backup go, and the next Desktop session installs again.

**Adoption.** `claude.real` and a shim-sized `claude` without `.souffleur.json`, and no verified backup of ours: an earlier tool with the same layout. Install upgrades its shim, records `layout: "resign-adopted"`, and prints a warning that the earlier tool's configuration is not read by souffleur (copy over what you still want). With no byte-for-byte backup, uninstall moves `claude.real` back to `claude`, re-signs the bundle with the CLI's entitlements, and says the result works the same but is not byte-identical to Desktop's download.

**Rollback.** Any failure from `backup` on restores the bundle from the backup the way uninstall does, removes staged files and the record, names the failing step in the error, and then deletes the backup; a failure at `recover` or `check` has changed nothing that needs undoing. When the restore itself fails, the backup stays and the error says where, for `souffleur uninstall` to finish the job.

**Uninstall** picks the way back:

1. With a backup that verifies against its manifest (the one `.souffleur.json` names, else `state/originals/<key>/`): every path whose type, content or mode differs is cloned back under a temporary name and renamed into place, paths the manifest does not list (`claude.real`, any `*.staged` file inside the bundle) are removed, and the bundle is checked against the manifest.
2. Without one, or with one that does not verify, and `claude.real` there: move `claude.real` back to `claude`, read its entitlements and re-seal the bundle; say so, and that the result is not byte-identical. "Already moved back" is accepted only when `claude` is original-sized.
3. Neither works: the error names the backup directory to delete and says the version needs reinstalling from Desktop.
4. A put-back directory without a verified backup: remove `claude.real` and staged files, and re-seal the bundle only if it no longer verifies, so a bundle Desktop restored keeps its own signature.

Ways 1, 2 and 4 also remove what an interrupted install or upgrade can leave outside the manifest: `claude.staged/` beside the bundle, `*.staged` files, a staged record. A directory whose CLI is clean and that holds only such leftovers counts as something of ours: `souffleur uninstall` without a path takes it, removes them and reports `nothing installed`.

Then `.souffleur.json` and `state/heal/<key>.json` are removed, and the backup last, after the check, so an interrupted uninstall can always start over from it. A running session keeps the inode it started with, so removing `claude.real` does not disturb it.

**Restoring never recreates a version directory.** Every restore (uninstall, rollback, recover) first checks that `<root>` still exists and makes missing directories inside the bundle with `Mkdir`, not `MkdirAll`. Desktop may delete an old version directory at any moment, and recreating it would leave an untracked 300 MB copy. Staging follows the same rule: only `claude.staged/` is created, with `Mkdir`, so a version directory that is gone fails the step instead of being rebuilt. A rollback that finds the directory gone leaves the backup for pruning.

**Backups.** `state/originals/<key>/` holds `claude.app` and `manifest.json` (`v`, `key`, `app`, `takenAt`, and one entry per path: `path`, `type`, `mode`, `size`, `sha256`, `link`). A backup is built under `<key>.partial/` and renamed when complete, so an interrupted run never leaves something that looks finished. Its lifetime:

1. **Kept.** A backup of the same key that verifies is Desktop's original. A fresh install reuses it, and restores the bundle from it first when the two differ; it is never deleted to make room for a different bundle. One that does not verify is replaced.
2. **Restored** by uninstall, by a rollback and by `recover`.
3. **Deleted** after a successful uninstall, and after a rollback that restored from it.
4. **Pruned** by the hook, in Desktop sessions only: `state/originals/<key>/` and `<key>.partial/` stay while a `<version>/<hash>` directory under Desktop's `claude-code` directory has that key (with a CLI in it or not) or a record names that path, and go otherwise. Prune decides by key, so a moved home directory does not make a live version look gone. Any doubt keeps every backup: Desktop's directory missing or unreadable, or one of its version directories unreadable. Each backup holds a clone of a 300 MB CLI, which owns its disk blocks alone once Desktop deletes the original.

**Linux, an SSH host.** Desktop keeps one file per version in `~/.claude/remote/ccd-cli/` on the host, for example `2.1.345-d76275ff5422`. For a file `F`, under the lock `F.souffleur.lock`: check that `F` is an ELF or Mach-O file over 50 MB; copy it to `F.real.staged` with its mode, check the copy's sha256, rename to `F.real`; copy this binary to `F.staged` with mode 755; preflight it (through a temporary hard link `F.staged.real`, since a shim named `F.staged` looks for that); rename it to `F`. The record is `F.souffleur.json`, with layout `rename`. `F.real` is byte-identical to the original, so uninstall renames it back and checks the sha256 (step `verify`). No signing is involved, and there is no backup directory. When `F` is original-sized again (Desktop uploaded it anew), install removes the leftover `F.real` and record first.

## 9. Compatibility

1. The config `schema` only grows. A breaking change bumps the marker protocol `v`, and when `v` changes, `marker.State` accepts the previous `v` as well for one release: a change applies from the next session on, so there is always one session where a new hook (and the mod reading its report) meets an old shim.
2. A section layout the mod has not seen is still swapped, with a warning.
3. A new file in `originals/` is the earliest sign that the protocol between Desktop and its CLI moved.
