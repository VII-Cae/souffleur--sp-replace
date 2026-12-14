# Design

This is the contract between the parts of souffleur. Code that disagrees with it is a bug in one or the other; fix whichever is wrong and keep them in step.

## Parts

1. **The plugin** (`plugin/`), installed from this repository's marketplace. It carries three things: a mod (`hooks/register.ts`) that replaces the main body of the system prompt through `prompt.compose`; a SessionStart command hook that runs `launch.sh`; and the prebuilt binaries in `dist/`.
2. **One Go binary**, `souffleur`, standard library only. It has two personalities, decided by where it sits and never by its arguments:
   1. **Shim.** When a regular file named `<its own path>.real` exists, or its own base name is not `souffleur` and `<its own directory>/claude.real` exists, it is the shim: it stands in for the Claude Code CLI inside the Desktop app (or on a Desktop SSH host), starts the real CLI as a child and rewrites what Desktop sends on stdin.
   2. **Manager.** Otherwise it reads its first argument: `hook`, `install`, `uninstall`, `status`, `doctor`, `version`.
3. **The config directory**, shared by all three (mod, hook, shim).

## Config directory

`$SOUFFLEUR_DIR` when it is set and not empty, else `$HOME/.claude/souffleur`. `HOME` comes first; the account database is only a fallback when `HOME` is empty. Nothing here lives in the plugin's own directory, because the plugin cache moves to a new directory on every update.

| Path | Who reads it | Meaning |
| :- | :- | :- |
| `prompt.md` | mod | The new main body. Missing, unreadable or only whitespace: the engine's prompt goes out unchanged. |
| `append.md` | shim | Replaces the block Desktop appends (`appendSystemPrompt` in `initialize`, `append_system_prompt` in `claim_session`). Non-blank: replace. Only whitespace: remove the field. Missing: leave it. The forked-session and started-by-another-session sections of the original are carried over after it verbatim. |
| `subagent-append.md` | shim | Experimental, absent by default. When non-blank, set as `appendSubagentSystemPrompt` in `initialize`, and the shim sets `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1` for the child unless Desktop already set it. When absent or blank the variable is not added. |
| `drop-servers` | shim | Experimental, absent by default. One MCP server name per line, `#` starts a comment. Removed from the Desktop-managed server lists in `initialize`, `claim_session` and `mcp_set_servers`. Names compare lowercased with every non-letter/digit turned into `_`. |
| `off` | all | Exists: everything passes through. The mod returns the engine's prompt, the shim execs the real CLI, the hook does nothing. |
| `schema` | shim, hook | One integer, currently `1`. Missing, empty or only whitespace means `1`. Only ever raised for a breaking change; the shim passes through when it reads a number larger than it supports. |
| `consent` | hook | Created by `/souffleur desktop on`. The hook installs the shim into Desktop only when this file exists. |
| `uninstall` | hook | Created by `/souffleur desktop off` (which also removes `consent`). The next Desktop session's hook restores the version directory it runs from, then deletes this file once no installed version directory is left. |
| `state/sessions/<session_id>.json` | hook writes, mod reads | One report per session, below. Newest 200 kept. |
| `state/compose/<session_id>.json` | mod writes and reads | What `prompt.compose` saw and did in that session. Newest 200 kept. |
| `state/installs.jsonl` | manager | One line per install, upgrade, uninstall or failure. |
| `state/locks/<key>.lock` | manager | `flock` per version directory. |
| `state/heal/<key>.json` | hook | Counts reinstalls of the same version directory, for the give-up rule. |
| `state/originals/<key>/` | manager | Byte-for-byte copy of what install replaced, plus `manifest.json`. |
| `log/shim.log`, `log/shim.jsonl` | shim | Text log, and one JSON object per shim process (build, real path, mode, why, which fields were present, which were replaced, removed or dropped, the shas of the originals). Each rotates to `.1` past 1 MiB. The record type is `shim.Record` in `internal/shim/logs.go`. |
| `originals/` | shim | What Desktop sent before rewriting: `<sha12>.md`, `subagent-<sha12>.md`, and `latest.md`, `subagent-latest.md`. Newest 50 content files kept. |

`<key>` names a version directory: for Desktop on macOS `<version>-<hash>` (for example `2.1.345-e2e7c90ab5e3`), for an SSH host the CLI file name. `<session_id>` is used only if it matches `[A-Za-z0-9_-]{1,128}`; otherwise the hook writes no report.

