# 03 — Add `.mcp.json` template and MCP install path

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** 01
**Repo:** graphify
**Design refs:** Functional Requirements FR3, FR4; Process View Phase 4 (MCP install); API Schema (4 endpoints: query_graph, get_node, get_node_neighborhood, get_wiki); Open Questions (MCP transport: stdio vs SSE).

## Summary
Add an `--mcp` flag to `graphify install --platform deepagents` that writes a `.mcp.json` entry pointing to the `graphify-mcp` server, enabling deepagents-code to connect to graphify's MCP tools.

## Problem
graphify already ships an MCP server via the `graphify-mcp` entry point (`pyproject.toml:[project.scripts]`: `graphify-mcp = "graphify.serve:_main"`). The server exposes 10 tools (`graphify/serve.py:_build_server`): `query_graph`, `get_node`, `get_node_neighborhood`, `get_wiki`, and more. deepagents-code loads MCP servers from `.mcp.json` via `MCPSessionManager` (`libs/code/deepagents_code/mcp_tools.py`). However, `graphify install` currently has no way to write an MCP config entry — it only writes SKILL.md files. Users must manually author `.mcp.json`, which is error-prone.

## Scope
- [ ] Add `--mcp` flag to `graphify install --platform deepagents` (and optionally other platforms).
- [ ] When `--mcp` is passed:
  - Write or merge a `graphify` entry into `.mcp.json` in the project root (or `~/.deepagents/.mcp.json` for user scope).
  - The entry should use `stdio` transport: `{"mcpServers": {"graphify": {"command": "graphify-mcp", "args": [], "transport": "stdio"}}}`.
  - If `.mcp.json` already exists, merge the `graphify` key without overwriting other servers.
  - If `.mcp.json` already has a `graphify` key, warn and skip (or `--force` to overwrite).
- [ ] Add `--mcp` flag to `graphify uninstall --platform deepagents` to remove the `graphify` entry from `.mcp.json`.
- [ ] Document the MCP path in `skill-deepagents.md` as an alternative to the Bash/CLI path (add a note that if MCP tools are available, the agent can use them directly instead of shelling out).
- [ ] Validate that `graphify-mcp` is on `PATH` before writing the config; warn if not.

## Acceptance criteria
- `graphify install --platform deepagents --mcp` creates/merges a `.mcp.json` with a `graphify` server entry using `stdio` transport and `graphify-mcp` as the command.
- `graphify uninstall --platform deepagents --mcp` removes the `graphify` entry from `.mcp.json` without touching other servers.
- Existing `.mcp.json` entries are preserved on install/uninstall.
- `graphify install --platform deepagents --mcp --force` overwrites an existing `graphify` entry.
- A deepagents-code session started after install can connect to the graphify MCP server and call `query_graph`, `get_node`, etc.
- If `graphify-mcp` is not on `PATH`, the install command warns but still writes the config (user may install later).

## Out of scope
- MCP server implementation (already exists in `graphify/serve.py`).
- SSE/HTTP transport support (can be a future enhancement; stdio is sufficient for local agent sessions).
- deepagents-code-side MCP loading (already works via `MCPSessionManager`).
