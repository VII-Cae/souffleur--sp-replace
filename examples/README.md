# Examples

Short files that show the shape souffleur expects. Copy them into the config directory and rewrite them in your own words.

The config directory is `$SOUFFLEUR_DIR` when that variable holds an absolute path (a leading `~/` is expanded against your home directory; any other relative value is ignored), and `~/.claude/souffleur` otherwise. For the Desktop app's shim to see `SOUFFLEUR_DIR`, it has to be in the environment the Desktop app starts with (on macOS, `launchctl setenv`), not only in Claude Code's settings.

| File | Copy to | What it does |
| :- | :- | :- |
| `prompt.md` | `<config directory>/prompt.md` | Becomes the main body of the system prompt in the terminal, background sessions, VS Code and the Desktop app. Everything else Claude Code composes stays (memory, environment, and session mechanics such as background jobs and focus view), and so do sections other plugins add; shared sections (the ones that are the same in every session) go ahead of your text, the rest after it. Missing or only whitespace: Claude Code's own prompt goes out unchanged. |
| `append.md` | `<config directory>/append.md` | Desktop app only, and only once the shim is installed (`/souffleur desktop on`, which changes Desktop's CLI file and signs it again ad hoc; open two new sessions after it before you look at the result). Replaces the block the Desktop app appends to the system prompt. Only whitespace: the block is removed, except the sections Desktop adds for one session (a forked session, a session started by another one), which are always carried over. Missing: the block is left as it is. |

```sh
mkdir -p ~/.claude/souffleur
cp examples/prompt.md ~/.claude/souffleur/prompt.md
cp examples/append.md ~/.claude/souffleur/append.md   # only if you use the Desktop app
```

To leave out more of Claude Code's own sections than the body, list their ids, one per line, in `<config directory>/drop-sections` (`#` starts a comment; a line must equal an id exactly). It is absent by default; each session's compose record, `<config directory>/state/compose/<session id>.json`, lists the ids that session composed.

To put text in front of every WebSearch query, write it in `<config directory>/websearch.md`. Keep it short: it is repeated at the top of each search result the model reads. It is read at every WebSearch call, in every session, so an edit applies at once.

Start a new session after editing `prompt.md`, `append.md` or `drop-sections`. In a session, `/souffleur status` shows whether the body was swapped, and why not when it was not. `docs/design.md` lists every file the config directory can hold; `docs/how-it-works.md` lists the engine section ids souffleur knows. souffleur runs on macOS and Linux; for the Desktop app that means macOS, and Linux hosts that Desktop reaches over SSH.