## The marker: `SOUFFLEUR_SHIM`

The shim sets this variable in the environment of the real CLI on every path, including the ones that only exec it. One line of ASCII, `key=value` pairs joined by `;`, at most 256 bytes, unknown keys ignored.

| Key | Value |
| :- | :- |
| `v` | Protocol number, currently `1`. |
| `build` | `<version>+<short commit>`, for example `0.1.0+3c91ecc`. |
| `mode` | `rewrite` or `passthrough`. |
| `why` | `ok`, `off`, `no-config`, `schema`, `not-stream`, `spawn-failed`. |
| `pid` | The shim's own process id. |
| `schema` | The highest config schema this shim understands. |

A process inherits the marker from whatever started it, so a `claude` started from a Desktop session's Bash tool carries its parent session's marker. The marker counts for a CLI process only when its `pid` equals that CLI's own pid (the shim exec'd it) or that CLI's parent pid (the shim spawned it). Readers: no marker, or a `pid` that fails this check, means the session did not go through a shim; a different `build` means the shim needs upgrading; an unknown `v` is reported and nothing else is done.

## The hook: `souffleur hook`

Started by `plugin/launch.sh` from the SessionStart command hook, declared under the `"hooks"` key of `plugin/hooks/hooks.json` next to `"modules"` (a SessionStart key outside that wrapper passes `claude plugin validate` and is then silently dropped). Matcher `startup|resume|clear|fork`, so every new session id gets a report; `compact` keeps the id and is left out. The command is `sh "${CLAUDE_PLUGIN_ROOT}/launch.sh"`, so the script needs no exec bit. Synchronous, timeout 30 seconds: a session that does nothing finishes in about 10 ms, and only the session that installs needs more (waiting up to 5 seconds for the lock, cloning and hashing the bundle, and the first launch of a freshly signed 300 MB binary, which macOS scans for about 3 seconds during the preflight). Claude Code runs it through `/bin/sh -c`, with the session's working directory and no terminal. `launch.sh` runs the binary as a child and then exits 0, so the hook's exit status never depends on the binary. Rules:

1. **It writes nothing to stdout and nothing to stderr.** A SessionStart hook's stdout becomes model context. `launch.sh` points both at `/dev/null` before it starts the binary, and the binary does not rely on that.
2. **It always exits 0**, whatever happens. Failures go into the report.
3. It reads the hook input JSON from stdin (`session_id`, `source`, `cwd`, ...).
4. When `off` exists it stops.
5. **Find the CLI.** Walk up from the hook's own parent and skip shells (`sh`, `bash`, `zsh`, `dash`, `fish`, `busybox`, `env`, also as login shells with a leading `-`). The first process that is not a shell is the CLI. On macOS each ancestor costs one `ps -ww -o pid=,ppid=,comm= -p <pid>` (about 3 ms; listing the whole table takes over 50 ms). There `comm` is the process's argv[0], not the path of its executable; Desktop and the shim always start the CLI with its absolute path, which is what the next step reads. On Linux the table comes from `/proc` (the `exe` link, falling back to argv[0]). Do not take the first Desktop-looking process anywhere in the chain: a terminal `claude` started inside a Desktop session has the Desktop CLI as a grandparent.
6. **Classify the CLI** by its executable path:
   1. `desktop`: `.../claude-code/<version>/<hash>/claude.app/Contents/MacOS/claude` or `claude.real`.
   2. `ssh`: `$HOME/.claude/remote/ccd-cli/<name>` or `<name>.real`.
   3. `other`: anything else. Write the report with `surface: "other"` and stop. Terminal, background sessions, VS Code and JetBrains all end here within milliseconds.
7. **Check the marker** against the CLI's pid as described above.
8. **Decide** (an SSH host stops here with `none`; it is set up by hand):
   1. `uninstall` exists: restore this version directory. This comes first, because every session of a working install would otherwise stop at the next rule.
   2. Marker valid and `build` equals ours: nothing to do.
   3. No `consent`: nothing to do; the report says `no-consent` so `/souffleur status` can tell the person how to opt in.
   4. The version directory holds our shim (its `.souffleur.json` names a build and `claude.real` is there) and the marker is missing: this session was started before the install (Desktop keeps one prewarmed CLI). Nothing to do. A record next to an original-sized `claude` with no `claude.real` means the directory was put back under the record; that counts as no shim.
   5. Our shim with another build: upgrade (replace only the shim).
   6. No shim: install, unless the give-up rule says stop.
