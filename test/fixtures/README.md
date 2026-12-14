# Shim fixtures

Synthetic stream-json frames for `internal/shim` tests. The text, ids and server names are made up; only the shape follows what Desktop sends.

1. `frames/`: one line each, written the way Desktop writes them (compact, its own key order): `initialize`, `claim_session`, `mcp_set_servers`, and a `user` message that mentions the trigger words without being a control request. The `initialize` prompt carries a forked-session section with a `\u2028` escape, a surrogate pair, `<`, `&` and a tab; the frame also has two numbers that only survive a round trip as `json.Number` (`1.50`, a 20-digit integer).
2. `config/`: an `append.md`, `subagent-append.md` and `drop-servers` to rewrite them with.
3. `golden/`: what the real CLI receives on stdin for those frames with that config, one file per frame, and `shim.log`, the log messages without timestamp, pid and the `start filter=` line. The user frame must come out unchanged and has no golden file.

The golden files were produced by the shim this package replaces (`claude-shim`, Go port, 2026-12-13), run on the same frames and config. A test that fails against them means the rewrite changed, byte for byte, from what earlier installs did. Regenerate them only for an intended change, and say so in the commit.

One intended change since: the last line of `shim.log` was `exit 0`, the child's exit status, which the earlier shim waited for and mirrored. The shim now execs the real CLI and a filter process does the rewriting; the filter cannot see the CLI's exit status, and its last line says why it stopped (`end: stdin closed`). The rewrite lines are unchanged.
