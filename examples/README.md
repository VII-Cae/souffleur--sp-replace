# Examples

Two short files that show the shape souffleur expects. Copy them into the config directory and rewrite them in your own words.

The config directory is `$SOUFFLEUR_DIR` when that variable is set and not empty, and `~/.claude/souffleur` otherwise.

| File | Copy to | What it does |
| :- | :- | :- |
| `prompt.md` | `<config directory>/prompt.md` | Becomes the main body of the system prompt in the terminal, background sessions, VS Code and the Desktop app. Claude Code's memory and environment sections, and sections other plugins add, stay after it. Missing or only whitespace: Claude Code's own prompt goes out unchanged. |
| `append.md` | `<config directory>/append.md` | Desktop app only, and only once the shim is installed (`/souffleur desktop on`). Replaces the block the Desktop app appends to the system prompt. Only whitespace: the block is removed. Missing: the block is left as it is. |

```sh
mkdir -p ~/.claude/souffleur
cp examples/prompt.md ~/.claude/souffleur/prompt.md
cp examples/append.md ~/.claude/souffleur/append.md   # only if you use the Desktop app
```

Start a new session after editing them. In a session, `/souffleur status` shows whether the body was swapped, and why not when it was not. `docs/design.md` lists every file the config directory can hold.