9. **Give-up rule.** If the same version directory has needed a fresh install twice in a row while its CLI file did not change size, something else is undoing it (for example Desktop starting to verify its files). Stop healing it and report `gave-up`; the error names the file to delete to try again.
10. **Housekeeping.** Prune `state/sessions` and `state/compose` to the newest 200 (the mod cannot delete files before Claude Code 2.1.345), and delete backups in `state/originals/` whose version directory Desktop has removed: each holds a clone of a 300 MB CLI that would otherwise keep its disk blocks for good.

A marker with a protocol `v` this build does not know, or a `schema` above the one it supports, makes the hook stop with `none` and say so in `error`.

### The report: `state/sessions/<session_id>.json`

```json
{
  "v": 1,
  "at": "2026-12-14T05:00:00Z",
  "build": "0.1.0+3c91ecc",
  "source": "startup",
  "surface": "desktop",
  "cli": "/Users/.../claude.app/Contents/MacOS/claude.real",
  "key": "2.1.345-e2e7c90ab5e3",
  "marker": { "present": true, "valid": true, "build": "0.1.0+3c91ecc", "mode": "rewrite", "why": "ok" },
  "action": "none",
  "step": "",
  "error": "",
  "ms": 12
}
```

`action` is one of `none`, `no-consent`, `spare`, `installed`, `upgraded`, `uninstalled`, `busy` (another session holds the lock), `gave-up`, `failed`. On `failed`, `step` names where it stopped and `error` carries the message, including the output of any tool that failed.

## Install, upgrade, uninstall

All three take the per-version `flock` first (waiting at most 5 seconds; `busy` otherwise), print every step when run by hand, and roll back on any failure.

### macOS layout: re-signed real CLI

In `<root>/claude.app/Contents/MacOS/` (`<root>` is `.../claude-code/<version>/<hash>`):

1. **Check the original.** `claude` is a Mach-O file larger than 50 MB and `claude.real` does not exist. Record its sha256.
2. **Back up.** Clone the whole `claude.app` into `state/originals/<key>/claude.app` (`cp -c`, free on APFS; a plain copy when cloning fails) and write `manifest.json` with the sha256 of every file in the bundle. Verify the copy against the manifest.
3. **Entitlements.** `codesign -d --entitlements - --xml claude`; an empty plist when there are none.
4. **Stage the real CLI.** Clone `claude` to `claude.real.staged`, sign it ad hoc with those entitlements and the hardened runtime (`codesign -f -s - --options runtime --entitlements <file>`), rename it to `claude.real`.
5. **Stage the shim.** Copy this binary to `claude.staged`, mode 755, sign it the same way.
6. **Preflight.** Run `claude.staged --version` with a 10 second limit; it must exit 0 and print a version. The staged shim finds `claude.real` beside it and execs it, so this tests both.
7. **Swap.** Rename `claude.staged` to `claude`.
8. **Seal.** Sign the bundle (`codesign -f -s - --options runtime --entitlements <file> claude.app`) and verify it (`codesign -v --deep --strict claude.app`).
9. **Record.** Write `<root>/.souffleur.json` (outside the bundle, so the seal is untouched) and append to `state/installs.jsonl`.

The whole sequence took about 1.1 seconds on Desktop 2.1.345 (cloning 300 MB costs nothing on APFS; re-signing the real CLI is most of it).

**Upgrade** replaces only the shim: steps 5 to 9.

**Uninstall** restores from `state/originals/<key>/`: every file whose hash differs from the manifest is cloned back to a temporary name and renamed into place, files not in the manifest (`claude.real`, staged files) are removed, and the bundle is checked against the manifest. `.souffleur.json` is removed last. A session already running keeps the inode it started with, so removing `claude.real` does not disturb it.

**Adopting an older install.** A version directory where `claude.real` exists but `.souffleur.json` does not was set up by an earlier tool with the same layout. Install upgrades its shim and records `layout: "resign-adopted"`. There is no byte-for-byte backup in that case, so uninstall moves `claude.real` back to `claude`, re-signs the bundle and says that the result is equivalent but not byte-identical.

**Rollback** on any failure after step 2 restores the backup the same way uninstall does and removes staged files; the error names the step.

### Linux layout: renamed real CLI (Desktop SSH host)

