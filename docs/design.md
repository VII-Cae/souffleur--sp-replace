# Design

This is the contract between the parts of souffleur. Code that disagrees with it is a bug in one or the other; fix whichever is wrong and keep them in step.

## Parts

1. **The plugin** (`plugin/`), installed from this repository's marketplace. It carries three things: a mod (`hooks/register.ts`) that replaces the main body of the system prompt through `prompt.compose`; a SessionStart command hook that runs `launch.sh`; and the prebuilt binaries in `dist/`.
2. **One Go binary**, `souffleur`, standard library only, macOS and Linux. It has three roles, decided by where it sits and by one environment variable, never by its arguments:
   1. **Shim.** When it is not named `souffleur` and a regular file other than itself named `<its own path>.real`, or `<its own directory>/claude.real`, exists (`os.SameFile` excludes itself, so a link back to the shim never counts), it is the shim: it stands where Desktop's CLI was, on macOS inside Desktop's bundle and on a Desktop SSH host in `~/.claude/remote/ccd-cli/`.
   2. **Filter.** The shim's helper process: the shim starts its own binary with `SOUFFLEUR_FILTER=1`; that process rewrites stdin (below) and never looks at its arguments.
   3. **Manager.** Named `souffleur`: it reads its first argument: `hook`, `install`, `uninstall`, `status`, `doctor`, `version`. A binary with another name and no real CLI beside it is a shim that lost its CLI: it prints `souffleur: the real Claude Code CLI is missing beside <path>; reinstall this Desktop version or run souffleur uninstall` to stderr and exits 127. It never runs manager commands under another name, so `claude doctor` can never reach souffleur's doctor.
3. **The config directory**, shared by mod, hook and shim.

## Config directory

`$SOUFFLEUR_DIR` when it is set to an absolute path (a leading `~/` is expanded against `HOME`; any other relative value is ignored, as if unset), else `$HOME/.claude/souffleur`. `HOME` comes first; the account database is only a fallback when `HOME` is empty, and only the Go binary has it. With `HOME` empty and no absolute `SOUFFLEUR_DIR`, the mod has no config directory and passes through, and `launch.sh`, which needs the config directory only when `CLAUDE_PLUGIN_DATA` is unset, then exits without running the hook. Nothing here lives in the plugin's own directory, because the plugin cache moves to a new directory on every update.

`SOUFFLEUR_DIR` must be in the environment Desktop is started with (on macOS, `launchctl setenv`) to reach the shim: Desktop starts the shim, so variables set in Claude Code's own settings reach the hook and the mod but not the shim. The marker carries a hash of the shim's directory so the hook can tell (see below).

Every config file is read through one helper: open non-blocking, require a regular file (`fstat`), read at most 4 MiB, strip a leading UTF-8 BOM. Anything else (a FIFO, a device, a directory, a larger file) reads as missing for that call. A read never blocks and never fails the session.

