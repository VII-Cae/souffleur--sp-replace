# Verify

Three sources, in order of authority: the transcript, which holds what was sent; souffleur's own records, which say what it decided; `/souffleur status`, which reads those records for the current session. The model's own account is not one of them.

## The transcript

Every session writes `~/.claude/projects/<project folder>/<session id>.jsonl`, where the project folder is named after the working directory with each `/` and `.` turned into `-` (`/Users/you/project` becomes `-Users-you-project`, and `/Users/you/.config/app` becomes `-Users-you--config-app`; a space becomes `-` too). Desktop Code sessions write there too. `/souffleur status` prints the session id, and `ls ~/.claude/projects/*/<session id>.jsonl` finds the file from it without working the folder name out.

The CLI records the system prompt at the session's first request as an attachment of type `prompt_snapshot`. Its `systemPrompt` array holds the system prompt in pieces. In the request itself the host's appended block is joined to the end of the last system block (in the CLI 2.1.345 checked, after its `<total_tokens>…</total_tokens>` line) and is not a block of its own; only the snapshot lists it apart. The snapshot leaves out the billing header, the identity line and what the server adds. List the pieces:

```
jq -rn 'first(inputs | select(.type == "attachment" and .attachment.type == "prompt_snapshot"))
        | .attachment.systemPrompt | to_entries[] | "\(.key)  \(.value | length)  \(.value[0:60] | gsub("\n"; " "))"' \
  ~/.claude/projects/<project folder>/<session id>.jsonl
```

Without `jq`:

```
python3 -c 'import sys, json
for line in open(sys.argv[1]):
    a = json.loads(line).get("attachment")
    if isinstance(a, dict) and a.get("type") == "prompt_snapshot":
        for i, s in enumerate(a["systemPrompt"]): print(i, len(s), repr(s[:60]))
        break' ~/.claude/projects/<project folder>/<session id>.jsonl
```

A swapped Desktop session looks like this:

```
0  <length of prompt.md>  <the first line of prompt.md>
1  <n>  # Memory  You have a persistent file-based memory at …
2  <n>  # Environment  - …
…  <the engine's other session sections, when the session has them>
n  <length of append.md>  <the first line of append.md>
```

1. Your `prompt.md` comes first, unless a shared section goes ahead of it. A shared section (`scope: "shared"`) is the same in every session and sits before the cache boundary; the engine, the part of Claude Code that assembles the system prompt, and other plugins can add them, and they always precede session ones.
2. `# Memory`, `# Environment` and the engine's other sections are kept on purpose; only the body, and what `drop-sections` lists, is left out.
3. In Desktop the last block is the appended one: your `append.md`, followed by any forked-session or started-by-another-session section Desktop sent. Without the shim it is Desktop's own block. In VS Code it is the extension's block.
4. Without the swap, the engine's own body comes first.

A session keeps the prompt it recorded until its next compaction; a later snapshot in the same file reflects any change made since.

## `/souffleur status`

Works in the terminal, VS Code and Desktop. For example, in a Desktop session that went through the shim:

```
souffleur 0.1.0+3c91ecc
Config: /Users/you/.claude/souffleur
Switch: on
prompt.md: 1024 characters
append.md: 302 characters, replacing the block Desktop appends
Desktop: opted in

This session: 9b1c…
Prompt: swapped in; layout lean, model claude-…
Hook: Desktop CLI 2.1.345-e2e7c90ab5e3: nothing to do
Shim: build 0.1.0+3c91ecc, mode rewrite (ok)

Shim log (/Users/you/.claude/souffleur/log/shim.log), newest lines:
  2026-12-14T05:00:01Z [41210] env CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT not added (no subagent-append.md)
  2026-12-14T05:00:01Z [41210] start filter=41211 cwd=/Users/you/project
  2026-12-14T05:00:02Z [41211] claim_session.append_system_prompt 27975ch sha=… replaced -> 302ch sha=…
```

The first two log lines come from the shim, under the pid the CLI keeps; the third from its filter, under the filter's own pid.

Line by line:

