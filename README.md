# souffleur

![souffleur: swap Claude Code's system prompt for your own, in the terminal, VS Code and Desktop](docs/images/cover.png)

Replace the main body of Claude Code's system prompt with your own text, in the terminal, background sessions, VS Code and the Desktop app. MIT.

[中文版 →](README.zh.md)

Two parts, one plugin:

1. **A mod** for the body. It hooks `prompt.compose`, the point where Claude Code assembles its own sections, and puts your `prompt.md` in place of the main body, the sections that say how to work. Everything else Claude Code composes stays (memory, environment, and session mechanics such as background jobs and focus view), so the session still knows its working directory, the date, the model and your memory files. Sections other plugins add stay too. The mod also puts an optional `websearch.md` in front of the query of every built-in WebSearch call.
2. **A shim** for the Desktop app. Desktop appends a block of its own (over 20,000 characters in the versions tested) after the mod has run, by sending it on the CLI's stdin. The shim stands where Desktop's CLI was: it starts a small filter that rewrites that stdin line by line, swapping the block for your `append.md`, and then execs the real CLI, which keeps the process Desktop started. A SessionStart hook installs it, once you opt in.

| Surface | Mechanism | Checked |
| :- | :- | :- |
| Desktop Code tab (macOS) | mod + shim | real session |
| Desktop SSH session (Linux host) | shim installed on the host by hand (`souffleur install`); mod from the plugin installed on the host | real session (one, to a Linux virtual machine) |
| Subagents in Desktop | shim sets `appendSubagentSystemPrompt` | real session; the field is undocumented, so this is experimental |
| WebSearch's small model | mod puts `websearch.md` before the query, in every session | stand-in API |
| Interactive CLI in a terminal | mod | real session |
| Background sessions (`--bg`, agent view) | mod | real session |
| VS Code extension | mod (the extension's own appended block stays) | real session |
| JetBrains | mod (the plugin runs the CLI in the IDE's terminal) | untested (never run in a real IDE) |
| `-p`, Agent SDK | their own `--system-prompt` and `system_prompt`; the body is left alone (`websearch.md` still applies) | `-p` real session; the Agent SDK with this plugin loaded untested |

`real session` means a real session's transcript showed the result: the replaced text in the `prompt_snapshot` (for `-p`, the prompt left alone). `stand-in API` means the real CLI ran against a local fake API in place of the model, which shows what the request carried and nothing about a model's answer; the WebSearch prefix was checked this way, and no real search model has been tried. `untested` means it has not been run in the real client. [docs/versions.md](docs/versions.md) gives the build each check used, the paths run only against a stand-in API (a prewarmed CLI being claimed, `off` and `schema` changed mid-session, the CLI killed with SIGKILL), and what is still open: a fresh install by the hook on a real Desktop, and a rerun of the terminal, background, VS Code, SSH and subagent checks on the current build.

Out of reach:

1. Cloud sessions: claude.ai/code, the mobile app, Cowork (Pro, Max and Ultra plans have run new Cowork tasks only in the cloud since 2026-10-06), cloud scheduled tasks, Claude Tag.
2. Blocks the server adds after the request leaves your machine.
3. The billing header and the identity line at the top. Left alone on purpose: subscription logins rely on them.
4. The built-in subagents' own prompts, which can be appended to but not replaced.
5. The Linux build of the Desktop app (beta), and SSH remotes that are macOS or Windows machines.
6. Windows.

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
mkdir -p ~/.claude/souffleur && $EDITOR ~/.claude/souffleur/prompt.md
# Desktop (macOS), for its appended block: write ~/.claude/souffleur/append.md too, then in a Code
# session run  /souffleur desktop on  (it changes Desktop's CLI file and signs it again ad hoc)
```

Then start a new session and run `/souffleur status`. On Desktop, open two new sessions after `desktop on` before you look at the result: the first one installs the shim and runs without it.

---

## The problem

What the model receives as a system prompt is built in five layers:

1. **The billing header and the identity line**, `You are Claude Code, Anthropic's official CLI for Claude.` or one of its two SDK variants. Fixed in the CLI.
2. **The engine's sections.** The engine is the part of Claude Code that assembles the system prompt. First the main body, which says how to work: when to confirm before acting, how to write code, how to answer (one section, `lean_body`, in the short layout, which `/souffleur status` shows as `layout lean`; six, `intro` to `tone`, in the full one). Then the session mechanics: the memory rules, the environment (working directory, date, model), and whatever else the session needs, such as background jobs or focus view.
3. **Conditional sections** the CLI adds after them for the tools in play.
4. **A block the host appends.** Desktop's describes its own features: starting new sessions, the task list, the browser, previews, the simulator. The VS Code extension adds one of its own.
5. **What the server adds** once the request arrives.

The official ways in:

1. `--system-prompt` and `--system-prompt-file` replace layer 2 for the CLI and for `-p`; the Agent SDK's `system_prompt` turns into the same flags. Replacing wholesale also drops the memory and environment sections, so you rewrite them by hand.
2. `--agent` (or the `agent` setting) replaces the prompt wholesale, and the session then runs as that agent.
3. A custom output style removes only the software-engineering instructions, and only from the full layout (the short layout has no such section, so a style removes nothing there); the style's own text is sent with every request.

Desktop and VS Code start the CLI themselves, so there is nowhere to pass a flag, and no setting replaces only the body and keeps the rest (the `agent` setting takes everything). Requests for a custom system prompt on Desktop and VS Code ([#60652](https://github.com/anthropics/claude-code/issues/60652), [#91236](https://github.com/anthropics/claude-code/issues/91236)) were closed by a bot as stale after long inactivity, and no maintainer replied.

A mod reaches layer 2 on every surface that loads plugins, unless a guard skips it ([Things that will bite you](#things-that-will-bite-you), item 6). Because `prompt.compose` is an official extension point rather than a patch to the CLI, it also keeps working across CLI updates, for as long as the engine's body sections keep their ids; a body section the engine renames goes out beside your text. It cannot reach layer 4: Desktop's block arrives on stdin as `appendSystemPrompt` and is appended after compose. The only place left to change it is the stream between Desktop and its CLI.

---

## How it works

On Desktop, with the shim installed:

```
Claude.app
└─ Contents/Helpers/disclaimer --pgroup -- …/claude-code/<version>/<hash>/claude.app/Contents/MacOS/claude --input-format stream-json …
   └─ claude.real           the process Desktop started: souffleur ran there as the shim, then exec'd Desktop's CLI (re-signed ad hoc)
      ├─ claude             souffleur again, as the filter: reads Desktop's stdin, rewrites three message types, feeds the CLI through a pipe
      ├─ prompt.compose     the mod swaps the body for prompt.md
      └─ SessionStart       sh launch.sh → souffleur hook: install, upgrade, restore, or nothing
```

1. **The mod** (`plugin/hooks/register.ts`) drops the engine's main body (`lean_body`, or `intro`, `system`, `doing_tasks`, `actions`, `tools` and `tone`) plus any engine section you list in `drop-sections`, and puts `prompt.md` in as one section with `scope: "session"`, after the cache boundary. Every other section stays, the engine's and other plugins' alike. Shared sections (`scope: "shared"`: before the cache boundary, the same in every session) keep their place in front of it, or the engine skips the hook. It swaps only in sessions a person works in. Where the engine reports a surface (a client was attached when the prompt was rendered: terminal, background, VS Code, and most Desktop sessions), it swaps. A Desktop session can report none (one claimed from the prewarmed CLI, or started by another session); it then swaps when the entrypoint is `claude-desktop`, `CLAUDECODE` is not set in the CLI's environment, and this session's hook report does not say the CLI is another program's. Desktop starts its own CLI without `CLAUDECODE`, and Claude Code sets it for the commands a session runs, so a `claude -p` started from a Desktop session's Bash tool passes through. `-p` runs, the Agent SDK and in-process teammates pass through. A `tool.call` hook puts `websearch.md` before each WebSearch query. The mod starts no processes and makes no network requests.
2. **The shim** is the same Go binary, placed at Desktop's CLI path with the real CLI renamed to `claude.real` beside it. For a stream-json session it starts a filter (its own binary again, with `SOUFFLEUR_FILTER=1`) on Desktop's stdin, makes the filter's pipe its own stdin, and execs `claude.real`. The CLI keeps the pid Desktop started, so Desktop's signals reach it directly and its exit status is Desktop's to read. The filter forwards stdin line by line. Only lines that mention one of its field names are parsed, and only `initialize`, `claim_session` and `mcp_set_servers` are rewritten: the appended block becomes `append.md`, with the forked-session and started-by-another-session sections of the original carried over after it. Every other line goes through byte for byte, any failure forwards the line unchanged, and `off` is checked again before each of those messages. It ends when stdin does, or when the CLI is gone. Anything that is not a stream-json session is exec'd straight into the real CLI.
3. **The hook** is a SessionStart command hook. `launch.sh` copies this platform's binary into the plugin's data directory and runs `souffleur hook`, which walks up the process tree past shells to the CLI and classifies it by its path: a CLI in a version directory, or one of Desktop's `claude-code-fixed` copies, which it maps back to the version directory the copy was made from. Outside Desktop it writes a report and stops within tens of milliseconds (11 to 14 ms in real terminal and `-p` sessions, 55 ms in VS Code). In Desktop, once you have run `/souffleur desktop on`, it installs the shim into that version directory, upgrades a shim to a strictly newer version (the same version from another commit it leaves alone and reports; `souffleur install` replaces it by hand), or restores the original after `/souffleur desktop off`. It prints nothing (a SessionStart hook's stdout becomes model context), always exits 0, and stops installing at 25 seconds, so that a slow step rolls back before the 30 second timeout this plugin's `hooks.json` gives the hook (Claude Code's own default for a command hook is 600 seconds). After three failures in a row at one step with the same souffleur build and a CLI file of the same size, or a third fresh install of one version within 7 days, it stops trying and says how to try again; a new build counts from zero.
4. **The marker.** The shim sets `SOUFFLEUR_SHIM` (`v`, `build`, `mode`, `why`, `pid`, `schema`, `dir`) in the real CLI's environment on every path. A `claude` started from a Desktop session's Bash tool inherits it, so it counts only when its `pid` is the CLI's own, which it always is for the CLI the shim exec'd. `dir` is a hash of the config directory the shim reads, so the hook can tell when it reads another one.
5. **Install** takes a lock beside the version directory's record, checks that `claude` is a Mach-O file over 50 MB signed with a team identifier, keeps a verified backup of this version or clones the whole `claude.app` into a new one with a sha256 manifest, reads the entitlements, clones `claude` as `claude.real` into `claude.staged/`, a folder beside the bundle (made with a plain mkdir, so a version directory Desktop has deleted meanwhile is not recreated: the install fails instead), and signs it ad hoc with those entitlements and the hardened runtime, puts the signed shim next to it and runs it with `--version` as a preflight, then moves both into the bundle, re-seals it and verifies it with `codesign -v --deep --strict`. Nothing in the bundle changes before that move, because macOS calls a notarized bundle with extra files in it damaged. A manual install over Anthropic's original CLI 2.1.345, in a copy of Desktop's folders, took 6.6 seconds. Any failure rolls back. Uninstall restores every file from the verified backup and checks it against the manifest; where there is no such backup (a shim adopted from an earlier tool, or a damaged backup) it moves `claude.real` back and signs it again instead.

Why `claude.real` is re-signed: Anthropic's signature seals the CLI as the main executable of the bundle as it was delivered, and installing the shim changes that bundle. An Anthropic-signed CLI started outside its bundle, or as the main executable of a copied one, was killed at launch in testing; the binaries used came from a directory that had been altered, and the test was not repeated on a clean copy. Signing the copy again, ad hoc, with its original entitlements and the hardened runtime is the layout verified to run.

Desktop starts each CLI through `Contents/Helpers/disclaimer`, so macOS treats the CLI as its own responsible process rather than Claude.app. In testing, a SessionStart hook and processes inside a disclaimer-started session could still create, rename and delete files in Desktop's version directory; a launchd job could not, and a terminal can once it has the App Management permission.

The hook runs a native binary as you at the start of every session. It is built from this repository with the Go standard library only, and the release is built to be reproducible: `scripts/release.sh` builds the plugin zip from a clean worktree of the commit, so no uncommitted file can reach it, and writes its sha256 into `.claude-plugin/marketplace.json`, which Claude Code checks before it installs. On the tag, the release workflow is set up to run the full CI, rebuild the zip and refuse to attach it unless the sha256 matches.

More in [docs/how-it-works.md](docs/how-it-works.md); the contract between the parts is [docs/design.md](docs/design.md).

---

## Install

Claude Code 2.1.332 or later. macOS (arm64, amd64) or Linux (arm64, amd64); the two arm64 builds have been run, on a Mac and in a Linux virtual machine, and the two amd64 builds have only been compiled. Below Claude Code 2.1.345, `/souffleur on` and `/souffleur desktop on|off` cannot delete the files they need to delete, and print the `rm` command to type instead ([Things that will bite you](#things-that-will-bite-you), item 10).

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
```

This covers the terminal, background sessions, VS Code and the Desktop Code tab, which all read the same plugins. JetBrains runs the CLI in the IDE's terminal and should behave as a terminal session, but it is untested. Put your text in place (below), then start a new session.

For Desktop's appended block, write `append.md` first (see Configure; with no `append.md`, Desktop's block is left as it is), then run this once in a Desktop Code session:

```
/souffleur desktop on
```

This changes Desktop's own CLI file: the shim takes its place and Desktop's CLI is signed again ad hoc ([How it works](#how-it-works), item 5). The command only creates `consent`; the next Desktop session's hook does the install, into the version directory that session's CLI comes from. That session itself, and sometimes the one after it, still run without the shim, so open two new sessions before you look at the result (see [Things that will bite you](#things-that-will-bite-you), items 1 and 2).

On a Linux host that Desktop reaches over SSH, Desktop may leave plugin hooks out, so the hook there only reports. Install by hand on the host, once per Desktop version (see [docs/surfaces.md](docs/surfaces.md#desktop-ssh-session-linux-host)):

```
souffleur install
```

To remove it, in this order:

1. `/souffleur desktop off` in a Desktop session. It removes `consent`, which would otherwise put the shim back at the next Desktop session.
2. Open a new Desktop session. Its hook restores the CLI of the Desktop version it runs from. Desktop starts only its current version, so a shim in an older version directory stays; `souffleur uninstall` clears those (find the binary as in [docs/verify.md](docs/verify.md#from-a-terminal); the terminal needs the App Management permission).
3. `claude plugin uninstall souffleur@souffleur`. `~/.claude/souffleur` stays behind.

The order matters: see [Things that will bite you](#things-that-will-bite-you), item 7.

From a terminal, the binary takes `install [path]`, `uninstall [path]`, `status`, `doctor`, `version` and `help`; [docs/verify.md](docs/verify.md#from-a-terminal) shows where it is.

From a checkout: `sh scripts/build.sh` (Go 1.27.5, the version in `scripts/go-version`) puts the four binaries and `BUILD` in `plugin/dist/`, and `claude --plugin-dir ./plugin` loads the plugin for one session.

## Configure

Everything lives in one directory: `$SOUFFLEUR_DIR` when it holds an absolute path (a leading `~/` is expanded against your home directory; any other relative value is ignored), else `~/.claude/souffleur`. Nothing is kept in the plugin's own directory, which moves on every update.

Desktop's shim sees `SOUFFLEUR_DIR` only if it is in the environment Desktop itself starts with (on macOS, `launchctl setenv`, then reopen Desktop). Set only in Claude Code's settings, it reaches the mod and the hook but not the shim, and the two sides read different directories; `/souffleur status` says so when it happens. Leaving it unset avoids the question.

In a session, `/souffleur` takes `status` (the default), `on`, `off`, `desktop on`, `desktop off` and `help`.

| File | Read by | Effect |
| :- | :- | :- |
| `prompt.md` | mod | The new body. Missing, unreadable or only whitespace: Claude Code's own prompt goes out unchanged. |
| `drop-sections` | mod | Optional. Engine section ids to leave out as well as the body, one per line, `#` starts a comment. A line must equal an id exactly: the engine's ids have no colon, and a section whose id has one belongs to another plugin and is never dropped. |
| `websearch.md` | mod | Optional. When it holds text, the text, trimmed and followed by a blank line, goes before the query of every built-in WebSearch call, in every session, `-p`, the Agent SDK and subagents included, though their prompts are otherwise left alone (a WebSearch inside a subagent has not been tried). WebSearch hands its query to a small model that searches and writes the summary, and the query is the only part of that model's prompt a mod can reach; the model's own system prompt stays. The file has no length limit of its own, but WebSearch's results are capped at 100,000 characters, so keep it short. Read at every call, so an edit applies at once. Missing, only whitespace, unreadable, or `off` present: the query is left as it is; so is a blank query, and one that already starts with the text. MCP search tools are not affected. What comes back to the model is under [What still reaches the model](#what-still-reaches-the-model), item 6. |
| `append.md` | shim | Replaces Desktop's appended block. Text: replace. Only whitespace: remove the block, except the session-specific sections, which are still carried over. Missing: leave Desktop's block as it is. |
| `subagent-append.md` | shim | Experimental. When non-blank, set as `appendSubagentSystemPrompt`, and `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1` is set for the CLI unless Desktop set it. |
| `drop-servers` | shim | Experimental. One MCP server name per line, `#` starts a comment; removed from the server lists Desktop hands the CLI. Names compare lowercased, with every character that is not a letter, a combining mark or a number (in any script) read as `_`. |
| `off` | all | While it exists everything passes through: the mod sends Claude Code's own prompt and leaves WebSearch queries as they are, the shim forwards every line unchanged (checked again for every message, so an already running CLI obeys it too), and the hook installs and upgrades nothing, though it still restores after `/souffleur desktop off`. `/souffleur off` creates it, `/souffleur on` removes it. |
| `consent` | hook | Created by `/souffleur desktop on`. The hook installs into Desktop only when it exists. |
| `uninstall` | hook | Created by `/souffleur desktop off`, which also removes `consent`. Each Desktop version's next session restores its CLI, even while `off` exists; the file goes once none is left. |
| `schema` | shim, hook | One integer, `1`. Missing or blank means `1`. A larger number, or text that is not one integer, makes the shim pass through and the hook install and upgrade nothing. |

Each file is read only if it is a regular file of at most 4 MiB, and a leading UTF-8 BOM is stripped from what is read. Anything else (a FIFO, a directory, a larger file) is not read, so a stray file can never hang a session: the shim treats it as missing, and the mod counts it as unreadable and says so in `/souffleur status`. Write the files in UTF-8: the shim treats an `append.md` that is not valid UTF-8 as missing.

souffleur writes `state/` (session reports and compose records, 200 of each, the current session's and the newest 199 others; `installs.jsonl`, one line per install, upgrade, uninstall or failure; `heal/`, the hook's back-off state per Desktop version; `originals/<version>-<hash>/`, the byte-for-byte backups of Desktop's bundle, one per version directory), `log/shim.log` and `log/shim.jsonl` (rotated past 1 MiB) and `originals/` (what Desktop sent, newest 50 kept). The install lock is not here: it sits beside each version directory. [examples/](examples/) has a neutral `prompt.md` and `append.md` to start from.

To start from Desktop's own block: with the shim installed and no `append.md`, every session saves what Desktop sent to `originals/latest.md`. Copy it to `append.md` and edit. Without the parts on new sessions, the task list, the browser, previews and the simulator, those tools stay but the model no longer knows how they are meant to be used.

To leave out more than the body, list engine section ids in `drop-sections`. Each session's compose record, `state/compose/<session id>.json`, lists the ids that session composed under `sections`; [docs/how-it-works.md](docs/how-it-works.md#3-the-body-the-mod) has every id the mod knows.

## Verify

```
/souffleur status
```

It shows, for this session: whether `prompt.md` was swapped in and in which layout, or why not, and which other sections were dropped or sent along; what the hook decided, with its error whenever there is one; whether this CLI runs through the shim, which build, and in which mode; the length of `websearch.md` when there is one; and the newest lines of the shim log. If the command runs but the `Prompt` line says `prompt.compose` never ran, a guard such as `sec-default@builtin` is skipping the mod ([Things that will bite you](#things-that-will-bite-you), item 6).

The `Prompt` line reports the most recent compose, which is not always what the thread sends. A thread keeps the system prompt it recorded at its first request until its next compaction, so after you change `off`, `prompt.md` or `drop-sections` in the middle of a session, status can say one thing while the thread still sends the other; when two composes in one process disagree, status adds a line saying so. The transcript, below, shows what actually went out.

The first `prompt_snapshot` attachment in `~/.claude/projects/<project folder>/<session id>.jsonl` (the project folder is the working directory with `/` and `.` turned into `-`) lists the system prompt in blocks, without the identity line and the server's additions. On the wire, Desktop's appended text is joined to the end of the last system block; only the snapshot shows it as a block of its own.

```
jq -rn 'first(inputs | select(.type == "attachment" and .attachment.type == "prompt_snapshot"))
        | .attachment.systemPrompt | to_entries[] | "\(.key)  \(.value | length)  \(.value[0:60] | gsub("\n"; " "))"' \
  ~/.claude/projects/<project folder>/<session id>.jsonl
```

Your `prompt.md` should come first, unless a shared section (one that is the same in every session, from Claude Code or another plugin) goes ahead of it; in Desktop, the last block should be your `append.md`. For `websearch.md`, run a search and read the start of its result in the transcript: it begins `Web search results for query: "`, and your text opens that query. Do not ask the model what its system prompt says: it answers from what it expects as readily as from what it has.

More in [docs/verify.md](docs/verify.md); when something is off, [docs/troubleshooting.md](docs/troubleshooting.md).

---

## What still reaches the model

souffleur replaces the body and Desktop's appended block, and puts `websearch.md`, when you write one, before each WebSearch query. The rest of the request is untouched:

1. **The billing header and the identity line.** Kept on purpose: with a subscription login, the server uses them to recognise a request from Claude Code. Changing them risks refused requests, or being treated as a third-party tool running on a subscription. They say what program this is, not how to work.
2. **The engine's other sections**: the memory rules, the environment, and the session mechanics a session needs (background jobs, focus view, the message tool and others), kept so the session still works. `drop-sections` leaves out the ones you list.
3. **Sections other plugins add** in `prompt.compose`. `/souffleur status` lists them, and warns when one looks like a second prompt body from another mod.
4. **Sections added after compose**: notes for the tools in play, and the host's appended block: the VS Code extension's, and Desktop's unless the shim replaces it.
5. **CLAUDE.md files and the memory index**, in the first message.
6. **Tool definitions**, with the descriptions Claude Code and your MCP servers wrote, and tool results. A WebSearch result opens with the query as it was sent, so the main model reads your `websearch.md` there; the permission prompt for the search shows it too, and any other PreToolUse hook sees the query with it already in place.
7. **MCP server instructions**, the skills list, deferred tool names and environment notes, in the next message.
8. **System reminders** inside the conversation, and the text of the output style in use, which is sent with every request.
9. **Blocks the server adds**, whose text you cannot change. One of them, a section of safety rules, is triggered when Desktop's built-in browser, computer-use or simulator tools are in the tool list; listing those servers in `drop-servers` keeps it out.

The text of three things souffleur leaves alone, as they were in December 2026, is in [docs/prompts/](docs/prompts/): the server's safety block (its first section is the "Instruction source boundary"), the built-in subagents' own prompts, and the request WebSearch sends to its search model.

---

## Things that will bite you

1. **Desktop updates leave one session without the shim.** Each CLI update is a new version directory. The SessionStart hook fires when a session claims a CLI, not when Desktop prewarms one, so the first session opened from a new version runs without the shim, and its hook installs it. Its report says `installed`. That session already has your body; the appended block follows from the next one on.
2. **The prewarmed spare.** Desktop keeps one CLI started ahead of time. If it started before the install finished, the session that claims it runs without the shim too and its report says `spare`; the next one runs through it, as long as Desktop falls back as item 3 describes. Quitting and reopening Desktop replaces the spare.
3. **Desktop's fixed-path copies.** Desktop 19.9903.1 first tries to start a session from a copy of its CLI in `claude-code-fixed/a` or `b`, beside `claude-code`. Once the shim is installed, the copy Desktop makes of it fails Desktop's signature check, and Desktop starts the CLI from the version directory instead (Desktop's `main.log` says "Starting it from the install"). The shim takes effect through that fallback. If Desktop changes it, every session reports `spare` and none runs through the shim. The hook installs into the version directory the copy was made from.
4. **`--args-from-env`.** Desktop can pass the CLI's arguments in `CLAUDE_CODE_ARGS_FROM_ENV` instead of argv; in 19.9903.1 only a server-side flag keeps that off. The shim reads both. If Desktop ever starts its CLI in a third way, the shim passes everything through, and `/souffleur status` warns that it did not recognise the start.
5. **Changes apply to new sessions only.** A session keeps the system prompt it recorded at its first request, so an edit to `prompt.md`, `drop-sections` or `off` reaches an open session only after its next compaction. `append.md`, `subagent-append.md` and `drop-servers` are read for every message Desktop sends, which in practice means the next Desktop session; but the variable that lets the CLI use `subagent-append.md` is set when a CLI process starts, so a newly created file applies from the next new process. `off` is also checked again for every message the shim sees, so it reaches a CLI that is already running too. `websearch.md` is read at every WebSearch call, and an edit applies at once, in open sessions as well.
6. **Guards.** With a Team or Enterprise `/login`, or with managed settings or `managed-mcp.json` on the machine, the built-in guard `sec-default@builtin` skips user mods' `prompt.compose`. The body cannot be swapped; the shim, which the command hook installs, still works. `--safe-mode`, `--bare`, `disableAllHooks` and folders you have not trusted keep the mod from loading; `disableAllHooks` stops the SessionStart hook as well.
7. **Uninstalling the plugin leaves the shim.** It lives in Desktop's version directory, not in the plugin, and `claude plugin uninstall` deletes the plugin's data directory, where the binary is. So `/souffleur desktop off` and a new Desktop session come first. `souffleur uninstall` alone does not end it: `consent` still exists, and the next Desktop session installs the shim again. If the plugin is already gone, take the binary for your machine from the release zip's `dist/`, rename it `souffleur` (under any other name it acts as a shim) and run `souffleur uninstall`, or `touch ~/.claude/souffleur/off` to make the shim pass everything through.
8. **`SOUFFLEUR_DIR` in Claude Code's settings does not reach the shim.** Desktop starts the shim with Desktop's own environment. Put the variable where Desktop starts, or nowhere; `/souffleur status` says when the shim reads another directory than the session.
9. **The hook stops healing a version that keeps getting undone.** If something puts Desktop's files back again and again, the third fresh install of one version within 7 days is not attempted, and the report says `gave-up`. Three failures in a row at the same step, with the same souffleur build and a CLI file of the same size, stop it as well; a new build counts again from zero. `/souffleur desktop on` lets it try again.
10. **`$.fs.remove` needs Claude Code 2.1.345.** On older versions `/souffleur on` and `/souffleur desktop on|off` cannot delete the file they need to delete; they print the `rm` command to run instead.
11. **SSH hosts by hand.** Run `souffleur install` on the host after each Desktop update there. In the one reconnect tested, Desktop checked only that the CLI file exists, so reconnecting did not undo it. In the checks the SessionStart hook did run on the remote host, but there it only reports and never installs, so the manual step stays.
12. **App Management.** `souffleur install` and `uninstall` from a terminal need the terminal app allowed under System Settings › Privacy & Security › App Management. Sessions started by Desktop could write there in testing.
13. **The re-signed CLI** carries a different signature, and macOS keys its permissions to a program's signature, so it may ask again for access to protected folders such as Desktop and Documents.
14. **Desktop's block changes.** Your `append.md` does not follow upstream edits. A new file in `originals/` (named by the sha of what Desktop sent) is the earliest sign; diff `originals/latest.md` against the version you started from.
15. **Windows is not supported.** There is no Windows build, and the hook command needs a POSIX `sh`: under Git Bash `launch.sh` exits quietly, and without Git Bash Claude Code runs hooks in PowerShell.

---

## Tests

```
go test ./...                    # Go 1.27.5, standard library only
claude plugin test plugin        # the mod
sh scripts/test-launch.sh        # launch.sh
sh scripts/test-release.sh       # release.sh
sh scripts/test-manifest.sh      # the shape of hooks.json (needs jq)
```

On macOS 27 arm64, Go 1.27.5 (with `-race`) and Claude Code 2.1.332:

| Suite | Count | What it guards |
| :- | :- | :- |
| `internal/config` | 5 tests | `SOUFFLEUR_DIR` (absolute, `~/`, relative ignored), the reader that never blocks on a FIFO and caps size, the `schema` file, which reads as missing when the reader refuses it |
| `internal/marker` | 1 test | the marker's round trip and its five states |
| `internal/proc` | 6 tests, 11 subtests | `ps` and `/proc` parsing, walking past shells |
| `internal/shim` | 60 tests, 34 subtests | the 79 assertions of the earlier shim's suite in 26 sections; golden frames compared byte for byte with what the earlier shim sent; the role rule, the marker on every path, schema, the subagent gate, which is off by default, logs and the cap on originals; the arguments read from `CLAUDE_CODE_ARGS_FROM_ENV` as from argv; and the topology: the CLI keeps the shim's pid, a SIGKILL leaves no process behind, the filter survives group signals and ends when its CLI does, writing its record first (checked on Linux too), `off` and `schema` are read for every message, config reads never block, logs rotate under one lock across processes, and a shim that waits 500 ms for that lock in vain appends without it rather than hold the session up |
| `internal/hook` | 36 tests, 102 subtests | process chains (terminal, VS Code, Desktop, Desktop's fixed-path copy, SSH, a `claude` started inside Desktop, the prewarmed spare), the marker states and the dir check, every action in design order, upgrades only to a strictly newer version, back-off per souffleur build and the 7-day window, the build the hook saw handed to the install so that a run that waited for the lock leaves a changed target alone, the 25 second deadline and the provisional report, housekeeping; the report it writes against the fixture the mod's tests use; the built binary end to end, with nothing on stdout or stderr and the terminal path under 50 ms on a stand-in process chain (real sessions report 11 to 14 ms in a terminal, 55 ms in VS Code) |
| `internal/install` | 74 tests, 59 subtests | install, upgrade, adoption, uninstall; every step failing in turn after it changed the tree, and the rollback; a kill at any step, recovered; staging and the preflight outside the bundle; Desktop's fixed-path copy matched to its version directory; put-back and broken bundles (a shim without its real CLI, record or not), damaged and kept backups, restores and staging that never recreate a deleted version directory, uninstall removing staged leftovers, pruning, and no target outside Desktop's own directory; locks across processes and deadlines, and a run that waited for the lock; `status` (every marker state and action in words) and `doctor`; E7 |
| mod | 152 tests | the session rule (surfaces, then `CLAUDECODE`, then the hook report), the body and `drop-sections` matched by whole id (a plugin named like an engine section keeps its sections), section order, `websearch.md` (put before the query, and the cases it leaves alone), config reads, records and their pruning, every `/souffleur` subcommand, the status text, from reports shaped as the hook writes them |
| `launch.sh` | 43 checks | silent, exit 0 even when the binary fails, copy and build pruning, clock skew, a concurrent prune, refusal cases |
| `release.sh` | 14 checks | uncommitted and untracked files never reach the zip, refusals, a failed package leaves the tree as it was |
| `hooks.json` | 13 checks | the SessionStart hook under the `"hooks"` wrapper next to `"modules"`, its matcher, command and timeout; the wrapper-less form, which `claude plugin validate` passes and Claude Code then drops, is refused, and so are eleven other wrong forms, a file that is not JSON among them |

182 Go tests in all, 388 with their subtests; one install test is a helper process for the lock test and skips itself when run on its own.

E7 (`TestEndToEndOnARealBundle`) builds a stand-in CLI and signs a bundle with the real `codesign`, hardened runtime and entitlements included. It first requires step 1 to refuse the ad hoc stand-in as an original. Then it installs (the staged CLI and shim are signed and tried outside the bundle), checks the seal and that the CLI still starts through the shim with its entitlements and hardened runtime, upgrades, uninstalls, and requires every file of the version directory to be byte-identical to before. It makes the `record` step fail after the bundle has been re-sealed and requires the rollback to restore the same bytes; leaves the directory half done four ways (killed after the swap, the original put back under the record, `claude.real` moved back and re-signed by another tool, an uninstall killed mid-restore) and requires install and uninstall to bring every byte back; and damages the backup, which uninstall must work around and the next install must replace. On Linux, the rename layout's end-to-end test runs in its place.

CI is configured to run `go vet` and `go test -race` on macOS and Linux, the `launch.sh` and `release.sh` checks, the `hooks.json` check, `claude plugin validate` and `claude plugin test` with Claude Code 2.1.332 from npm, the cross-build and packaging, and shellcheck, and the release workflow to run the same checks on the tagged commit before it rebuilds the zip. CI passes on GitHub's macOS (arm64) and Ubuntu (x86-64) runners, and the release workflow rebuilt v0.1.0's zip on a GitHub macOS runner byte for byte as `scripts/release.sh` had built it locally. The numbers above were counted on the Mac; the Go tests also pass with `-race` in a local Linux arm64 virtual machine. The macOS amd64 binary is cross-compiled and has never been executed.

---

## The name

A souffleur is the prompter of the theatre: the person in the hooded box sunk into the front edge of the stage, script open, who gives an actor the next line in a voice the audience is not meant to hear. A prompt is exactly that, the line given from the box. The shim keeps the same post: it sits between Desktop and the actor, in the one place the lines pass through.

Two things follow from the shape of the thing.

The souffleur never goes on stage. The audience sees the actor and hears the play, and the box stays dark. souffleur changes the lines and leaves the actor as cast: the model, its tools and the identity line it was given stay where they were.

And the prompter does not write the play. The lines come from the script open on the desk; the person in the box only makes sure they arrive, on time and to the right actor. Here the script is `prompt.md` and `append.md`, and you write it.

## Credits

Architecture discussed with Claude Fable 5.2; engineering by Claude Opus 5.5 (Anthropic), pair-programmed with VII-Cae (VII), who set the direction.

## Untested routes

None of these has been tried, and they are not explained further. Test them yourself.

1. A mod can hide a built-in tool from the model in `tool.offer` and register a tool of its own that calls the original through `$.tool.call`.
2. An `http.fetch` hook can rewrite the body of the requests the engine sends to the model.

## License

MIT © 2026 VII-Cae (VII).
