# Surfaces

What souffleur replaces on each surface, and how to check it there. "Check" always ends in the transcript: see [verify.md](verify.md) for the command.

| Surface | Body (`prompt.md`) | Appended block (`append.md`) | Earlier build | This build |
| :- | :- | :- | :- | :- |
| Terminal | mod | none is appended | yes | yes |
| Background sessions | mod | none | yes | yes |
| VS Code | mod | the extension's block stays | yes | yes |
| JetBrains | mod | none known | no | no |
| Desktop Code tab, macOS | mod | shim | yes | yes |
| Desktop SSH session, Linux host | mod on the host | shim on the host, installed by hand | shim yes; mod no | shim yes; mod yes |
| Desktop subagents | built-in prompts stay | shim, `subagent-append.md`, experimental | yes | yes |
| `-p`, Agent SDK | their own flags; the mod passes through | | documented | passes through, checked |
| Cloud: claude.ai/code, mobile, Cowork, cloud scheduled tasks, Claude Tag | out of reach | out of reach | | |

"Earlier build" is the mod and shim this repository consolidates; this build has passed its test suites but has not run in these sessions yet. [versions.md](versions.md) says which versions each check used.

## Terminal

`claude` in a terminal. The engine reports the `terminal` surface, so the mod swaps. The hook classifies the CLI as `other` and writes a report without installing anything.

Check: `/souffleur status` says `Prompt: swapped in` and `Hook: ran; this CLI is not the Desktop app's, so there is nothing to install`; there is no `Shim` line, since only a Desktop CLI can run through the shim. The transcript's first `prompt_snapshot` block is your `prompt.md`, unless a shared section goes ahead of it.

A `claude` started from a Desktop session's Bash tool is a terminal session too. It inherits the Desktop session's marker, which the hook classifies as `inherited` because its `pid` is not this CLI's; the report's `marker.state` says so, which is expected. A `claude -p` started there also inherits the entrypoint `claude-desktop`, but its hook report says `other`, so the mod passes it through as a `-p` run.

## Background sessions

`claude --bg` and sessions started from the agent view. The engine reports a surface, so the mod swaps; the hook reports `other`. Check as for the terminal.

## VS Code

The extension starts its own CLI (`…/.vscode/extensions/anthropic.claude-code-<version>-<platform>/resources/native-binary/claude`) and reads the same plugins. The engine reports a surface, so the mod swaps. The extension adds a block of its own after compose, which stays: the shim covers Desktop only. `/souffleur` works in VS Code (it is not registered as terminal-only).

Check: `/souffleur status`, then the transcript: `prompt.md` comes first.

## JetBrains

The plugin runs the CLI in the IDE's terminal, so it should behave as a terminal session. Untested.

## Desktop Code tab, macOS

Two parts:

1. **Body.** Desktop's CLI reads the same plugins. From CLI 2.1.345 the engine reports `["desktop"]` and the mod swaps. Older builds compose with empty surfaces and carry the `print` trait, like `claude -p`; there the mod swaps when the entrypoint is `claude-desktop` and this session's hook report says `surface: "desktop"`. Without a readable report on such a build, the body is not swapped and status says why.
2. **Appended block.** After `/souffleur desktop on`, the next Desktop session's hook installs the shim into `~/Library/Application Support/Claude/claude-code/<version>/<hash>/claude.app/Contents/MacOS/`. From then on every new CLI Desktop starts in that version directory runs through it: `append.md` replaces `appendSystemPrompt` in `initialize` and `append_system_prompt` in `claim_session`, keeping the forked-session and started-by-another-session sections of Desktop's original after your text.

Your `append.md` replaces Desktop's description of its own features: starting new sessions, the task list, the browser, previews, the simulator. The tools stay; without the description the model does not know how they are meant to be used. Keep the parts you need. To start from Desktop's text, leave `append.md` missing for one session and copy `originals/latest.md`.

Check:

1. `/souffleur status` says `Prompt: swapped in`, the hook line names `Desktop CLI <version>-<hash>`, and the shim line says `mode rewrite (ok)` with this build.
2. The shim log has a `start filter=<pid>` line, then one like `claim_session.append_system_prompt 27975ch sha=… replaced -> 302ch sha=…` from the filter (302 characters is `examples/append.md`).
3. In the transcript, `prompt.md` comes first and your `append.md` is the last block.

