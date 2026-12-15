# Troubleshooting

By symptom. Most start from `/souffleur status` in the session in question; [verify.md](verify.md) explains its lines. `souffleur` below is the binary in the plugin's data directory, found as in [verify.md](verify.md#from-a-terminal).

## `/souffleur` does not exist

The mod is not loaded in this session.

1. The plugin is not installed or is disabled: `claude plugin install souffleur@souffleur`, or enable it under `/plugin`.
2. Claude Code is older than 2.1.332, the version the plugin declares.
3. The session was started with `--safe-mode` or `--bare`, `disableAllHooks` is set, or the folder is not trusted. Each keeps mods from loading.
4. Managed settings, an organization's policy, set `allowManagedModsOnly` or `allowManagedHooksOnly`: only managed mods or hooks load, and souffleur's is neither.

`/souffleur failed (<kind>): <message>` means the command itself threw; that is a bug, worth an issue with the message.

## The `Prompt` line

**`prompt.compose never ran in this session, although /souffleur did`.** A request went out from this process and the mod's compose hook did not run, while its command did. A guard skips user mods' `prompt.compose` but not their commands: `sec-default@builtin` does this after a Team or Enterprise `/login`, or when the machine has managed settings or `managed-mcp.json`, and `/plugin` notes it. The body cannot be swapped on that machine. The shim is installed by a command hook, which the guard does not stop.

**`not composed yet; no request has gone out in this session`.** Not a fault: the record is written at the first request, and after `/clear` the session has a new id. Send a message and run status again.

**`composed, but the record was pruned since`.** Not a fault: more than 200 newer sessions have written records since; the next request writes it again. **`composed, but the record could not be written (…)`** names why; the swap itself is unaffected.

**`not swapped: …`**

| Message | Do |
| :- | :- |
| `souffleur is off` | `/souffleur on` |
| `prompt.md is missing` | create `<config>/prompt.md` |
| `prompt.md holds only whitespace` | write something in it |
| `prompt.md could not be read` | fix it: it must be a regular file of at most 4 MiB that you can read. The transcript also has a notice with the error. Start a new session |
| `SOUFFLEUR_DIR is not an absolute path and HOME is not set` | set `HOME`, or an absolute `SOUFFLEUR_DIR`, for the process that starts Claude Code |
| `-p runs and Agent SDK sessions bring their own system prompt (entrypoint …)` | by design: use `--system-prompt` or `system_prompt` |
| `… (entrypoint claude-desktop, but CLAUDECODE is set in this CLI's environment, as Claude Code sets it for the commands a session runs: a claude started inside another session, such as a claude -p from a Desktop session's Bash tool)` | by design. A Desktop session of your own should not get it, since Desktop starts its CLI without `CLAUDECODE`; if one does, look for `CLAUDECODE` in the environment Desktop was started with |
| `… (entrypoint claude-desktop, but this session's hook report says its CLI is not the Desktop app's: a claude that inherited the entrypoint)` | by design: `CLAUDECODE` was not set, and the hook's report, the second signal, says this CLI is not Desktop's. The wording differs a little when the record was written by another process for the same session id (a resumed session) |
| `not swapped, by an earlier souffleur build that passed a Desktop session … through …` | an old record written by a previous souffleur, shown before this process has composed for the session (a resumed session, say). The mod no longer needs the hook's report to swap a Desktop session; send a message, which writes a new record, and run status again |
| `a teammate keeps the prompt its lead spawned it with` | by design |

**`the compose record could not be read`.** The record is written in place and was caught half written. Run status again.

**`Also dropped (drop-sections): …`** lists the sections of the engine, the part of Claude Code that assembles the system prompt, that `drop-sections` took out besides the body. Ids match exactly, one per line: a line that names no section this session composed has no effect, and the record's `sections` lists what it did compose. An id with a `:` in it belongs to another plugin and is never dropped, even when `drop-sections` lists it; status warns under the `drop-sections` line about a line that can never match for that reason.

**`Sections other plugins added, sent with it: …`** lists what goes out next to your `prompt.md`. **`Warning: <id> looks like another mod's prompt body, so two bodies go out`**: another mod replaces the body too, and both texts are sent. Disable one of them.