| Line | Comes from | Says |
| :- | :- | :- |
| `souffleur <build>` | the plugin's `dist/BUILD` | the build the plugin carries |
| `Config` | `$SOUFFLEUR_DIR` or `$HOME` | where every file below is |
| `Switch` | `off` | on, or off and how to switch back |
| `prompt.md`, `append.md` | the files | their size, or that they are missing, blank or unreadable and what that means; for `append.md`, also that it is not in effect while `off` exists |
| `drop-sections` | the file, shown only when there is one | the ids it lists, or that it cannot be read |
| `websearch.md` | the file, shown only when there is one | its size and that it is put before each `WebSearch` query; that it is blank or unreadable, so queries are left as they are; while `off` exists, that queries stay as they are until `/souffleur on` |
| `Desktop` | `consent`, `uninstall`, `off` | opted in, opted in but waiting for `/souffleur on`, not opted in, or opting out |
| `This session` | `$.session.id()` | the id that names the records below and the transcript |
| `Prompt` | `state/compose/<id>.json`, the record of the most recent compose | swapped in, or why not; the layout (`lean` is the short prompt with one body section, `full` the long one) and the model. Under it: sections `drop-sections` also left out, sections other plugins sent along (with a warning for one whose id ends in `:body`, a second prompt body), and a warning for an unknown layout |
| `Hook` | `state/sessions/<id>.json` | what the hook decided for this CLI, where it failed, or, for a provisional report, the install, upgrade or uninstall it was stopped in; the report's `error` on the next line whenever it is set, after its `step` |
| `Shim` | the same report's `marker`, Desktop and SSH CLIs only | whether this CLI runs through the shim, its build, `mode` and `why`; when the shim's build differs from the plugin's; when it reads another config directory (only when the report's `sameDir` is false) |
| `Shim log` | the last 64 KiB of `log/shim.log` | the newest five lines |

The `Prompt` line reports the most recent compose in this process. A thread that is already open keeps the system prompt it recorded at its first request until its next compaction, so after `off`, `prompt.md` or `drop-sections` changed in the middle of a session, what status says and what the thread sends can differ; when two composes in one process came out differently, status adds a line saying so. The `prompt_snapshot` in the transcript is the evidence for what went out.

The `Prompt` line has states that are not faults: `not composed yet` before the first request of a session (or of a new id after `/clear`), and `composed, but the record was pruned since` in a long session. And one that is: `prompt.compose never ran in this session, although /souffleur did` means a request has gone out from this process without the mod's compose hook running, which is what a guard such as `sec-default@builtin` does. Every message is listed in [troubleshooting.md](troubleshooting.md).

## The records

All under the config directory (`$SOUFFLEUR_DIR` when it is absolute, else `~/.claude/souffleur`):

