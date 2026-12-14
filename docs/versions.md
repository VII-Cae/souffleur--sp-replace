# Verified versions

What was checked, on what, and with which build of each part. souffleur consolidates earlier tools (a mod and a shim installed by a script) into one plugin; checks made with those are marked "earlier build". This build's shim is a port of that earlier shim, tested against golden frames the earlier one produced (see [Tests](../README.md#tests)), and its process layout has changed since (it now execs the real CLI and rewrites stdin from a filter process). This build's mod replaces only the engine's body, where the earlier one kept only the memory and environment sections. This build has not been installed into the real Desktop app yet, so every real-session check of it is pending.

Machine for everything on macOS: macOS 27.0 (26A428), arm64. Desktop 19.9903.1, which bundles CLI 2.1.345; the terminal CLI is 2.1.332.

| Surface | Versions | What was checked | Build |
| :- | :- | :- | :- |
| Desktop Code tab, body | Desktop 19.9903.1, bundled CLI 2.1.345 | `prompt.compose` swaps the body; the engine reports `surfaces: ["desktop"]` | earlier build of the mod |
| Desktop Code tab, appended block | Desktop 19.9903.1, CLI 2.1.345 | the shim replaces `appendSystemPrompt` and `append_system_prompt`, carries the session sections over, drops listed servers; the transcript shows `append.md` as the last block | earlier build of the shim |
| Desktop subagents | Desktop 19.9903.1, CLI 2.1.345 | `appendSubagentSystemPrompt` with the gate variable | earlier build of the shim |
| Desktop, hook preconditions | Desktop 19.9903.1, CLI 2.1.345 | a SessionStart command hook fires on `claim_session`, not on `initialize`; it can create, rename and delete in `claude.app/Contents/MacOS` and the version root, cold start and claimed spare, sync and async (CLIs started by hand from the bundle); processes in a real, disclaimer-started session can make the same writes | probe plugin |
| Desktop, re-signed layout | CLI 2.1.345 | clone 0 s, re-sign `claude.real` 1.07 s, sign the shim 0.02 s; `codesign -v --deep --strict` passes; sessions run | earlier installer, same layout |
| Desktop, this build: mod, shim, hook and installer | Desktop 19.9903.1, CLI 2.1.345 | | pending |
| Install sequence, E7 | macOS 27.0, real `codesign` | install, upgrade, uninstall and rollback on a bundle signed with the hardened runtime and entitlements, byte-identical afterwards; refusal of an ad hoc original; recovery from four half-done states; a damaged backup | this build |
| Shim topology | macOS 27.0, Go 1.27.5 | the CLI keeps the shim's pid; a SIGKILL to it leaves no process; the filter outlives group signals and ends with its CLI; `off` and `schema` read for every message (`internal/shim`: the built binary in front of a stand-in CLI script) | this build |
| Hook | macOS 27.0, Go 1.27.5 | the built binary end to end on stand-in process chains, quiet, under 50 ms on the terminal path (9 ms measured) | this build |
| Mod | CLI 2.1.332 | `claude plugin test` (113 tests) and `claude plugin validate` pass | this build |
| Terminal, background sessions, VS Code | | the body swapped in real sessions; VS Code's own appended block stays | earlier build of the mod; this build pending |
| `-p`, Python Agent SDK | CLI 2.1.335, claude-agent-sdk 0.2.177 | how `system_prompt` maps to flags, and the identity lines | no souffleur code involved |
| Desktop SSH session, Linux host | Desktop 19.9903.1 over SSH to Ubuntu 24.04 arm64 (a VM), remote CLI 2.1.345 | the shim, installed by hand into `~/.claude/remote/ccd-cli/`, rewrote the appended block (23,405 characters in); after a VM restart and a reconnect, Desktop reported the CLI as cached, the shim stayed, and both CLIs Desktop then started went through it | earlier build of the shim |
| Desktop SSH session, this build | | `go test` runs the rename layout end to end on Linux in CI | pending on a real host |
| Body over SSH (mod on the host) | | | untested |
| JetBrains | | | untested |
| Windows | | | unsupported |

In CI (GitHub-hosted runners, Go 1.27.5) the Go tests (with `-race`), `scripts/test-launch.sh` and `scripts/test-release.sh` run on macOS and Ubuntu; `scripts/test-manifest.sh`, `claude plugin validate` and `claude plugin test` run with Claude Code 2.1.332 from npm; the cross-build and packaging run on Ubuntu. Releases are rebuilt on macOS after the same checks pass on the tagged commit.

When you check a version not listed here, the useful facts are: the Desktop app version (About Claude), the CLI version in the version directory's path, the `Prompt`, `Hook` and `Shim` lines of `/souffleur status`, and the length and first line of each block in the transcript's `prompt_snapshot`.