The Desktop app keeps one file per version in `$HOME/.claude/remote/ccd-cli/` on the remote host. Desktop's documentation says plugin hooks may be left out in SSH sessions, so on a remote host the hook cannot be relied on to install anything: the person runs `souffleur install` there once per Desktop version, and the hook only reports. For a file `F`: copy it to `F.real.staged` (mode kept), rename to `F.real`, copy this binary to `F.staged` with mode 755, preflight `F.staged --version`, rename to `F`. The record goes to `F.souffleur.json`. `F.real` is byte-identical to the original, so uninstall renames it back.

### `.souffleur.json`

```json
{ "v": 1, "build": "0.1.0+3c91ecc", "layout": "resign", "installedAt": "2026-12-14T05:00:00Z",
  "original": { "sha256": "..." } }
```

It disappears with its version directory, so a Desktop update invalidates it without anyone cleaning up.

## The shim

The behaviour of the earlier shim, unchanged except for:

1. Config directory as above (it used its own variable and directory before).
2. The marker, on every path.
3. `schema` check.
4. `subagent-append.md` is opt-in: the gate variable is added only when that file is non-blank at spawn time.
5. Logs move under `log/` and rotate; `originals/` is capped.

Everything it does not understand passes through byte for byte. A failure to read config, to save an original, or to log never blocks the session.

## The mod

1. `prompt.compose`: when `off` is absent and `prompt.md` has non-whitespace text, and the session is one a person works in, return the user's text as one section with `scope: "session"`, keeping the engine's `memory` and `env_info_simple` sections and every section another plugin added (ids containing `:`). Shared sections go before session sections, or the engine skips the hook.
   1. **Which sessions.** Swap when `e.surfaces` is not empty (terminal, background session, VS Code, and Desktop from 2.1.345 on, which reports `["desktop"]`), or when `CLAUDE_CODE_ENTRYPOINT` is `claude-desktop` or `claude-vscode` and `e.traits` has no `print` (older Desktop builds compose with empty surfaces). Pass through otherwise: `-p` runs have entrypoint `sdk-cli`, the Agent SDK `sdk-py` or `sdk-ts`, and both carry the `print` trait; they have `--system-prompt` and `system_prompt` of their own. A `claude -p` started from a Desktop session's Bash tool inherits `claude-desktop` but has empty surfaces and `print`, so it passes through too. Sessions with the `teammate` trait pass through: a teammate's job comes from the prompt that spawned it.
   2. **What it cannot reach.** Text added after compose: `--append-system-prompt` (which is where Desktop's appended block lands, hence the shim), MCP server instructions, the memory mechanics, output style instructions (sent as reminders), and everything when `--system-prompt`, an SDK string `systemPrompt` or `--agent` replaces the default prompt wholesale.
   3. **Record.** `state/compose/<session_id>.json` (the id from `$.session.id()` at the time of the call; it changes on `/clear`, resume and fork): entrypoint, surfaces, traits, model, the engine's section ids, the layout (`lean` when `lean_body` is present, `full` when `intro` is, `bare` when `bare` is, `unknown` otherwise), and whether it swapped. `$.fs.write` creates directories and is not atomic, which is acceptable for a record.
2. `/souffleur` (registered last inside the `session.start` hook, without `isTerminalOnly`, so it works in Desktop and VS Code): `status`, `on`, `off`, `desktop on`, `desktop off`. `status` reads the files above and reports, for this session: whether the mod loaded and compose ran (if the command runs but compose never did, a guard such as `sec-default@builtin` is the likely cause: it skips `prompt.compose` but not `command.run`), whether the body was swapped and in which layout, the hook report, and the newest shim log lines. Switching a file off uses `$.fs.remove`, which exists from Claude Code 2.1.345; on older versions the command says which file to delete by hand.
3. The mod never starts processes and never makes network requests. Every host call is spelled literally (`$.env.get('HOME')`, never `$.env.get(name)`): the engine scans the module's calls and refuses to load one that uses `$` or its members as values.

## Compatibility rules

1. The config `schema` only grows. A breaking change bumps the marker protocol `v`; a new mod keeps reading the previous `v` for at least one release, because a change applies from the next session on and there is always one session where a new mod meets an old shim.
2. A section layout the mod has not seen is still swapped, and `status` warns about it.
3. A change in the sha of Desktop's appended block (visible in `originals/`) is the earliest sign that the protocol between Desktop and the CLI moved.
