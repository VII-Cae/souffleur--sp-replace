# Surfaces

What souffleur replaces on each surface, and how to check it there. A "check" always ends in the transcript: see [verify.md](verify.md) for the command.

| Surface | Body (`prompt.md`) | Appended block (`append.md`) | Checked |
| :- | :- | :- | :- |
| Desktop Code tab, macOS | mod | shim | real session |
| Desktop SSH session, Linux host | mod on the host | shim on the host, installed by hand | real session (one, to a Linux virtual machine) |
| Desktop subagents | built-in prompts stay | shim, `subagent-append.md` | real session; the field is undocumented, so this is experimental |
| WebSearch in every session | `websearch.md` goes in front of each query (mod) | | stand-in API |
| Terminal | mod | none is appended | real session |
| Background sessions | mod | none | real session |
| VS Code | mod | the extension's block stays | real session |
| JetBrains | mod | none known | untested (never run in a real IDE) |
| `-p`, Agent SDK | their own flags; the mod leaves the body alone | | `-p` real session; the Agent SDK with this plugin loaded untested |
| Cloud: claude.ai/code, mobile, Cowork, cloud scheduled tasks, Claude Tag | out of reach | out of reach | |

`real session` means a real session's transcript showed the result: the replaced text in the `prompt_snapshot` (for `-p`, the prompt left alone). `stand-in API` means the real CLI ran against a local fake API in place of the model, which shows what the request carried and nothing about a model's answer; the WebSearch prefix was checked this way, and no real search model has been tried. `untested` means it has not been run in the real client. [versions.md](versions.md) says which build and which versions each check used.

## Terminal

`claude` in a terminal. The engine, the part of Claude Code that assembles the system prompt, reports the `terminal` surface, so the mod swaps. The hook classifies the CLI as `other` and writes a report without installing anything.

Check: `/souffleur status` says `Prompt: swapped in` and `Hook: ran; this CLI is not the Desktop app's, so there is nothing to install`; there is no `Shim` line, since only a Desktop CLI can run through the shim. The transcript's first `prompt_snapshot` block is your `prompt.md`, unless a shared section goes ahead of it.

A `claude` started from a Desktop session's Bash tool is a terminal session too. It inherits the Desktop session's marker, which the hook classifies as `inherited` because its `pid` is not this CLI's; the report's `marker.state` says so, which is expected. A `claude -p` started there also inherits the entrypoint `claude-desktop`, but `CLAUDECODE` is set in its environment (Claude Code sets it for the commands a session runs), and its hook report says `other` as well, so the mod passes it through as a `-p` run.

## Background sessions

`claude --bg` and sessions started from the agent view. The engine reports a surface, so the mod swaps; the hook reports `other`. Check as for the terminal.

## VS Code

The extension starts its own CLI (`…/.vscode/extensions/anthropic.claude-code-<version>-<platform>/resources/native-binary/claude`) and reads the same plugins. The engine reports a surface, so the mod swaps. The extension adds a block of its own after compose, which stays: the shim covers Desktop only. `/souffleur` works in VS Code (it is not registered as terminal-only).

One VS Code session has been recorded, with `["vscode"]`. Whether a VS Code session can also compose with empty `surfaces`, as some Desktop sessions do, is not known; the mod passes such a session through, because its entrypoint is not `claude-desktop`.

Check: `/souffleur status`, then the transcript: `prompt.md` comes first.

## JetBrains

The plugin runs the CLI in the IDE's terminal, so it should behave as a terminal session. Untested in a real IDE. The JetBrains plugin starts the CLI by setting two environment variables in the IDE's terminal and running `claude`; that start was reproduced in a pseudo-terminal against a stand-in API, and the body was swapped.

## Desktop Code tab, macOS

Two parts:

1. **Body.** Desktop's CLI reads the same plugins. The engine's `surfaces` lists the clients attached when the prompt is rendered, whatever the CLI's version: in the compose records of 21 Desktop sessions on CLI 2.1.345, 14 had `["desktop"]` and 7 had `[]` (a session claimed from the prewarmed CLI, a session started by another session). With `["desktop"]` the mod swaps. Without surfaces, a Desktop session carries the `print` trait like `claude -p` and the SDK, and a `claude -p` started in the session's Bash tool inherits the entrypoint `claude-desktop`, so neither tells the two apart. The mod then looks at `CLAUDECODE` in the CLI's environment: Claude Code sets it for the commands a session runs, and Desktop starts its own CLI without it. When it is set, the process is a claude started inside another session and passes through. When it is not, the mod swaps, unless this session's hook report says `other`; a report that says `desktop` or `ssh`, or no report at all, does not hold the swap back.
2. **Appended block.** After `/souffleur desktop on`, the next Desktop session's hook installs the shim into `~/Library/Application Support/Claude/claude-code/<version>/<hash>/claude.app/Contents/MacOS/`. From then on every new CLI Desktop starts in that version directory runs through it: `append.md` replaces `appendSystemPrompt` in `initialize` and `append_system_prompt` in `claim_session`, keeping the forked-session and started-by-another-session sections of Desktop's original after your text. Without an `append.md`, Desktop's block is left as it is. Desktop 19.9903.1 may start a new version's CLI from its own copy in `claude-code-fixed/<a|b>/` first; the hook then installs into the version directory the copy was made from, matching them by `Info.plist`, and once the shim is there, Desktop's check of a new copy fails and it starts the CLI from the version directory.

Your `append.md` replaces Desktop's description of its own features: starting new sessions, the task list, the browser, previews, the simulator. The tools stay; without the description the model does not know how they are meant to be used. Keep the parts you need. To start from Desktop's text, leave `append.md` missing for one session and copy `originals/latest.md`.

Check:

1. `/souffleur status` says `Prompt: swapped in`, the hook line names `Desktop CLI <version>-<hash>`, and the shim line says `mode rewrite (ok)` with the build the plugin carries, the one on the first line of status.
2. The shim log has a `start filter=<pid>` line, then one like `claim_session.append_system_prompt 27975ch sha=… replaced -> 302ch sha=…` from the filter (302 characters is `examples/append.md`).
3. In the transcript, `prompt.md` comes first and your `append.md` is the last block.

