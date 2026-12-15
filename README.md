# souffleur

Replace the main body of Claude Code's system prompt with your own text, in the terminal, background sessions, VS Code and the Desktop app. MIT.

[中文版 →](README.zh.md)

Two parts, one plugin:

1. **A mod** for the body. It hooks `prompt.compose`, the point where Claude Code assembles its own sections, and puts your `prompt.md` in place of the main body, the sections that say how to work. Everything else Claude Code composes stays (memory, environment, and session mechanics such as background jobs and focus view), so the session still knows its working directory, the date, the model and your memory files. Sections other plugins add stay too.
2. **A shim** for the Desktop app. Desktop appends a block of its own (over 20,000 characters in the versions tested) after the mod has run, by sending it on the CLI's stdin. The shim stands where Desktop's CLI was: it starts a small filter that rewrites that stdin line by line, swapping the block for your `append.md`, and then execs the real CLI, which keeps the process Desktop started. A SessionStart hook installs it, once you opt in.

| Surface | Mechanism | Earlier build | This build |
| :- | :- | :- | :- |
| Desktop Code tab (macOS) | mod + shim | yes | yes |
| Desktop SSH session (Linux host) | shim installed on the host by hand (`souffleur install`); mod from the plugin installed on the host | shim yes, and reconnecting keeps it; mod no | shim yes, mod yes |
| Subagents in Desktop | shim sets `appendSubagentSystemPrompt` | yes; the field is undocumented, so this is experimental | yes |
| Interactive CLI in a terminal | mod | yes | yes |
| Background sessions (`--bg`, agent view) | mod | yes | yes |
| VS Code extension | mod (the extension's own appended block stays) | yes | yes |
| JetBrains | mod (the plugin runs the CLI in the IDE's terminal) | no | no |
| `-p`, Agent SDK | their own `--system-prompt` and `system_prompt`; souffleur passes through | documented, needs no code | passes through, checked |

"Earlier build: yes" means a real session's transcript showed the replaced text, using the earlier tools this repository consolidates (a mod, and a shim installed by a script). This build was checked in real sessions on 2026-12-14: on every surface marked yes, the transcript's `prompt_snapshot` showed the replaced text. A run of the installed shim against a stand-in API covered the paths a real session seldom takes: a prewarmed CLI being claimed, `off` and `schema` changed mid-session, and the CLI killed with SIGKILL. [docs/versions.md](docs/versions.md) lists the versions and what each check rested on.

Out of reach:

1. Cloud sessions: claude.ai/code, the mobile app, Cowork (Pro, Max and Ultra plans have run new Cowork tasks only in the cloud since 2026-10-06), cloud scheduled tasks, Claude Tag.
2. Blocks the server adds after the request leaves your machine.
3. The billing header and the identity line at the top. Left alone on purpose: subscription logins rely on them.
4. The built-in subagents' own prompts, which can be appended to but not replaced.
5. Windows.

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
mkdir -p ~/.claude/souffleur && $EDITOR ~/.claude/souffleur/prompt.md
# Desktop (macOS): in a Code session, run  /souffleur desktop on
```

Then start a new session and run `/souffleur status`.

---

## The problem

What the model receives as a system prompt is built in five layers:

1. **The billing header and the identity line**, `You are Claude Code, Anthropic's official CLI for Claude.` or one of its SDK variants. Fixed in the CLI.
2. **The engine's sections.** First the main body, which says how to work: when to confirm before acting, how to write code, how to answer (one section, `lean_body`, in the short layout; six, `intro` to `tone`, in the full one). Then the session mechanics: the memory rules, the environment (working directory, date, model), and whatever else the session needs, such as background jobs or focus view.
3. **Conditional sections** the CLI adds after them for the tools in play.
4. **A block the host appends.** Desktop's describes its own features: starting new sessions, the task list, the browser, previews, the simulator. The VS Code extension adds one of its own.
5. **What the server adds** once the request arrives.

The official ways in:

1. `--system-prompt` and `--system-prompt-file` replace layer 2 for the CLI and for `-p`; the Agent SDK's `system_prompt` turns into the same flags. Replacing wholesale also drops the memory and environment sections, so you rewrite them by hand.
2. `--agent` (or the `agent` setting) replaces the prompt wholesale, and the session then runs as that agent.
3. Output styles only drop the software-engineering instructions, and the style's own text arrives as reminders.

Desktop and VS Code start the CLI themselves, so there is nowhere to pass a flag, and neither has a setting for the system prompt. The requests for one ([#2692](https://github.com/anthropics/claude-code/issues/2692), [#60652](https://github.com/anthropics/claude-code/issues/60652), [#91236](https://github.com/anthropics/claude-code/issues/91236)) were closed as not planned.

A mod reaches layer 2 on every surface that loads plugins, and survives CLI updates, because `prompt.compose` is an official extension point rather than a patch to the CLI. It cannot reach layer 4: Desktop's block arrives on stdin as `appendSystemPrompt` and is appended after compose. The only place left to change it is the stream between Desktop and its CLI.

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

1. **The mod** (`plugin/hooks/register.ts`) drops the engine's main body (`lean_body`, or `intro`, `system`, `doing_tasks`, `actions`, `tools` and `tone`) plus any engine section you list in `drop-sections`, and puts `prompt.md` in as one section with `scope: "session"`. Every other section stays, the engine's and other plugins' alike. Shared sections go first, or the engine skips the hook. It swaps only in sessions a person works in: when the engine reports a surface (terminal, background, VS Code, and Desktop from CLI 2.1.345 on), or, for older Desktop builds that report none, when the entrypoint is `claude-desktop` and this session's hook report says its CLI is Desktop's. `-p` runs, the Agent SDK and in-process teammates pass through. It starts no processes and makes no network requests.
2. **The shim** is the same Go binary, placed at Desktop's CLI path with the real CLI renamed to `claude.real` beside it. For a stream-json session it starts a filter (its own binary again, with `SOUFFLEUR_FILTER=1`) on Desktop's stdin, makes the filter's pipe its own stdin, and execs `claude.real`. The CLI keeps the pid Desktop started, so Desktop's signals reach it directly and its exit status is Desktop's to read. The filter forwards stdin line by line. Only lines that mention one of its field names are parsed, and only `initialize`, `claim_session` and `mcp_set_servers` are rewritten: the appended block becomes `append.md`, with the forked-session and started-by-another-session sections of the original carried over after it. Every other line goes through byte for byte, any failure forwards the line unchanged, and `off` is checked again before each of those messages. It ends when stdin does, or when the CLI is gone. Anything that is not a stream-json session is exec'd straight into the real CLI.
3. **The hook** is a SessionStart command hook. `launch.sh` copies this platform's binary into the plugin's data directory and runs `souffleur hook`, which walks up the process tree past shells to the CLI, classifies it by its path and decides. Outside Desktop it writes a report and stops within milliseconds. In Desktop, once you have run `/souffleur desktop on`, it installs the shim into the version directory it runs from, upgrades an older build, or restores the original after `/souffleur desktop off`. It prints nothing (a SessionStart hook's stdout becomes model context), always exits 0, and stops installing at 25 seconds so that a slow step rolls back before Claude Code's 30 second timeout. After three failures in a row at one step, or a third fresh install of one version within 7 days, it stops trying and says how to try again.
4. **The marker.** The shim sets `SOUFFLEUR_SHIM` (`v`, `build`, `mode`, `why`, `pid`, `schema`, `dir`) in the real CLI's environment on every path. A `claude` started from a Desktop session's Bash tool inherits it, so it counts only when its `pid` is the CLI's own, which it always is for the CLI the shim exec'd. `dir` is a hash of the config directory the shim reads, so the hook can tell when it reads another one.
5. **Install** takes a lock beside the version directory's record, checks that `claude` is a Mach-O file over 50 MB signed with a team identifier, keeps a verified backup of this version or clones the whole `claude.app` into a new one with a sha256 manifest, reads the entitlements, clones `claude` as `claude.real` into `claude.staged/`, a folder beside the bundle, and signs it ad hoc with those entitlements and the hardened runtime, puts the signed shim next to it and runs it with `--version` as a preflight, then moves both into the bundle, re-seals it and verifies it with `codesign -v --deep --strict`. Nothing in the bundle changes before that move, because macOS calls a notarized bundle with extra files in it damaged. Over Desktop's original CLI 2.1.345 the whole install took 6.6 seconds: 1.3 to re-sign the 318 MB CLI and 4.2 for the preflight, the freshly signed program's first launch, which macOS scans. Any failure rolls back; uninstall restores every file from the backup and checks it against the manifest.

Why `claude.real` is re-signed: Anthropic's signature seals the CLI as the main executable of the bundle as it was delivered, and installing the shim changes that bundle. An Anthropic-signed CLI started outside its bundle, or as the main executable of a copied one, was killed at launch in testing. Signing the copy again, ad hoc, with its original entitlements and the hardened runtime is the layout verified to run.

Desktop starts each CLI through `Contents/Helpers/disclaimer`, so macOS treats the CLI as its own responsible process rather than Claude.app. In testing, a SessionStart hook and processes inside a disclaimer-started session could still create, rename and delete files in Desktop's version directory; a launchd job could not, and a terminal can once it has the App Management permission.

The hook runs a native binary as you at the start of every session. It is built from this repository with the Go standard library only, reproducibly: `scripts/release.sh` builds the plugin zip from a clean worktree of the commit, so no uncommitted file can reach it, and writes its sha256 into `.claude-plugin/marketplace.json`, which Claude Code checks before it installs. On the tag, the release workflow runs the full CI, rebuilds the zip and refuses to attach it unless the sha256 matches.

More in [docs/how-it-works.md](docs/how-it-works.md); the contract between the parts is [docs/design.md](docs/design.md).

---

## Install

Claude Code 2.1.332 or later. macOS (arm64, amd64) or Linux (arm64, amd64).

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
```

This covers the terminal, background sessions, VS Code and the Desktop Code tab, which all read the same plugins. JetBrains runs the CLI in the IDE's terminal and should behave as a terminal session, but it is untested. Put your text in place (below), then start a new session.

For Desktop's appended block, run this once in a Desktop Code session:

```
/souffleur desktop on
```

It creates `consent`; the next Desktop session's hook installs the shim into the CLI that session runs from. That session itself, and sometimes the one after it, still run without the shim (see [Things that will bite you](#things-that-will-bite-you)).

On a Linux host that Desktop reaches over SSH, Desktop may leave plugin hooks out, so the hook there only reports. Install by hand on the host, once per Desktop version (see [docs/surfaces.md](docs/surfaces.md#desktop-ssh-session-linux-host)):

```
souffleur install
```

To remove it: run `/souffleur desktop off` and open a session from each installed Desktop version (or run `souffleur uninstall` once), then `claude plugin uninstall souffleur@souffleur`. The order matters: see [Things that will bite you](#things-that-will-bite-you), item 6.

From a terminal, the binary takes `install [path]`, `uninstall [path]`, `status`, `doctor`, `version` and `help`; [docs/verify.md](docs/verify.md#from-a-terminal) shows where it is.

From a checkout: `sh scripts/build.sh` (Go 1.27.5, the version in `scripts/go-version`) puts the four binaries and `BUILD` in `plugin/dist/`, and `claude --plugin-dir ./plugin` loads the plugin for one session.

## Configure

Everything lives in one directory: `$SOUFFLEUR_DIR` when it holds an absolute path (a leading `~/` is expanded against your home directory; any other relative value is ignored), else `~/.claude/souffleur`. Nothing is kept in the plugin's own directory, which moves on every update.

Desktop's shim sees `SOUFFLEUR_DIR` only if it is in the environment Desktop itself starts with (on macOS, `launchctl setenv`, then reopen Desktop). Set only in Claude Code's settings, it reaches the mod and the hook but not the shim, and the two sides read different directories; `/souffleur status` says so when it happens. Leaving it unset avoids the question.

In a session, `/souffleur` takes `status` (the default), `on`, `off`, `desktop on`, `desktop off` and `help`.

| File | Read by | Effect |
| :- | :- | :- |
| `prompt.md` | mod | The new body. Missing, unreadable or only whitespace: Claude Code's own prompt goes out unchanged. |
| `drop-sections` | mod | Optional. Engine section ids to leave out as well as the body, one per line, `#` starts a comment. A plain id drops that section whatever suffix the engine gives it. Sections other plugins add are never dropped. |
| `append.md` | shim | Replaces Desktop's appended block. Text: replace. Only whitespace: remove the block, except the session-specific sections, which are still carried over. Missing: leave Desktop's block as it is. |
| `subagent-append.md` | shim | Experimental. When non-blank, set as `appendSubagentSystemPrompt`, and `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1` is set for the CLI unless Desktop set it. |
| `drop-servers` | shim | Experimental. One MCP server name per line, `#` starts a comment; removed from the server lists Desktop hands the CLI. Names compare lowercased, with every character that is not a letter or number read as `_`. |
| `off` | all | While it exists everything passes through: the mod sends Claude Code's own prompt, the shim forwards every line unchanged (checked again for every message, so an already running CLI obeys it too), and the hook installs and upgrades nothing, though it still restores after `/souffleur desktop off`. `/souffleur off` creates it, `/souffleur on` removes it. |
| `consent` | hook | Created by `/souffleur desktop on`. The hook installs into Desktop only when it exists. |
| `uninstall` | hook | Created by `/souffleur desktop off`, which also removes `consent`. Each Desktop version's next session restores its CLI, even while `off` exists; the file goes once none is left. |
| `schema` | shim, hook | One integer, `1`. Missing or blank means `1`. A larger number, or text that is not one integer, makes the shim pass through and the hook install and upgrade nothing. |

Each file is read only if it is a regular file of at most 4 MiB, and a leading UTF-8 BOM is stripped from what is read; anything else (a FIFO, a directory, a larger file) counts as missing, so a stray file can never hang a session.

souffleur writes `state/` (session reports and compose records, 200 of each, the current session's and the newest 199 others; `installs.jsonl`, one line per install, upgrade, uninstall or failure; `heal/`, the hook's back-off state per Desktop version; `originals/<version>-<hash>/`, the byte-for-byte backups of Desktop's bundle, one per version directory), `log/shim.log` and `log/shim.jsonl` (rotated past 1 MiB) and `originals/` (what Desktop sent, newest 50 kept). The install lock is not here: it sits beside each version directory. [examples/](examples/) has a neutral `prompt.md` and `append.md` to start from.

To start from Desktop's own block: with the shim installed and no `append.md`, every session saves what Desktop sent to `originals/latest.md`. Copy it to `append.md` and edit. Without the parts on new sessions, the task list, the browser, previews and the simulator, those tools stay but the model no longer knows how they are meant to be used.

To leave out more than the body, list engine section ids in `drop-sections`. Each session's compose record, `state/compose/<session id>.json`, lists the ids that session composed under `sections`; [docs/how-it-works.md](docs/how-it-works.md#3-the-body-the-mod) has every id the mod knows.

## Verify

```
/souffleur status
```

It shows, for this session: whether `prompt.md` was swapped in and in which layout, or why not, and which other sections were dropped or sent along; what the hook decided, with its error whenever there is one; whether this CLI runs through the shim, which build, and in which mode; and the newest lines of the shim log. If the command runs but the `Prompt` line says `prompt.compose` never ran, a guard such as `sec-default@builtin` is skipping the mod ([Things that will bite you](#things-that-will-bite-you), item 5).

The evidence is the transcript. The first `prompt_snapshot` attachment in `~/.claude/projects/<project folder>/<session id>.jsonl` holds the system prompt blocks as sent, without the identity line and the server's additions:

```
jq -rn 'first(inputs | select(.type == "attachment" and .attachment.type == "prompt_snapshot"))
        | .attachment.systemPrompt | to_entries[] | "\(.key)  \(.value | length)  \(.value[0:60] | gsub("\n"; " "))"' \
  ~/.claude/projects/<project folder>/<session id>.jsonl
```

Your `prompt.md` should come first, unless a shared section, Claude Code's or another plugin's, goes ahead of it; in Desktop, the last block should be your `append.md`. Do not ask the model what its system prompt says: it answers from what it expects as readily as from what it has.

More in [docs/verify.md](docs/verify.md); when something is off, [docs/troubleshooting.md](docs/troubleshooting.md).

---

## What still reaches the model

souffleur replaces the body and Desktop's appended block. The rest of the request is untouched:

1. **The billing header and the identity line.** Kept on purpose: with a subscription login, the server uses them to recognise a request from Claude Code. Changing them risks refused requests, or being treated as a third-party tool running on a subscription. They say what program this is, not how to work.
2. **The engine's other sections**: the memory rules, the environment, and the session mechanics a session needs (background jobs, focus view, the message tool and others), kept so the session still works. `drop-sections` leaves out the ones you list.
3. **Sections other plugins add** in `prompt.compose`. `/souffleur status` lists them, and warns when one looks like a second prompt body from another mod.
4. **Sections added after compose**: notes for the tools in play, and the host's appended block: the VS Code extension's, and Desktop's unless the shim replaces it.
5. **CLAUDE.md files and the memory index**, in the first message.
6. **Tool definitions**, with the descriptions Claude Code and your MCP servers wrote.
7. **MCP server instructions**, the skills list, deferred tool names and environment notes, in the next message.
8. **System reminders** inside the conversation, output style instructions among them.
9. **Blocks the server adds**: the tool-calling instructions, and a section of safety rules that comes with Desktop's built-in browser, computer-use and simulator tools. Nothing on your machine reaches them.

---

## Things that will bite you

1. **Desktop updates leave one session without the shim.** Each CLI update is a new version directory. The SessionStart hook fires when a session claims a CLI, not when Desktop prewarms one, so the first session opened from a new version runs without the shim, and its hook installs it. Its report says `installed`. That session already has your body; the appended block follows from the next one on.
2. **The prewarmed spare.** Desktop keeps one CLI started ahead of time. If it started before the install finished, the session that claims it runs without the shim too and its report says `spare`; the next one runs through it. Quitting and reopening Desktop replaces the spare.
3. **`--args-from-env`.** Desktop can pass the CLI's arguments in `CLAUDE_CODE_ARGS_FROM_ENV` instead of argv; in 19.9903.1 only a server-side flag keeps that off. The shim reads both. If Desktop ever starts its CLI in a third way, the shim passes everything through, and `/souffleur status` warns that it did not recognise the start.
4. **Changes apply to new sessions only.** A session keeps sending the system prompt it recorded at its first request, so an edit to `prompt.md` or `drop-sections` reaches an open session only after its next compaction. `append.md`, `subagent-append.md` and `drop-servers` are read for every message Desktop sends, which in practice means the next Desktop session; but the variable that lets the CLI use `subagent-append.md` is set when a CLI process starts, so a newly created file applies from the next new process. `off` is checked again for every message, so it reaches a CLI that is already running too.
5. **Guards.** With a Team or Enterprise `/login`, or with managed settings or `managed-mcp.json` on the machine, the built-in guard `sec-default@builtin` skips user mods' `prompt.compose`. The body cannot be swapped; the shim, which the command hook installs, still works. `--safe-mode`, `--bare`, `disableAllHooks` and folders you have not trusted keep the mod from loading; `disableAllHooks` stops the SessionStart hook as well.
6. **Uninstalling the plugin leaves the shim.** It lives in Desktop's version directory, not in the plugin, and `claude plugin uninstall` deletes the plugin's data directory, where the binary is. Run `/souffleur desktop off` first and open a session from each installed Desktop version, or run `souffleur uninstall` once. If the plugin is already gone, take the binary for your machine from the release zip's `dist/`, rename it `souffleur` (under any other name it acts as a shim) and run `souffleur uninstall`, or `touch ~/.claude/souffleur/off` to make the shim pass everything through.
7. **`SOUFFLEUR_DIR` in Claude Code's settings does not reach the shim.** Desktop starts the shim with Desktop's own environment. Put the variable where Desktop starts, or nowhere; `/souffleur status` says when the shim reads another directory than the session.
8. **The hook stops healing a version that keeps getting undone.** If something puts Desktop's files back again and again, the third fresh install of one version within 7 days is not attempted, and the report says `gave-up`. Three failures in a row at the same step stop it as well. `/souffleur desktop on` lets it try again.
9. **`$.fs.remove` needs Claude Code 2.1.345.** On older versions `/souffleur on` and `/souffleur desktop on|off` cannot delete the file they need to delete; they print the `rm` command to run instead.
10. **SSH hosts by hand.** Run `souffleur install` on the host after each Desktop update there. Reconnecting does not undo it: Desktop checks only that the CLI file exists. In the checks the SessionStart hook did run on the remote host, but there it only reports and never installs, so the manual step stays.
11. **App Management.** `souffleur install` and `uninstall` from a terminal need the terminal app allowed under System Settings › Privacy & Security › App Management. Sessions started by Desktop could write there in testing.
12. **The re-signed CLI** may make macOS ask again for access to protected folders such as Desktop and Documents.
13. **Desktop's block changes.** Your `append.md` does not follow upstream edits. A new file in `originals/` (named by the sha of what Desktop sent) is the earliest sign; diff `originals/latest.md` against the version you started from.
14. **Windows is not supported.** There is no Windows build, and the hook command needs a POSIX `sh`: under Git Bash `launch.sh` exits quietly, and without Git Bash Claude Code runs hooks in PowerShell.

---

## Tests

```
go test ./...                    # Go 1.27.5, standard library only
claude plugin test plugin        # the mod
sh scripts/test-launch.sh        # launch.sh
sh scripts/test-release.sh       # release.sh
sh scripts/test-manifest.sh      # the shape of hooks.json (needs jq)
```

On macOS 27 arm64, Go 1.27.5 and Claude Code 2.1.332:

| Suite | Count | What it guards |
| :- | :- | :- |
| `internal/config` | 5 tests | `SOUFFLEUR_DIR` (absolute, `~/`, relative ignored), the reader that never blocks on a FIFO and caps size, the `schema` file, which reads as missing when the reader refuses it |
| `internal/marker` | 1 test | the marker's round trip and its five states |
| `internal/proc` | 6 tests, 11 subtests | `ps` and `/proc` parsing, walking past shells |
| `internal/shim` | 58 tests, 6 subtests | the 79 assertions of the earlier shim's suite in 26 sections; golden frames compared byte for byte with what the earlier shim sent; the role rule, the marker on every path, schema, the opt-in gate, logs and the cap on originals; and the topology: the CLI keeps the shim's pid, a SIGKILL leaves no process behind, the filter survives group signals and ends when its CLI does, `off` and `schema` are read for every message, config reads never block, logs rotate under one lock across processes, and a shim that waits 500 ms for that lock in vain appends without it rather than hold the session up |
| `internal/hook` | 33 tests, 92 subtests | process chains (terminal, VS Code, Desktop, SSH, a `claude` started inside Desktop, the prewarmed spare), the marker states and the dir check, every action in design order, upgrades only to a strictly newer version, back-off and the 7-day window, the 25 second deadline and the provisional report, housekeeping; the report it writes against the fixture the mod's tests use; the built binary end to end, with nothing on stdout or stderr and the terminal path under 50 ms |
| `internal/install` | 68 tests, 55 subtests | install, upgrade, adoption, uninstall; every step failing in turn after it changed the tree, and the rollback; a kill at any step, recovered; put-back and broken bundles (a shim without its real CLI, record or not), damaged and kept backups, restores that never recreate a deleted version directory, pruning, and no target outside Desktop's own directory; locks across processes and deadlines; `status` (every marker state and action in words) and `doctor`; E7 |
| mod | 114 tests | the session rule and the Desktop fallback, the body and `drop-sections`, section order, config reads, records and their pruning, every `/souffleur` subcommand, the status text, from reports shaped as the hook writes them |
| `launch.sh` | 43 checks | silent, exit 0 even when the binary fails, copy and build pruning, clock skew, a concurrent prune, refusal cases |
| `release.sh` | 14 checks | uncommitted and untracked files never reach the zip, refusals, a failed package leaves the tree as it was |
| `hooks.json` | 13 checks | the SessionStart hook under the `"hooks"` wrapper next to `"modules"`, its matcher, command and timeout; the wrapper-less form, which `claude plugin validate` passes and Claude Code then drops, is refused, and so are eleven other wrong forms, a file that is not JSON among them |

171 Go tests in all, 335 with their subtests; one install test is a helper process for the lock test and skips itself when run on its own.

E7 (`TestEndToEndOnARealBundle`) builds a stand-in CLI and signs a bundle with the real `codesign`, hardened runtime and entitlements included. It first requires step 1 to refuse the ad hoc stand-in as an original. Then it installs, checks the seal and that the CLI still starts through the shim with its entitlements and hardened runtime, upgrades, uninstalls, and requires every file of the version directory to be byte-identical to before. It makes the `record` step fail after the bundle has been re-sealed and requires the rollback to restore the same bytes; leaves the directory half done four ways (killed after the swap, the original put back under the record, `claude.real` moved back and re-signed by another tool, an uninstall killed mid-restore) and requires install and uninstall to bring every byte back; and damages the backup, which uninstall must work around and the next install must replace. On Linux, the rename layout's end-to-end test runs in its place.

CI runs `go vet` and `go test -race` on macOS and Linux, the `launch.sh` and `release.sh` checks, the `hooks.json` check, `claude plugin validate` and `claude plugin test` with Claude Code 2.1.332 from npm, the cross-build and packaging, and shellcheck. The release workflow runs the same checks on the tagged commit before it rebuilds the zip.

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