| Path | Who reads it | Meaning |
| :- | :- | :- |
| `prompt.md` | mod | The new main body. Missing, unreadable or only whitespace: the engine's prompt goes out unchanged. |
| `drop-sections` | mod | Optional. Engine section ids to drop as well as the body, one per line, `#` starts a comment. Absent by default; the known ids are listed in the docs. |
| `append.md` | shim | Replaces the block Desktop appends (`appendSystemPrompt` in `initialize`, `append_system_prompt` in `claim_session`). Non-blank: replace. Missing: leave it. The forked-session and started-by-another-session sections of the original are carried over after it verbatim. Only whitespace: the carried sections become the whole field, and the field is removed only when nothing is carried over. |
| `subagent-append.md` | shim | Experimental, absent by default. When non-blank, set as `appendSubagentSystemPrompt` in `initialize`, and the shim sets `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1` for the CLI unless Desktop already set it. When absent or blank the variable is not added. The variable is decided when the CLI starts, so a prewarmed CLI started before the file existed ignores the field for the one session that claims it. |
| `drop-servers` | shim | Experimental, absent by default. One MCP server name per line, `#` starts a comment. Removed from the Desktop-managed server lists in `initialize`, `claim_session` and `mcp_set_servers`. Names compare lowercased with every non-letter/digit turned into `_`. |
| `off` | all | Exists: the prompt passes through. The mod returns the engine's prompt; the filter forwards every line unchanged (checked on every control message, so a prewarmed CLI obeys it too); the hook installs and upgrades nothing, but still restores a version directory when `uninstall` is pending. In a Desktop session the hook's report then says action `off`; terminal, other and SSH sessions report `none` as they always do. |
| `schema` | shim, hook | One integer, currently `1`. Missing, empty or only whitespace means `1`, and so does a file the reader refuses (a directory, a FIFO, a larger file), which reads as missing like every config file. Only ever raised for a breaking change; the shim passes through, and the hook installs and upgrades nothing, when it reads a number larger than it supports, or a regular file whose text is not one integer. |
| `consent` | hook | Created by `/souffleur desktop on`. The hook installs or upgrades the shim into Desktop only when this file exists. |
| `uninstall` | hook | Created by `/souffleur desktop off` (which also removes `consent`). The next Desktop session's hook restores the version directory it runs from when it holds a shim (installed or adopted), even while `off` exists, then deletes this file once no such version directory is left. A version directory whose original was already put back (by Desktop or another tool) holds no shim, so the hook leaves it: its leftovers (`.souffleur.json`, `claude.real`) stay until `souffleur uninstall` or until Desktop deletes the directory. |
| `state/sessions/<session_id>.json` | hook writes, mod reads | One report per session, below. 200 kept: the current session's, however old, and the newest 199 others. |
| `state/compose/<session_id>.json` | mod writes and reads | What `prompt.compose` saw and did in that session. 200 kept, as for the reports; the mod and the hook both prune them. |
| `state/installs.jsonl` | manager | One line per install, upgrade, uninstall or failure. |
| `state/heal/<key>.json` | hook, manager | The give-up and back-off state of one version directory. The manager's uninstall and `/souffleur desktop on` clear it. |
| `state/originals/<key>/` | manager | Byte-for-byte copy of what install replaced, plus `manifest.json`. Its absolute path is also written into `.souffleur.json`, so it is found whatever config directory a later run uses. |
| `log/shim.log`, `log/shim.jsonl` | shim | Text log, and one JSON object per shim (build, config dir, real path, mode, why, which fields were present, which were replaced, removed or dropped, the shas of the originals). Each rotates to `.1` past 1 MiB. Rotation and every append take an `flock` on `log/.lock`, so concurrent shims neither lose the rotated file nor append to a renamed one. The lock is waited for at most 500 ms: a shim that does not get it in time (another process stopped while holding it) appends without it and does not rotate, because a log must never hold up a session; such a line can land in a file another shim is renaming away. The record type is `shim.Record` in `internal/shim/logs.go`. |
| `originals/` | shim | What Desktop sent before rewriting: `<sha12>.md`, `subagent-<sha12>.md`, and `latest.md`, `subagent-latest.md`. Newest 50 content files kept; a text seen again has its mtime refreshed. |

`<key>` names a version directory: for Desktop on macOS `<version>-<hash>` (for example `2.1.345-e2e7c90ab5e3`), for an SSH host the CLI file name. `<session_id>` is used only if it matches `[A-Za-z0-9_-]{1,128}`; otherwise no report or record is written.

## The marker: `SOUFFLEUR_SHIM`

The shim sets this variable in the environment of the real CLI on every path. One line of ASCII, `key=value` pairs joined by `;`, at most 256 bytes, unknown keys ignored.