The session that installs the shim, and sometimes the one after it, run without it; see [troubleshooting.md](troubleshooting.md#the-shim-line).

## Desktop SSH session, Linux host

When Desktop connects to a Linux host over SSH, it keeps one CLI file per version in `~/.claude/remote/ccd-cli/` on the host (for example `2.1.345-d76275ff5422`) and sends the appended block through SSH to that CLI's stdin. A shim on the Mac never sees it. The CLI on the host reads the host's `~/.claude`, so the host needs its own copy of everything.

Desktop's documentation says plugin hooks may be left out in SSH sessions, so the hook cannot be relied on to install there; when it does run, it reports `ssh` and does nothing more. In the one SSH session checked it did run on the host. Install by hand on the host. The first time:

```
curl -LO https://github.com/VII-Cae/souffleur--sp-replace/releases/download/v<version>/souffleur-<version>.zip
unzip souffleur-<version>.zip 'dist/*'
mkdir -p ~/.local/bin && install -m 755 dist/souffleur-linux-amd64 ~/.local/bin/souffleur   # aarch64: souffleur-linux-arm64
mkdir -p ~/.claude/souffleur && $EDITOR ~/.claude/souffleur/append.md
~/.local/bin/souffleur install
```

After that, only `souffleur install` again, after each Desktop update. It installs into every file in `~/.claude/remote/ccd-cli/`, so run it once Desktop has connected with the new version. Layout: the original copied to `F.real` byte for byte (its sha256 checked), the shim in its place, `F.souffleur.json` beside it, the lock `F.souffleur.lock` while it runs; no signing. The shim passes everything through while the host has no `~/.claude/souffleur` directory. `souffleur uninstall` renames the original back and checks its sha256. If Desktop has uploaded `F` anew meanwhile, the next `souffleur install` removes the leftover `F.real` and record and installs fresh.

In the one reconnect tested, reconnecting did not undo it: Desktop treated the CLI as cached and checked only that the file exists. A Desktop update brings a new file, which needs `souffleur install` again.

For the body on the host, install the plugin there (the same two commands as on the Mac, with any `claude` on the host or with the CLI file Desktop placed in `~/.claude/remote/ccd-cli/`) and put `prompt.md` in the host's config directory. Done once, in the SSH session checked, this swapped the body, and the hook on the host reported `ssh`. A remote CLI can compose with empty `surfaces`, as the Mac's does in some sessions; the mod then goes by `CLAUDECODE` in the CLI's environment, as on the Mac, and does not need the hook's report, which Desktop may leave out over SSH. Desktop also copies the plugins installed on the Mac to `~/.claude/remote/plugins/` on the host, as its documentation says; whether a copy made that way carries souffleur's mod has not been tested, only a plugin installed on the host by hand.

Check, on the host: `souffleur status` lists each `ssh` target as installed; `~/.claude/souffleur/log/shim.log` has a `replaced` line for the session; the transcript is in the host's `~/.claude/projects/`. In a session there, `/souffleur status` says `Desktop over SSH CLI <name>`, and `the shim is not installed on this host` when this CLI did not start through one.

## Desktop subagents

Experimental. Desktop can send `appendSubagentSystemPrompt` in `initialize`, text the CLI appends to subagents' prompts, and the CLI uses it only when `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT` is set. With a non-blank `subagent-append.md`, the filter sets the field to its text, and the shim sets the variable to `1` for the CLI before it execs it, unless Desktop already set it. The field is not documented, so this may stop working without notice. The built-in subagents' own prompts are not replaced; this text is appended to them.

The variable is fixed when a CLI process starts: a `subagent-append.md` created later applies from the next new CLI process, which, with Desktop's prewarmed spare, can be the session after next.

Check: `shim.log` has `env CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1 added` and `initialize.appendSubagentSystemPrompt set …` (or `… replaced -> …` when Desktop sent one). When the filter ends, its record in `shim.jsonl` has `"gate": "added"` and lists `initialize.appendSubagentSystemPrompt` under `replaced`.

## `drop-servers`

Experimental, Desktop only. Desktop hands its CLI a list of MCP servers that run inside Desktop itself (the built-in browser, computer use, the iOS simulator, and others), by name, in `initialize`, `claim_session` and `mcp_set_servers`. Each name listed in `drop-servers` is removed from all five fields, so the CLI never connects to that server and its tools and instructions stay out of the request. Names compare lowercased with every character that is not a letter, a combining mark or a number read as `_`, so `Claude Browser` matches `claude_browser`. The file is read for every message. The server part of a tool name, `mcp__<server>__<tool>`, is enough to list a server, since names are compared that way. The server-side block of safety rules that comes with Desktop's browser, computer-use and simulator tools appears when those tools are in the request; with their servers dropped it does not.

```
# one name per line; # starts a comment
computer-use
Claude Browser
```

Check: `shim.log` has `… dropped ["…"]` lines.

## `-p` and the Agent SDK

They have official routes, and the mod leaves their body alone: their entrypoints are `sdk-cli`, `sdk-py` and `sdk-ts`, they compose without surfaces, and the mod passes them through. This includes a `claude -p` started from a Desktop session's Bash tool: it inherits the `claude-desktop` entrypoint, but `CLAUDECODE` is set in its environment, which the mod takes for a claude started inside another session (its hook report says `other`, the second signal). A `-p` run was checked in a real session. An Agent SDK session with souffleur's plugin loaded has not been tried; the table below is only how the SDK builds its flags.

`websearch.md` applies here too: it works on the WebSearch tool, not on the prompt, so it goes in front of the queries of a `-p` run, of an Agent SDK session that loads the plugin, and of a subagent.

```
claude -p --system-prompt-file ~/my-prompt.md "…"
```

In the Python Agent SDK (checked with 0.2.177 and CLI 2.1.335, without souffleur loaded), `system_prompt` becomes these flags:

| `system_prompt` | Flag | Effect |
| :- | :- | :- |
| not given | `--system-prompt ""` | an almost empty body |
| a string | `--system-prompt` | replaces the body |
| `{"type": "file", "path": …}` | `--system-prompt-file` | replaces the body from a file |
| `{"type": "preset", "preset": "claude_code", "append": …}` | `--append-system-prompt` | Claude Code's prompt with your text after it |

Replacing the body this way also drops the memory and environment sections. In these modes the CLI picks its identity line itself: `You are a Claude agent, built on Anthropic's Claude Agent SDK.` without an append, `You are Claude Code, Anthropic's official CLI for Claude, running within the Claude Agent SDK.` with one.

## Out of reach

1. Cloud sessions run on Anthropic's machines: claude.ai/code, the mobile app, cloud scheduled tasks, Claude Tag, and Cowork, whose new tasks on Pro, Max and Ultra plans have run only in the cloud since 2026-10-06.
2. Server-side blocks, the billing header and the identity line: see the README, [What still reaches the model](../README.md#what-still-reaches-the-model).
3. Windows: there is no Windows build, and the hook command needs a POSIX `sh`.
4. Desktop for Linux (beta), which comes with its own Claude Code: the installer looks for Desktop's CLI only on macOS.
5. A macOS or Windows machine as the SSH host: the installer looks for the remote CLI only on Linux hosts.