The session that installs the shim, and sometimes the one after it, run without it; see [troubleshooting.md](troubleshooting.md#the-shim-line).

## Desktop SSH session, Linux host

When Desktop connects to a Linux host over SSH, it keeps one CLI file per version in `~/.claude/remote/ccd-cli/` on the host (for example `2.1.345-d76275ff5422`; the suffix is not a content hash) and sends the appended block through SSH to that CLI's stdin. A shim on the Mac never sees it. The CLI on the host reads the host's `~/.claude`, so the host needs its own copy of everything.

Desktop's documentation says plugin hooks may be left out in SSH sessions, so the hook cannot be relied on to install there; when it does run, it reports `ssh` and does nothing more. Install by hand on the host. The first time:

```
curl -LO https://github.com/VII-Cae/souffleur--sp-replace/releases/download/v<version>/souffleur-<version>.zip
unzip souffleur-<version>.zip 'dist/*'
mkdir -p ~/.local/bin && install -m 755 dist/souffleur-linux-amd64 ~/.local/bin/souffleur   # aarch64: souffleur-linux-arm64
mkdir -p ~/.claude/souffleur && $EDITOR ~/.claude/souffleur/append.md
~/.local/bin/souffleur install
```

After that, only `souffleur install` again, after each Desktop update. It installs into every file in `~/.claude/remote/ccd-cli/`, so run it once Desktop has connected with the new version. Layout: the original copied to `F.real` byte for byte (its sha256 checked), the shim in its place, `F.souffleur.json` beside it, the lock `F.souffleur.lock` while it runs; no signing. The shim passes everything through while the host has no `~/.claude/souffleur` directory. `souffleur uninstall` renames the original back and checks its sha256. If Desktop has uploaded `F` anew meanwhile, the next `souffleur install` removes the leftover `F.real` and record and installs fresh.

Reconnecting does not undo it: Desktop treats the CLI as cached when the file exists and does not check its content. A Desktop update brings a new file, which needs `souffleur install` again.

For the body on the host, install the plugin there (the same two commands as on the Mac, with any `claude` on the host or with the CLI file Desktop placed in `~/.claude/remote/ccd-cli/`) and put `prompt.md` in the host's config directory. A remote CLI from 2.1.345 on should report the `desktop` surface and swap; an older one swaps only when this session's hook report says `ssh`, and Desktop may leave the hook out over SSH. The remote CLI reading the host's plugins follows from it reading the host's `~/.claude`, but the body swap over SSH has not been tested.

Check, on the host: `souffleur status` lists each `ssh` target as installed; `~/.claude/souffleur/log/shim.log` has a `replaced` line for the session; the transcript is in the host's `~/.claude/projects/`. In a session there, `/souffleur status` says `Desktop over SSH CLI <name>`, and `the shim is not installed on this host` when this CLI did not start through one.

## Desktop subagents

Experimental. Desktop can send `appendSubagentSystemPrompt` in `initialize`, text the CLI appends to subagents' prompts, and the CLI uses it only when `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT` is set. With a non-blank `subagent-append.md`, the filter sets the field to its text, and the shim sets the variable to `1` for the CLI before it execs it, unless Desktop already set it. The field is not documented, so this may stop working without notice. The built-in subagents' own prompts are not replaced; this text is appended to them.

The variable is fixed when a CLI process starts: a `subagent-append.md` created later applies from the next new CLI process, which, with Desktop's prewarmed spare, can be the session after next.

Check: `shim.log` has `env CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1 added` and `initialize.appendSubagentSystemPrompt set …` (or `… replaced -> …` when Desktop sent one). When the filter ends, its record in `shim.jsonl` has `"gate": "added"` and lists `initialize.appendSubagentSystemPrompt` under `replaced`.

## `drop-servers`

Experimental, Desktop only. Desktop hands its CLI a list of MCP servers that run inside Desktop itself (the built-in browser, computer use, the iOS simulator, and others), by name, in `initialize`, `claim_session` and `mcp_set_servers`. Each name listed in `drop-servers` is removed from all five fields, so the CLI never connects to that server and its tools and instructions stay out of the request. Names compare lowercased with every character that is not a letter or number read as `_`, so `Claude Browser` matches `claude_browser`. The file is read for every message. The server part of a tool name, `mcp__<server>__<tool>`, is enough to list a server, since names are compared that way.

```
# one name per line; # starts a comment
computer-use
Claude Browser
```

Check: `shim.log` has `… dropped ["…"]` lines.

## `-p` and the Agent SDK

They have official routes, and souffleur stays out of their way: their entrypoints are `sdk-cli`, `sdk-py` and `sdk-ts`, they compose without surfaces, and the mod passes them through. This includes a `claude -p` started from a Desktop session's Bash tool, which inherits the `claude-desktop` entrypoint but whose hook report says `other`.

```
claude -p --system-prompt-file ~/my-prompt.md "…"
```

In the Python Agent SDK (checked with 0.2.177 and CLI 2.1.335), `system_prompt` becomes these flags:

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
