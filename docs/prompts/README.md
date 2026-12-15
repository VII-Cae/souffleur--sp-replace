# Prompts souffleur does not replace

The text of three things that reach a model in a Claude Code session and stay out of souffleur's reach, or within reach only at one point. They are here so you can see what is still said to the model after your own text is in.

| File | What it is | How it was obtained |
| :- | :- | :- |
| [server-safety-block.md](server-safety-block.md) | the block of safety rules, opening with the "Instruction source boundary", that the API adds in Desktop Code sessions with Desktop's browser, computer-use or simulator tools | copied out by the model from its own system prompt; the client never sends it |
| [subagents/](subagents/) | the own prompts of the built-in subagents `claude`, `general-purpose`, `Explore`, `Plan` and `statusline-setup` | captured on the wire |
| [websearch.md](websearch.md) | the request WebSearch sends to the model that does the searching | captured on the wire |

**Captured on the wire** means Claude Code 2.1.345 (the CLI Desktop 19.9903.1 bundles) ran `claude -p` against a stand-in API on the local machine, a server that speaks the Messages API and records every request. A scripted reply made the main model call the Agent tool with each subagent type in turn, or WebSearch, and the request Claude Code then sent for the subagent or the search model was saved as it arrived. The configuration directory was empty: no CLAUDE.md, no plugins, no MCP servers, souffleur not loaded. The one path specific to the machine, the configuration directory in `statusline-setup`'s prompt, is written `<config directory>`.

A subagent's request has three system blocks. The first two are the billing header and the identity line:

```text
x-anthropic-billing-header: cc_version=2.1.345.541; cc_entrypoint=sdk-cli; cc_is_subagent=true;
```

```text
You are a Claude agent, built on Anthropic's Claude Agent SDK.
```

Both differ with how the session started (`cc_entrypoint`, and the identity line's variant for an interactive session or the Agent SDK). The third block is the agent's own prompt, and that is what the files in `subagents/` hold. The working directory, the date and the model reach a subagent as a system message in its conversation, not in its system prompt.

souffleur's `subagent-append.md` adds text after a subagent's own prompt in Desktop sessions and replaces none of it. `websearch.md` goes in front of the search query, the only part of the search request a mod reaches. The server's block can only be kept out, by listing the servers that bring it on in `drop-servers`.

These texts change with Claude Code and with the server. The dates and versions above are when they were taken. They are Anthropic's text, quoted for reference; the MIT license of this repository does not cover them.