1. `state/sessions/<session id>.json`, the hook's report: `v`, `at`, `build`, `source`, `surface` (`desktop`, `ssh`, `other`, or empty when the hook failed first), `cli` (the executable path it found), `key` (the version directory), `marker` (`present`, `state`, `valid`, `v`, `schema`, `pid`, `build`, `mode`, `why`, and `sameDir` when the marker has a `dir`), `action`, `step`, `error`, `ms`. [how-it-works.md](how-it-works.md#6-the-hook) explains each value. 200 are kept: this session's and the newest 199 others.
2. `state/compose/<session id>.json`, the mod's record: `entrypoint`, `surfaces`, `traits`, `model`, `sections` (every id the engine composed), `dropped`, `pluginSections`, `layout`, `swapped`, `why` (`ok`, `off`, `no-config-dir`, `teammate`, `headless`, `no-prompt`, `blank-prompt` or `unreadable-prompt`; a record written by a previous souffleur can say `no-report` instead, which status explains). 200 are kept, as for the reports.
3. `state/installs.jsonl`, one line per install, upgrade, uninstall or failure: `at`, `op`, `action`, `kind`, `key`, `exe`, `build`, `layout`, `step`, `error`, `ms`.
4. `state/heal/<key>.json`, the hook's back-off and give-up state for one Desktop version: `step`, `failures`, `size` (the CLI file's) and `build` (the souffleur build) of the last failed attempts, `failedAt`, `freshInstalls` (the times of the last two fresh installs), `at`. The back-off counts failures at one step against one CLI file by one souffleur build; a new build counts from zero, and a file without `build` is taken for another build. Deleting it lets the hook try again; `/souffleur desktop on` deletes them all.
5. `state/originals/<key>/`, the byte-for-byte backup of one Desktop version's `claude.app`, with `manifest.json`.
6. `log/shim.log`, one line per decision of every shim and filter: `<time> [<pid>] <message>`.
7. `log/shim.jsonl`, one record per shim, written by the shim just before it execs on a passthrough path, and by the filter when it ends on the rewrite path (so a running session's record appears when the session's CLI is gone): `v`, `at`, `ms`, `build`, `pid` (the CLI's), `dir` (the config directory read), `real`, `mode`, `why`, `error` (with `spawn-failed`), `gate` (`added`, `already-set`, `not-added`), `filter` (its pid), `end` (`stdin closed`, `pipe broken`, `parent gone`), and which fields Desktop sent (`present`), which were `replaced`, `removed` or `dropped`, the sha of each original (`originals`), and `passed`, the control requests forwarded unchanged because `off` or `schema` said so when they came. The type is `shim.Record` in `internal/shim/logs.go`.
8. `originals/`, what Desktop sent before rewriting: `<sha12>.md` per distinct block, `latest.md` for the newest, `subagent-…` for the subagent field.
9. `<version directory>/.souffleur.json` beside each installed Desktop CLI (`F.souffleur.json` on an SSH host): `v`, `build`, `layout`, `installedAt`, the original's `sha256`, the `backup` path.

`shim.log` messages:

| Message | Meaning |
| :- | :- |
| `env CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1 added`, `not added (…)`, `already set (=…)` | the subagent gate, decided when the CLI starts |
| `start filter=<pid> cwd=<dir>` | rewriting: the filter started, and the shim is about to exec the real CLI |
| `<subtype>.<field> <n>ch sha=<sha> replaced -> <n>ch sha=<sha>` | the appended block replaced; `carried [...]` lists the session sections kept |
| `… removed` | `append.md` is blank and nothing was carried over |
| `… passthrough (no append.md)` | no usable `append.md`: the block went through, the original was saved |
| `initialize.appendSubagentSystemPrompt set …`, `… replaced -> …`, `… passthrough (…)` | the subagent field |
| `<subtype>.<field> dropped [...]` | servers removed by `drop-servers` |
| `<subtype> passthrough (off)`, `(schema)` | `off` existed, or `schema` was not one the shim reads, when this control request came; it went out as Desktop sent it |
| `<subtype> serialize failed, passthrough` | the rewritten line could not be encoded; the original went through |
| `spawn failed (<errno>), exec instead` | the filter could not be started; the real CLI was exec'd with Desktop's stdin |
| `dup stdin failed (<errno>)` | the filter's pipe could not become stdin; the filter was killed and the real CLI exec'd with Desktop's stdin |
| `exec <path> failed (<errno>)` | the real CLI could not be exec'd; the shim exited 127 |
| `end: stdin closed`, `end: pipe broken`, `end: parent gone` | why the filter stopped: Desktop closed stdin, the CLI stopped reading, or the CLI exited |

A passthrough path (`not-stream`, `args-env-unparsed`, `no-config`, `off`, `schema`) writes no `shim.log` line; its record in `shim.jsonl` and the marker say what happened.

## From a terminal

The binary is in the plugin's data directory once a session has started. Claude Code names that directory after the plugin's id: `~/.claude/plugins/data/souffleur-souffleur/` for a plugin installed from the marketplace, `~/.claude/plugins/data/souffleur-inline/` for one loaded with `--plugin-dir` or `CLAUDE_CODE_PLUGIN_DIRS`. `launch.sh` keeps the current build and the one before it, touching the current one so that it lists first:

```
S=$(ls -td ~/.claude/plugins/data/souffleur-*/*/ | head -1)souffleur
"$S" status     # every Desktop version directory, what is installed there, the newest five session reports
"$S" doctor     # locks, signatures, leftovers, backups against their manifests; exits 1 on a problem
"$S" version
```

`status` prints the config directory with whether `off`, `consent` and `uninstall` exist; each target with its CLI path, its state (`installed, layout …, build …`, `installed by an earlier tool …; souffleur install adopts it`, `not in effect: …; souffleur install recovers it`, `broken: …`, or `not installed`) and its record; and the newest five session reports. Each report's marker is worded by the state the hook classified, as `/souffleur status` words it: `none (the session did not start through a shim)`, `inherited from another process, not this session's shim`, a line saying that a shim with a marker protocol or config schema the running souffleur does not know runs this session, that souffleur leaves it alone and what to update (the plugin, or for the marker protocol the shim, with `souffleur install`), or `<mode>/<why>, build <build>` (with `; the plugin is at …` for another build, and `; it reads another config directory than the hook` when `sameDir` is false). Under it, by action: `failed at <step>: <error>` for `failed` only; `the hook was stopped mid-<step>` for a provisional `installing` report; and `note: <step>: <error>` for any other action with an error (a `gave-up`, a `busy` lock, an `uninstalled` that could not delete `uninstall`).

`doctor` checks every lock (one held for over a minute looks stuck), every target's state, leftover staged files, the bundle's and `claude.real`'s signatures, whether an installed version has its backup, an SSH host's `F.real` against the recorded sha256, and every backup against its manifest. Each finding is `ok`, `note` or `PROBLEM`; any problem makes it exit 1.

## Not the model

Asking the model what its system prompt says proves nothing. It answers from what it expects a system prompt to hold as readily as from what it was given, and a block it was never sent can be described in detail. Read the transcript.
