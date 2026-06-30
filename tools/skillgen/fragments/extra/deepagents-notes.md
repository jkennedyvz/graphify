## DeepAgents-Code integration notes

This skill is installed for DeepAgents-Code, which discovers skills from `~/.agents/skills/` (user scope) and `.deepagents/skills/` (project scope) and dispatches them via `/skill:<name>` slash commands.

### Invocation and discovery

- The user invokes this skill by typing `/skill:graphify` (optionally followed by a question or path) in the DeepAgents-Code TUI. Once invoked, run the `graphify` CLI subcommands shown there (`graphify query`, `graphify path`, `graphify explain`, `graphify update .`, etc.) via the Bash/shell tool.
- `graphify` must be permitted by DeepAgents-Code's shell execution policy. If a `graphify` command is blocked, tell the user to add `graphify` to their shell allow-list (e.g. `--shell-allow-list=all` or the local config override) and retry.
- If `graphify` is not on `PATH`, tell the user to install it (`uv tool install graphifyy` or `uvx --from graphifyy graphify ...`) and retry.

### Keeping the graph current (no PreToolUse hook)

DeepAgents-Code does not support Claude Code's PreToolUse hook system, so there is no automatic graph rebuild on tool use. **After any code file edit, run `graphify update .` (AST-only, no API cost) before answering architecture questions** so the knowledge graph reflects the latest source. Treat this as a hard step, not an optional one — a stale graph produces stale answers.

### Optional MCP server

If a `graphify` entry was written to `.mcp.json` (via `graphify install --platform deepagents --mcp`), DeepAgents-Code spawns the `graphify-mcp` server and exposes its tools (`query_graph`, `get_node`, `get_neighbors`, `get_community`, `god_nodes`, `graph_stats`, `shortest_path`, and the PR tools) directly. When the MCP tools are available, prefer them over shelling out to the `graphify` CLI for graph queries — they avoid re-parsing the graph on every call.

---