**`Warning: Claude Code composed a layout souffleur does not know`.** A layout is the shape of the engine's body: `lean`, the short one, has the one section `lean_body`, and `full` has six, `intro` to `tone`. Here the engine's sections include neither `lean_body` nor `intro`. `prompt.md` was still swapped in and every other section kept; but if the engine renamed its body sections, the renamed ones are kept as well and go out next to your text. Compare the listed sections with a transcript from before the update, add the new body ids to `drop-sections` for now, spelled as the record's `sections` lists them, and look for a souffleur update.

**`This session: Claude Code gave no usable session id`.** The id did not match `[A-Za-z0-9_-]{1,128}`, so no record is written under it. The swap itself is unaffected; check the transcript.

## The `Hook` line

**`no report for this session`.** The SessionStart hook did not run, or ran without writing:

1. Plugin hooks are off (`disableAllHooks`), managed settings allow only managed hooks (`allowManagedHooksOnly`), or Desktop left them out of an SSH session. In the one SSH session checked, the hook did run on the host.
2. No binary for this platform, or no readable `dist/BUILD`: `launch.sh` exits quietly on anything but macOS and Linux on arm64 or amd64, and when it cannot read the build.
3. `launch.sh` could not copy the binary into the plugin's data directory (read-only, full), or Claude Code gave it no `CLAUDE_PLUGIN_DATA` and there is neither `HOME` nor an absolute `SOUFFLEUR_DIR`.
4. The hook could not write `state/sessions/` in the config directory.
5. Claude Code stopped the hook before it had written anything.

**`the report for this session was pruned`.** `state/sessions` holds the newest 200 reports, none of them more than a minute older than this session, and this session's is not among them: newer sessions pushed it out. Not a fault.

**`ran; this CLI is not the Desktop app's, so there is nothing to install`.** Expected in the terminal, background sessions, VS Code and JetBrains. In a Desktop session it means the CLI's path matched neither `~/Library/Application Support/Claude/claude-code/<version>/<hash>/claude.app/Contents/MacOS/claude` nor one of the copies Desktop makes of its CLI, `~/Library/Application Support/Claude/claude-code-fixed/<a or b>/claude.app/Contents/MacOS/claude`, which the hook matches to their version directory by `Info.plist`; a copy of a version directory anywhere else does not count. Check the `cli` field in `state/sessions/<id>.json`.

**`Desktop CLI <key>: <what the hook did>`.** The report's `action`:

| Action | Status says | Do |
| :- | :- | :- |
| `none` | nothing to do | nothing, unless an error line follows (below). It is also what the hook reports when it meant to install or upgrade and another session reached the version directory first: after waiting for the lock it found the directory changed since it looked, and left it as it was. That writes nothing to `state/installs.jsonl`; the directory may hold another build than this hook's, and the next session's hook decides again by the usual rule (`souffleur install` puts in the build you want) |
| `none` | left alone | this CLI runs a shim whose marker protocol or config schema the running souffleur does not know: update the plugin, or replace the shim with `souffleur install` |
| `off` | souffleur is off, so the hook installs and upgrades nothing | `/souffleur on` when you want it back. A pending `/souffleur desktop off` still restores |
| `no-consent` | the shim is not installed because Desktop is not opted in | `/souffleur desktop on`, if you want the appended block replaced |
| `spare` | this session started before the shim was installed | nothing; the next session runs through it. Quitting and reopening Desktop replaces the spare. If every session of one version reports `spare`, Desktop no longer falls back to the version directory when its own copy of the CLI fails the signature check, and the shim never takes effect there (Desktop's `main.log` says "Starting it from the install" when it does fall back; [Things that will bite you](../README.md#things-that-will-bite-you) has the background) |
| `installing` | the hook was stopped mid-install (or mid-upgrade, mid-uninstall) | Claude Code killed the hook before it finished what the line names. The next Desktop session tries again, and an interrupted install is recovered from its backup |
| `installed` | installed the shim | nothing; this session runs without the shim but already has your body, and the appended block follows from the next session on |
| `upgraded` | upgraded the shim | nothing; later sessions run the new build |
| `uninstalled` | restored the CLI of this Desktop version | nothing; `uninstall` is deleted once no version holds a shim |
| `busy` | another session held the install lock | nothing; the next session tries again |
| `gave-up` | stopped trying to install into this Desktop version | read the error line, below |
| `failed` | failed at `<step>`: `<error>` | by step, below |

The error line under it, when there is one:

| Error | Meaning | Do |
| :- | :- | :- |
| `installed build X, not upgraded: Desktop is not opted in` | an older shim of ours is installed and `consent` is gone | `/souffleur desktop on` to upgrade it, or `/souffleur desktop off` to remove it |
| `installed build X is newer than this build Y; the hook leaves it alone` | a newer souffleur installed it | update the plugin |
| `installed build X has the same version as this build Y, from another commit; the hook does not replace it, …` | two builds of one version (a development checkout and the release, say); the hook upgrades only to a strictly newer version, so two plugin copies cannot replace each other's shim at every session | run `souffleur install` with the build you want, or leave it |
| `the shim speaks marker protocol v=…`, `the shim (build …) understands config schema …` | as `left alone` above | update the plugin; for the marker protocol, `souffleur install` replacing the shim works too |
| `<config>/schema does not hold a config schema this build understands` | a newer souffleur wrote `schema`, or it is a regular file holding something that is not one integer (a directory or a FIFO there reads as missing, that is 1) | update the plugin, or fix the file |
| `installing the shim into <key> failed N times in a row at step S with the CLI file unchanged, so the hook stopped trying` | back-off: the same step failed three times against a CLI file of the same size, and by the same souffleur build. A new build counts from zero, so an updated plugin tries again by itself; a heal file written before it recorded the build counts as another build | look at `state/installs.jsonl` for the failures, fix the cause, then `/souffleur desktop on` or delete the heal file the message names |
| `<key> needed a third fresh install within 7 days of the first (…); something keeps undoing it` | the give-up rule: something keeps putting Desktop's files back, Desktop verifying its files for example | delete the heal file the message names, or `/souffleur desktop on`, to let the hook try again. If it keeps happening, `/souffleur desktop off` stops the attempts |
| `the shim reads another config directory than this hook (…)` | `SOUFFLEUR_DIR` differs between Desktop's environment and Claude Code's: the shim reads one directory, the mod and hook another | set it where Desktop starts (`launchctl setenv`, then reopen Desktop), or nowhere |
| `could not record …` | the hook could not write `state/heal/<key>.json` | check that the config directory is writable; the back-off and give-up rules cannot count without it |
| `this CLI is one of Desktop's fixed-path copies, and the version directory it was copied from is gone; there is nothing to install into` | Desktop started this session from a copy in `claude-code-fixed/a` or `claude-code-fixed/b`, and the hook found no directory under `claude-code/` to match it to: Desktop removed that version, or the copy's `Info.plist` fits no directory (or, for two builds of one version, no directory holds the same program). The hook installed nothing | nothing for a removed version. Otherwise run `souffleur install` with the version directory's path |

**`Desktop over SSH CLI <name>: …`.** On an SSH host the hook only reports: `nothing to do` when this CLI runs through a shim, `the shim is not installed on this host; run souffleur install there` when it does not.

## `failed at <step>`

A failed install or upgrade rolls back: the version directory is as it was. An upgrade that failed before its swap leaves the installed shim in place (the rollback says `the installed shim stays`); one that failed after its swap goes back to Desktop's original CLI. When Desktop has deleted the version directory meanwhile, the run says `the version directory is gone (Desktop removed this version)`, creates nothing, and leaves the backup for pruning (`nothing to undo`, for an upgrade). A failed uninstall keeps the backup for the next try. The error carries the failing tool's own output, and for the hook the tail of the installer's step-by-step output after `--- output ---`. `state/installs.jsonl` keeps every failure with its step.

Stages the hook itself names:

| Step | Meaning | Do |
| :- | :- | :- |
| `find-cli` | the process table could not be read up to a process that is not a shell (`/bin/ps` failed or took over 2 seconds, the parent exited) | usually transient; the next session tries again |
| `self` | the binary could not find its own path | reinstall the plugin |
| `install`, `upgrade`, `uninstall` | an error without a step of its own | read the error |
| `remove-uninstall-file` | every version is restored, but `uninstall` could not be deleted | delete it by hand |
| `start`, `classify`, `inspect`, `give-up-rule`, `discover` | the error starts with `panic:` | a bug: open an issue with the report |

Steps of the install itself, also printed by `souffleur install` and `uninstall`, each with its duration:

| Step | Meaning | Do |
| :- | :- | :- |
| `lock` | `<root>/.souffleur.lock` (`F.souffleur.lock` on an SSH host) could not be created or locked; `… is gone (Desktop may have removed this version)` when the version directory no longer exists | nothing for a removed version; otherwise check the directory's permissions |
| `recover` | an unfinished install of ours, a stale record, or a leftover `claude.real` was found, and cleaning it up (restoring the bundle from its backup) failed | `souffleur doctor`, then `souffleur uninstall` |
| `check` | the binary to install is missing; `claude` is not a Mach-O file over 50 MB (ELF or Mach-O on an SSH host); `claude.real` already exists; `claude` is signed ad hoc, without a team identifier; leftovers could not be removed; or the directory is broken (`claude` missing beside `claude.real`, or `claude.real` missing beside a shim-sized `claude`, with or without a record). Nothing was changed | an ad hoc or small `claude` is another tool's work: put Desktop's file back first (a Desktop update brings a signed copy). For a broken directory, `souffleur uninstall` |
| `backup` | cloning `claude.app` into `state/originals/<key>/` failed, or the copy did not match the manifest. Nothing in the bundle was changed | free disk space. Cloning is free only on the same APFS volume; with `$SOUFFLEUR_DIR` elsewhere it is a full 300 MB copy |
| `entitlements` | `codesign -d --entitlements` failed; an unsigned CLI is refused | check that `/usr/bin/codesign` works; an unsigned `claude` was not Desktop's |
| `stage-real` | cloning or re-signing `claude.real` failed (on an SSH host: copying it, or the copy's sha256 differed), or the version directory was gone by then. Staging creates only `claude.staged`, never the version directory itself | read codesign's output in the error. For a removed version, nothing: the error names the missing directory |
| `stage-shim` | copying or signing the shim failed | same |
| `preflight` | `claude.staged/claude --version` did not exit 0 and print a version within 10 seconds | the error has its output. Killed by a signal most likely means macOS refused the re-signed CLI on this Desktop version; open an issue with the output |
| `swap` | the rename into place failed | `Operation not permitted` means App Management: see below |
| `seal` | signing `claude.app` or `codesign -v --deep --strict` failed | read codesign's output |
| `record` | `.souffleur.json` could not be written | check permissions on the version directory |
| `restore` | uninstall could not restore the bundle: no verified backup and no `claude.real` to move back, a file could not be written, or the result still differs from the backup | the error names the way out: usually delete the damaged backup it names and reinstall that version from Desktop. `souffleur doctor` says what differs |
| `verify` | SSH host: after renaming `F.real` back, its sha256 is not the recorded original's | the original was changed while installed; delete `F`, and Desktop uploads it again on its next connection |

Anything that runs out of the hook's 25 seconds says `stopped: the time this run was given ran out` and rolls back. When a rollback itself fails, the error says `rollback failed: …` and names what is left (`the backup stays in …`); `souffleur uninstall` finishes from there.

## The `Shim` line

Shown only for Desktop and SSH-host CLIs.

**`not in use for this session`.** This CLI did not start through a shim:

1. Desktop is not opted in (`no-consent`), or this is the session that installed it (`installed`).
2. Desktop's prewarmed spare started before the install (`spare`). The next session runs through it; if none ever does, see the `spare` row above.
3. Desktop updated its CLI: a new version directory has no shim until a session from it runs its hook.

**`not in use; the marker in this CLI's environment was inherited from the process that started it`.** The marker's `pid` is not this CLI's, or the marker is not one the hook can parse: something started this CLI from inside a session that runs through a shim. Expected for nested sessions.

**A line saying that a shim with an unknown marker protocol or config schema runs this session, and that souffleur leaves it alone.** The marker comes from a protocol or config schema that the running souffleur does not know: the shim was installed by a newer souffleur than the plugin running now, or by an older one. Update the plugin, or run `souffleur install` to replace the shim, so that both speak the same protocol.

**`build X, mode M (why)`**, followed by:

1. `; the plugin is at Y`: the shim in this version directory is another build than the plugin's. With `consent`, this session's hook has already upgraded it if it was older; sessions started afterwards run the plugin's build.
2. `; it reads another config directory than this session`: `SOUFFLEUR_DIR` reaches the shim only from the environment Desktop starts with. See the hook's error line above. A shim older than the marker's `dir` key leaves the question open, and nothing is said.

**`mode passthrough (<why>)`.** The shim exec'd the real CLI without rewriting:

| `why` | Meaning | Do |
| :- | :- | :- |
| `off` | `off` existed when the CLI started | `/souffleur on` |
| `no-config` | the config directory does not exist; the shim never creates it | create it (on an SSH host, `mkdir -p ~/.claude/souffleur`) |
| `schema` | `schema` is a regular file holding a number above 1, or text that is not one integer | a newer souffleur wrote it: update, or fix the file |
| `not-stream` | the CLI was not started as a stream-json session | expected for `--version` and subcommands. For a Desktop session it means Desktop starts its CLI in a way the shim does not recognise, and `/souffleur status` warns about it; look for an update or open an issue |
| `args-env-unparsed` | Desktop passed `--args-from-env`, and `CLAUDE_CODE_ARGS_FROM_ENV` does not hold a JSON list of strings | the CLI itself refuses to start then; if it did start, Desktop uses a newer format: look for an update or open an issue |
| `spawn-failed` | the filter could not be started, or its pipe could not become stdin; the real CLI was exec'd with Desktop's stdin | `shim.log` has the errno, `shim.jsonl` the error; `souffleur doctor` |

`mode rewrite (ok)` with the block still Desktop's: see the next section.

## The appended block is still Desktop's

The shim line says `rewrite (ok)` but the transcript's last block is Desktop's text:

1. `append.md` is missing: `shim.log` says `passthrough (no append.md)`.
2. `append.md` is not valid UTF-8, not a regular file, larger than 4 MiB, or cannot be read: the shim treats it as missing.
3. `off` was created after this CLI started: `shim.log` says `claim_session passthrough (off)`, and the record lists it under `passed`. The marker still says `rewrite`, because it was set when the CLI started.
4. The session started before you saved `append.md`.

## An edit does not show up

Changes apply to new sessions. A session keeps the system prompt it recorded at its first request until its next compaction, which also means that after an edit to `off`, `prompt.md` or `drop-sections` in the middle of a session, `/souffleur status` reports the newest compose while the open thread keeps sending the old prompt; the transcript's `prompt_snapshot` shows which. `append.md` and `drop-servers` reach the next Desktop session; a newly created `subagent-append.md` the next new CLI process.

**`websearch.md` is not in front of the query.** This one needs no new session: the file is read at every `WebSearch` call. The text goes in front of the query only when all of these hold:

1. The file exists and holds more than whitespace (a BOM and the whitespace around the text are dropped), and `off` does not exist. `/souffleur status` has a `websearch.md` line while the file exists, and says there when `off` keeps it from applying.
2. The query itself is not blank; a blank query goes on as it came.
3. The query does not already start with that text and a blank line.
4. The tool is the built-in `WebSearch`. A search tool of an MCP server is not touched.

When the text arrives twice, or squeezed into one line, another `PreToolUse` hook is changing the query too: it sees the query after the mod has put the text in front, so a hook that adds the same text, or that collapses whitespace, works on the joined string. The text travels with the query to the search model, so it also shows at the start of the results (`Web search results for query: "…"`) and in the permission prompt. Keep the file short: a `WebSearch` result is cut at 100,000 characters, and the file has no length limit of its own beyond the 4 MiB every config file has.

## `/souffleur on` or `desktop off` says a file could not be deleted

Claude Code before 2.1.345 has no `$.fs.remove` for mods. Run the `rm` command the message prints. `/souffleur off`, and `desktop on` when nothing is pending, only create files and work everywhere; `desktop on` that needs to delete a pending `uninstall` or the hook's heal files prints the `rm` for those.

## The CLI exits 127 at once

`souffleur: the real Claude Code CLI is missing beside <path>; reinstall this Desktop version or run souffleur uninstall` on the CLI's stderr: the shim is in place but `claude.real` is gone, so the shim does what a missing executable does. `souffleur status` and `doctor` call that version directory broken, with or without its `.souffleur.json`, and `souffleur uninstall` restores it from its backup; if there is none, delete the version directory and let Desktop download it again. `souffleur: exec <path>: …` with the same status means `claude.real` is there but could not be started (its permissions, say). The only record of that is a line in `shim.log`: the session's record in `shim.jsonl` looks like a normal one, `mode` `rewrite`, `why` `ok`, `end` `parent gone`.

## `souffleur install` says macOS refused to write

Changing Desktop's files needs the App Management permission. Allow the terminal app under System Settings › Privacy & Security › App Management, or let the hook do it from a Desktop session (`/souffleur desktop on`, then open a new session). A launchd job cannot do it.

## `souffleur install: no Desktop CLI found`

Nothing under `~/Library/Application Support/Claude/claude-code/` on macOS, or `~/.claude/remote/ccd-cli/` on Linux. Open a Desktop session (or, on an SSH host, connect from Desktop) first, or pass the path: a `~/Library/Application Support/Claude/claude-code/<version>/<hash>` directory, its `claude.app` or `claude.app/Contents/MacOS`, or a file in `~/.claude/remote/ccd-cli/`. A copy of a version directory anywhere else is not a Desktop CLI: the hook's housekeeping keeps backups only for version directories under Desktop's own. (A copy Desktop made in `claude-code-fixed` counts as the version directory it was made from.)

## `souffleur uninstall` says the next Desktop session installs the shim again

`consent` still exists, so the hook reinstalls at the next Desktop session. Run `/souffleur desktop off` as well.

## `/souffleur desktop off` leaves an old version installed

The hook restores the version directory its own session runs from. A version directory no session runs from any more keeps its shim until `souffleur uninstall` runs or Desktop deletes the directory, and `uninstall` stays until then. A directory whose original Desktop already put back is not in effect and is left as it is; `souffleur uninstall` removes its leftover `claude.real`, record and backup.

## macOS asks for folder access again

The re-signed CLI is a different signature to macOS, which may ask again the first time a new session opens a protected folder such as Desktop or Documents. Allow it once.

## Desktop sessions misbehave after an install

1. `/souffleur off` (or `touch <config>/off`) makes the shim exec the real CLI with nothing rewritten, and makes a running filter forward every line unchanged; start a new session.
2. If that is not enough, the re-signed CLI is the suspect: `souffleur uninstall` (needs App Management in a terminal) restores Desktop's files, byte for byte where a verified backup exists, and for a shim an earlier tool installed by moving `claude.real` back and re-signing; or `/souffleur desktop off` lets each version's next session restore itself.
3. `souffleur doctor` reports what it finds.

## Desktop's block changed

A new `originals/<sha12>.md` appears when Desktop sends a block it has not sent before. Your `append.md` does not follow. Diff `originals/latest.md` with the original you based your text on, and carry over what matters.

## The plugin is uninstalled but Desktop still uses `append.md`

The shim lives in Desktop's version directory, and `claude plugin uninstall` deleted the data directory holding the binary. Either:

1. Take `dist/souffleur-darwin-<arch>` from the release zip, rename it `souffleur` (under another name it acts as a shim that lost its CLI), and run `souffleur uninstall` in a terminal with App Management.
2. Or `touch ~/.claude/souffleur/off`, or delete the config directory: the shim then passes everything through. Desktop's next CLI update replaces the version directory anyway.

## `souffleur doctor` problems

| Problem | Do |
| :- | :- |
| `lock <path> held by pid <n> since …; that process looks stuck` | held over a minute; an install takes seconds. Find the process; the kernel drops the lock when it exits |
| `installed build X differs from this binary's Y; run souffleur install to upgrade` | `souffleur install`, or let the next session's hook upgrade |
| `installed by an earlier tool (no .souffleur.json); run souffleur install to adopt it` | `souffleur install` adopts it; its uninstall will move `claude.real` back and re-sign, not restore byte for byte |
| `the shim is not in effect: …; souffleur install recovers it, souffleur uninstall cleans up` | Desktop or another tool put the original back. Either command |
| `… Desktop cannot start this CLI; run souffleur uninstall` | the directory is broken; `souffleur uninstall` |
| `leftover from an interrupted run: …` | a `claude.staged` beside the bundle, where an install signs and tries its two programs, was left by a run that was killed. `souffleur install` removes it; so does `souffleur uninstall`, with or without a path, including for a version directory whose CLI is clean |
| `signature: …` | the bundle or `claude.real` fails `codesign -v`; `souffleur uninstall`, then install again |
| `no backup in …: uninstall can only move claude.real back, not restore byte for byte` | the backup was deleted; uninstall still works, without byte-for-byte restore |
| `F.real has sha256 X, the record says the original had Y` | SSH host: the original changed while installed |
| `backup … does not match its manifest: …` | uninstall will not restore from it and moves `claude.real` back instead. Delete the backup directory it names; the next install takes a fresh one |
| `backup <key>: …; delete … if nothing needs it` | a backup whose manifest cannot be read |
| `unfinished backup …` | an interrupted backup; the next install of that version replaces it, or the next Desktop session's housekeeping deletes it once the version is gone |

`note: … the next install or uninstall removes it` (a lock file left by a run that was stopped) and `note: backup <key> belongs to a version directory that is gone` are not problems: the next run removes the one, the hook's housekeeping in Desktop sessions the other.