| Key | Value |
| :- | :- |
| `v` | Protocol number, currently `1`. |
| `build` | `<version>+<short commit>`, for example `0.1.0+3c91ecc`. |
| `mode` | `rewrite` or `passthrough`. |
| `why` | `ok`, `off`, `no-config`, `schema`, `not-stream`, `args-env-unparsed`, `spawn-failed`. |
| `pid` | The CLI's own pid: the shim execs the real CLI, so its pid is the CLI's. |
| `schema` | The highest config schema this shim understands. |
| `dir` | The first 12 hex digits of the sha256 of the config directory the shim uses (absolute path, as resolved). |

A process inherits the marker from whatever started it, so a `claude` started from a Desktop session's Bash tool carries its parent session's marker. The marker counts for a CLI process only when its `pid` equals that CLI's pid. Readers classify it as one of:

1. `none`: no marker.
2. `inherited`: present, `pid` does not match.
3. `unknown-protocol`: `pid` matches, `v` is not one this build understands.
4. `newer-schema`: `pid` matches, `v` known, `schema` above this build's.
5. `ours`: `pid` matches, `v` known, `schema` not above ours. Only this one is "valid".

## The shim

Desktop starts `claude` with stream-json on stdin. The shim:

1. Decides passthrough or rewrite (not stream-json, no config directory, `off`, `schema`) from the arguments as the CLI will read them: with `--args-from-env` as the first argument, the JSON list of strings in `CLAUDE_CODE_ARGS_FROM_ENV` takes its place and the rest of argv follows. argv and the variable reach the CLI as they came. A list the CLI would refuse passes through with `why=args-env-unparsed`. Then sets the marker and, for rewrite with a non-blank `subagent-append.md`, the gate variable.
2. For passthrough, execs the real CLI with the marker (argv[0] set to the real CLI's path).
3. For rewrite, creates a pipe, starts the **filter** (its own binary, `SOUFFLEUR_FILTER=1`, stdin = Desktop's stdin, stdout = the pipe's write end, stderr = `/dev/null`), makes the pipe's read end its own fd 0, and execs the real CLI. The CLI keeps the pid Desktop started, so Desktop's SIGTERM and SIGKILL reach the CLI itself and its exit status is Desktop's to read; nothing needs forwarding. When the filter cannot be started, the shim execs the real CLI with Desktop's stdin untouched (`why=spawn-failed`).
4. The filter forwards stdin line by line, parsing and rewriting only `initialize`, `claim_session` and `mcp_set_servers` control requests (the earlier shim's rules, unchanged), and passes everything else byte for byte. Before each control request it checks `off` and `schema` again; when either says pass through, that line goes unchanged. It exits when stdin ends or the pipe breaks, and also when its parent pid changes (the CLI it fed is gone: it polls once a second; on Linux it also sets `Pdeathsig`), so it never outlives the CLI. It writes the `shim.jsonl` record when it exits.

Everything it does not understand passes through byte for byte. A failure to read config, to save an original, or to log never blocks the session.

## The hook: `souffleur hook`

Started by `plugin/launch.sh` from the SessionStart command hook, declared under the `"hooks"` key of `plugin/hooks/hooks.json` next to `"modules"` (a SessionStart key outside that wrapper passes `claude plugin validate` and is then silently dropped). Matcher `startup|resume|clear|fork`, so every new session id gets a report; `compact` keeps the id and is left out. The command is `sh "${CLAUDE_PLUGIN_ROOT}/launch.sh"`, so the script needs no exec bit. Synchronous, timeout 30 seconds. Claude Code runs it through `/bin/sh -c` (PowerShell on Windows without Git Bash, which is one reason Windows is not supported), with the session's working directory and no terminal. `launch.sh` runs the binary as a child and then exits 0, so the hook's exit status never depends on the binary.

1. **It writes nothing to stdout and nothing to stderr.** A SessionStart hook's stdout becomes model context. `launch.sh` points both at `/dev/null` before it starts the binary, and the binary does not rely on that.
2. **It always exits 0**, whatever happens. Failures go into the report.
3. **It finishes within 25 seconds.** The hook sets `install.Deadline`; every lock wait and external tool install runs is cut to what is left of it, so a slow tool rolls back instead of being killed by Claude Code's timeout. A rollback's own tools may run up to 4 seconds past the deadline (`rollbackGrace`), which still ends before the 30 second timeout. Before it starts an install, upgrade or uninstall it writes the report with action `installing` and that operation as the step (`install`, `upgrade` or `uninstall`), so a hook killed anyway still leaves a report.
4. It reads the hook input JSON from stdin (`session_id`, `source`, `cwd`, ...), at most 1 MiB, within 2 seconds.
5. **Find the CLI.** Walk up from the hook's own parent and skip shells (`sh`, `bash`, `zsh`, `dash`, `fish`, `busybox`, `env`, also as login shells with a leading `-`). The first process that is not a shell is the CLI. On macOS each ancestor costs one `ps -ww -o pid=,ppid=,comm= -p <pid>` (about 3 ms; listing the whole table takes over 50 ms). There `comm` is the process's argv[0], not the path of its executable; Desktop and the shim always start the CLI with its absolute path. On Linux the table comes from `/proc` (the `exe` link, falling back to argv[0]). Do not take the first Desktop-looking process anywhere in the chain: a terminal `claude` started inside a Desktop session has the Desktop CLI as a grandparent.
6. **Classify the CLI** by its executable path:
   1. `desktop`: `<cc>/<version>/<hash>/claude.app/Contents/MacOS/claude` or `claude.real`, where `<cc>` is Desktop's own directory, `$HOME/Library/Application Support/Claude/claude-code`, comparing both sides with symlinks resolved. The same shape anywhere else is `other`: `install.PruneBackups` keeps a backup only while its key names a version directory under `<cc>`, so an install elsewhere would lose its backup at the next Desktop session. A CLI running from Desktop's fixed-path copy, `claude-code-fixed/<a or b>/claude.app` beside `<cc>`, is `desktop` too and maps to the version directory it was copied from: the one whose `Info.plist` is the same, and, when one version has two builds, whose program (or its backup) is. Desktop runs every session of a new version from such a copy until the shim is in the version directory; a copy made after that fails Desktop's signature check and Desktop starts the version directory. When no version directory matches, the surface is still `desktop` (the mod needs it), the key is empty, and nothing is installed.
   2. `ssh`: `$HOME/.claude/remote/ccd-cli/<name>` or `<name>.real`, comparing both sides with symlinks resolved.
   3. `other`: anything else. Write the report with `surface: "other"` and stop. Terminal, background sessions, VS Code and JetBrains all end here within milliseconds.
7. **Check the marker** (state as above). When it has a `dir`, the report's `marker.sameDir` says whether it is the hash of the hook's own config directory; a marker without `dir` (a shim older than the key) leaves `sameDir` out, since nothing can be told from it. When the marker is `ours` and `sameDir` is false, the report says so in `error`: the shim reads another directory (usually `SOUFFLEUR_DIR` set in Claude Code's settings, which Desktop's shim never sees).
8. **Decide.** An SSH host stops here with `none` (it is set up by hand). For Desktop, in this order:
   1. `uninstall` exists: restore this version directory.
   2. `off` exists: action `off`.
   3. Marker `unknown-protocol` or `newer-schema`, or a `schema` file above this build's or not one integer: action `none`, the reason in `error`. A newer shim is never replaced by an older hook.
   4. Marker `ours` and `build` equals ours: `none`.
   5. The version directory holds our shim (`installed`, below) and the marker is not `ours`: this session started before the install (Desktop keeps one prewarmed CLI): `spare`.
   6. The version directory holds our shim of another build, compared by the version before the `+`. Only a strictly older version is upgraded automatically: with `consent`, upgrade; without it, `none` with `error` "installed build X, not upgraded: Desktop is not opted in". A newer version is left alone (`none`, reason in `error`). The same version from another commit is not replaced either (`none`, and `error` says `souffleur install` replaces it by hand): two plugin copies of one version would otherwise replace each other's shim at every session.
   7. No shim and no `consent`: `no-consent`.
   8. No shim: install, unless the back-off or give-up rule says stop.
9. **Back-off.** An install or upgrade that fails is recorded in `state/heal/<key>.json` (step, count, CLI size, time). After three failures in a row at the same step with the CLI file unchanged, which is judged by its size alone, the hook stops trying (`gave-up`, with the step and the file to delete in `error`) until the CLI file's size changes, the person runs `/souffleur desktop on` again, or the heal file is deleted. A success resets the failure count; a busy lock does not count.
10. **Give-up rule.** Fresh installs of the same version directory are timestamped. A third fresh install needed within 7 days of the first of the last three means something keeps undoing it (Desktop restoring its files on launch, for example): stop healing it and report `gave-up`; the error names the file to delete to try again. The manager's uninstall and `/souffleur desktop on` clear the state.
11. **Housekeeping**, after the final report. Prune `state/sessions` and `state/compose` to 200 each, the current session's files and the newest 199 others. In Desktop sessions only, also delete backups (and `.partial` backups) in `state/originals/` whose version directory is gone (`install.PruneBackups`, under "Backups").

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
  "marker": { "present": true, "state": "ours", "valid": true, "v": 1, "schema": 1, "pid": 4242,
              "build": "0.1.0+3c91ecc", "mode": "rewrite", "why": "ok", "sameDir": true },
  "action": "none",
  "step": "",
  "error": "",
  "ms": 12
}
```

`plugin/hooks/testdata/hook-report.ts` holds this report as the hook writes it, and the marker of a CLI without one; the mod's tests build their reports from it, and `internal/hook`'s `TestReportFixture` runs the hook against it.

`marker` carries the state (empty when the hook failed before it found the CLI), `valid` (true only for `ours`), the marker's own `v`, `schema`, `pid`, `build`, `mode` and `why` (zero values when there is no marker), and `sameDir` only when the marker has a `dir`. `action` is one of `none`, `off`, `no-consent`, `spare`, `installing` (provisional: the hook was stopped mid-install, mid-upgrade or mid-uninstall, and `step` says which), `installed`, `upgraded`, `uninstalled`, `busy` (another session holds the lock), `gave-up`, `failed`. `error` can be set with any action; readers show it whenever it is not empty, prefixed with `step` when that is set, except for `installing`, whose step names the operation; only `failed` reads as "failed at `step`". `surface` is empty when the hook failed before it could classify the CLI; readers check `failed` before `surface`.

## Install, upgrade, uninstall

All three take a lock first, print every step when run by hand, and roll back on any failure. The lock is an `flock` on `<root>/.souffleur.lock` beside `.souffleur.json` (on an SSH host `F.souffleur.lock`), so every process works on one lock per version directory whatever config directory it uses; it waits at most 5 seconds (or what is left of `install.Deadline`), `busy` otherwise. External tools run with a 2 minute limit, cut to `install.Deadline` when it is set.

**Installed** means: `.souffleur.json` exists, `claude.real` (`F.real`) exists, and `claude` (`F`) is not original-sized (at most 50 MB). A record beside an original-sized CLI, with or without `claude.real`, means the directory was put back under the record (Desktop, or another tool restoring it): not installed; install recovers it (below). A shim-sized `claude` with no `claude.real` is broken, whether or not `.souffleur.json` is there: Desktop cannot start it (the shim exits 127). Install fails at `check` and says to run `souffleur uninstall`; `status` and `doctor` report it as broken; uninstall restores the bundle from the backup (the one the record names, else `state/originals/<key>/`) when one verifies; without one it fails and says the version needs reinstalling from Desktop. A record or `claude.real` with no `claude` at all is broken the same way.

### macOS layout: re-signed real CLI

In `<root>/claude.app/Contents/MacOS/` (`<root>` is `.../claude-code/<version>/<hash>`). Both programs are signed and tried in `<root>/claude.staged/`, a plain directory, and the bundle stays as it was until the swap: macOS checks a notarized bundle as a whole at the first launch of anything in it, and one holding files its signature does not list is "damaged and can't be opened", a dialog the launch waits on. When sessions run from Desktop's fixed-path copy, the version directory's own CLI has never been launched, so the install would be that first launch.

1. **Check the original.** `claude` is a Mach-O file larger than 50 MB and is not signed ad hoc (`codesign -dv` reports a team identifier), and `claude.real` does not exist. A `claude.real` or a stale record beside an original-sized `claude` is a leftover: remove `claude.real` and the record first (recover).
2. **Back up.** If `state/originals/<key>/` exists and verifies against its manifest, keep it: it is Desktop's original, and when the live bundle differs from it, restore the bundle from it before going on. Otherwise clone the whole `claude.app` into `state/originals/<key>/claude.app` (`cp -c`, free on APFS; a plain copy when cloning fails) and write `manifest.json` with the sha256 of every file in the bundle. Verify the copy against the manifest. A verified backup of the same key is never deleted to make room for a different bundle.
3. **Entitlements.** `codesign -d --entitlements - --xml claude`.
4. **Stage the real CLI.** Clone `claude` to `claude.staged/claude.real` and sign it ad hoc with those entitlements, the hardened runtime and the identifier `claude.real` (`codesign -f -s - --options runtime --entitlements <file> -i claude.real`).
5. **Stage the shim.** Copy this binary to `claude.staged/claude`, mode 755, sign it the same way.
6. **Preflight.** Run `claude.staged/claude --version` with a 10 second limit; it must exit 0 and print a version. The staged shim finds `claude.real` beside it and execs it, so this tests both.
7. **Swap.** Rename `claude.staged/claude.real` to `claude.real`, then `claude.staged/claude` to `claude`, and remove `claude.staged/`. In this order a launch between the two renames still finds Desktop's CLI at `claude`.
8. **Seal.** Sign the bundle (`codesign -f -s - --options runtime --entitlements <file> claude.app`) and verify it (`codesign -v --deep --strict claude.app`).
9. **Record.** Write `<root>/.souffleur.json` (outside the bundle, so the seal is untouched) and append to `state/installs.jsonl`.

**Upgrade** replaces only the shim: steps 5 to 9, after a check that `claude.real` is there; for the preflight, `claude.staged/claude.real` is a hard link to it.

**Uninstall** restores from the backup named in `.souffleur.json` (else `state/originals/<key>/`): every file whose hash differs from the manifest is cloned back to a temporary name and renamed into place, files not in the manifest (`claude.real`, staged files) are removed, and the bundle is checked against the manifest. `.souffleur.json` and `state/heal/<key>.json` are removed last, and the backup after the check. A session already running keeps the inode it started with, so removing `claude.real` does not disturb it. When the backup does not verify but `claude.real` is there, uninstall falls back to the move-back below and says so; when neither works, the error names the backup directory to delete and says the version needs reinstalling from Desktop.

**Restoring never recreates a version directory.** Every restore (uninstall, rollback, recover) first checks that `<root>` still exists and creates missing directories inside the bundle with `Mkdir`, not `MkdirAll`: Desktop may delete an old version directory at any moment, and recreating it would leave an untracked 300 MB copy.

**Adopting an older install.** `claude.real` exists, `.souffleur.json` does not, and `claude` is shim-sized: an earlier tool with the same layout. Install upgrades its shim, records `layout: "resign-adopted"`, and prints a warning that the earlier tool's configuration is not read by souffleur. There is no byte-for-byte backup in that case, so uninstall moves `claude.real` back to `claude`, re-signs the bundle and says that the result is equivalent but not byte-identical. When `claude.real` exists and `claude` is original-sized, nothing was adopted: `claude.real` is a leftover and install starts fresh with a backup. Move-back accepts "already moved back" only when `claude` is original-sized.

**Rollback** on any failure after step 2 restores the backup the same way uninstall does and removes staged files; the error names the step.

### Linux layout: renamed real CLI (Desktop SSH host)

The Desktop app keeps one file per version in `$HOME/.claude/remote/ccd-cli/` on the remote host. Desktop's documentation says plugin hooks may be left out in SSH sessions, so on a remote host the hook cannot be relied on to install anything: the person runs `souffleur install` there once per Desktop version, and the hook only reports. For a file `F`: copy it to `F.real.staged` (mode kept), rename to `F.real`, copy this binary to `F.staged` with mode 755, preflight `F.staged --version` (through a temporary hard link `F.staged.real`), rename to `F`. The record goes to `F.souffleur.json`. `F.real` is byte-identical to the original, so uninstall renames it back.

### `.souffleur.json`

```json
{ "v": 1, "build": "0.1.0+3c91ecc", "layout": "resign", "installedAt": "2026-12-14T05:00:00Z",
  "original": { "sha256": "..." }, "backup": "/Users/.../.claude/souffleur/state/originals/2.1.345-e2e7c90ab5e3" }
```

It disappears with its version directory, so a Desktop update invalidates it without anyone cleaning up.

### Backups

`install.PruneBackups`, run by the hook in Desktop sessions only, keeps `state/originals/<key>/` and `<key>.partial/` while a `<version>/<hash>` directory of that key exists under Desktop's `claude-code` directory (with a CLI in it or not) or a target's `.souffleur.json` names the backup's path, and deletes it otherwise. It decides by key, never by a path a manifest recorded, so a moved home directory does not make a live version look gone. Any doubt keeps every backup: Desktop's directory missing or unreadable, or one of its version directories unreadable.

## The mod

1. `prompt.compose`: when `off` is absent and `prompt.md` has non-whitespace text, and the session is one a person works in, put the person's text in place of the engine's main body.
   1. **What is replaced.** The engine's body: the sections whose id is `lean_body`, `intro`, `system`, `doing_tasks`, `actions`, `tools` or `tone` (comparing the part of the id before any `:`, since the engine may suffix its ids). Plus any engine section listed in `drop-sections`. Everything else stays: the engine's session mechanics (`memory`, `env_info_simple`, `bg-session`, `context_management`, `session_guidance`, `brief`, `focus_mode`, and the rest) and every section another plugin added. An id counts as the engine's when the part before its first `:` is a known engine name (the list in `register.ts`, kept in step with the docs) or it has no `:`; otherwise it belongs to a plugin. The person's text is one section, `souffleur:body`, scope `session`; shared sections go before session sections, or the engine skips the hook.
   2. **Which sessions.** Swap when `e.surfaces` is not empty (terminal, background session, VS Code, and some Desktop sessions: Desktop 2.1.345 reports `["desktop"]` in some sessions and an empty list in others, every session started through the app's session API in the 2026-12-14 checks among them, so the fallback below carries real weight), or when `CLAUDE_CODE_ENTRYPOINT` is `claude-desktop` and this session's hook report says `surface: "desktop"` or `"ssh"` (older Desktop builds compose with empty surfaces; Desktop and VS Code always carry the `print` trait, so traits cannot tell them from `-p`). Pass through otherwise: `-p` runs have entrypoint `sdk-cli`, the Agent SDK `sdk-py` or `sdk-ts`; they have `--system-prompt` and `system_prompt` of their own. A `claude -p` started from a Desktop session's Bash tool inherits `claude-desktop`, but its hook report says `other`. Renders with the `teammate` trait (in-process teammates) pass through: a teammate's job comes from the prompt that spawned it. Teammates in tmux or iTerm panes run as their own terminal sessions and are swapped like any terminal session.
   3. **What it cannot reach.** Text added after compose: `--append-system-prompt` (which is where Desktop's appended block lands, hence the shim), MCP server instructions, the memory mechanics, output style instructions (sent as reminders), and everything when `--system-prompt`, an SDK string `systemPrompt` or `--agent` replaces the default prompt wholesale.
   4. **Record.** `state/compose/<session_id>.json` (the id from `$.session.id()` at the time of the call; it changes on `/clear`, resume and fork): entrypoint, surfaces, traits, model, the engine's section ids, the ids that were dropped and the plugin sections that were kept, the layout (`lean` when `lean_body` is present, `full` when `intro` is, `unknown` otherwise), and whether it swapped. Renders with the `teammate` or `analysis` trait do not write it (they are not what the session sends). It is rewritten when what compose saw changes or the file is gone.
2. `/souffleur` (registered last inside the `session.start` hook, without `isTerminalOnly`, so it works in Desktop and VS Code): `status`, `on`, `off`, `desktop on`, `desktop off`, `help` (an unknown subcommand prints the usage too). `desktop on` while `off` exists says the install waits until `/souffleur on`; `desktop off` restores even while off. `status` reports, for this session: whether compose ran (if the command runs and a request has gone out but compose never ran, a guard such as `sec-default@builtin` is the likely cause: it skips `prompt.compose` but not `command.run`), whether the body was swapped, in which layout, which plugin sections rode along (warning when one's id ends in `:body`, a second persona from another mod), the hook report (with `error` whenever set; `failed` checked before `surface`; the step of a provisional `installing` report as "stopped mid-install", "mid-upgrade" or "mid-uninstall"; the marker state in words, warning about another config directory only when `sameDir` is false), and the newest shim log lines. A missing record or report in a session that has composed or started says it was pruned, not that nothing ran. Switching a file off uses `$.fs.remove`, which exists from Claude Code 2.1.345; on older versions the command says which file to delete by hand.
3. The mod never starts processes and never makes network requests. Every host call is spelled literally (`$.env.get('HOME')`, never `$.env.get(name)`): the engine scans the module's calls and refuses to load one that uses `$` or its members as values.

## Packaging

1. `launch.sh` copies the binary for this platform into `${CLAUDE_PLUGIN_DATA}/<build>/`, or `<config directory>/bin/<build>/` when Claude Code does not set `CLAUDE_PLUGIN_DATA` (with neither, it exits without running the hook), and keeps that build plus the newest other one; it never deletes the build it is about to run and never creates a file where a build directory belongs (`touch -c`; a stray file there is removed).
2. `scripts/release.sh` builds and packages from a clean `git worktree` of `HEAD`, so uncommitted files can never change the zip whose sha256 goes into `marketplace.json`.
3. CI runs `go vet` and `go test -race` on macOS and Linux, `scripts/test-launch.sh` and `scripts/test-release.sh`; `scripts/test-manifest.sh` (the shape of `hooks/hooks.json`, which `claude plugin validate` does not check), `claude plugin validate` and `claude plugin test` with a pinned Claude Code from npm; a cross-build and packaging job; and shellcheck. The release workflow runs the same checks before it rebuilds, compares the sha256 and publishes. `scripts/package.sh` leaves tests and their `testdata/` out of the zip.
4. Windows is not supported: the hook command needs a POSIX `sh`, and Claude Code uses PowerShell for hooks on Windows without Git Bash.

## Compatibility rules

1. The config `schema` only grows. A breaking change bumps the marker protocol `v`; when `v` changes, `marker.State`, which the hook classifies every marker with (and the mod reads the result of in the report), accepts the previous `v` as well for one release, because a change applies from the next session on and there is always one session where a new hook meets an old shim.
2. A section layout the mod has not seen is still swapped, and `status` warns about it.
3. A change in the sha of Desktop's appended block (visible in `originals/`) is the earliest sign that the protocol between Desktop and the CLI moved.
