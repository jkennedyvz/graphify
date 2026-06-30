# 04 — Add `graphify` to deepagents-code safe shell commands

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** —
**Repo:** deepagents-code
**Design refs:** Functional Requirements FR5; NFRs → Security; Open Questions (shell allow-list: add `graphify` or document workaround).

## Summary
Add `graphify` to `RECOMMENDED_SAFE_SHELL_COMMANDS` in deepagents-code so that the skill-based integration path (where the LLM runs `graphify update .` via Bash) is not blocked by the safety middleware.

## Problem
deepagents-code maintains `RECOMMENDED_SAFE_SHELL_COMMANDS` in `libs/code/deepagents_code/config.py`. This allow-list contains only read-only utilities (`ls`, `cat`, `head`, `tail`, `grep`, `wc`, etc.). When a skill instructs the LLM to run `graphify update .` or `graphify query "..."`, the safety middleware may flag `graphify` as an unrecognized command, blocking execution or requiring manual user approval. This breaks the skill-based integration path (Path A in the design doc).

`graphify` is a read-heavy tool: `query`, `get-node`, and `wiki` are pure reads. `update` writes only to `.graphify/` and `graphify-out/` within the project. `install` and `uninstall` write to `~/.agents/skills/` and `.mcp.json`. None of these operations are destructive to the user's source code.

## Scope
- [ ] Add `"graphify"` to `RECOMMENDED_SAFE_SHELL_COMMANDS` in `libs/code/deepagents_code/config.py`.
- [ ] Add a unit test verifying `graphify` is in the allow-list.
- [ ] Add `"graphify-mcp"` to the allow-list as well (the MCP server entry point, which may be invoked during install/debugging).

### Alternative (if adding to allow-list is rejected)
- [ ] Instead, document a prerequisite in `skill-deepagents.md` telling users to add `graphify` to their local allow-list via deepagents-code's config override mechanism.
- [ ] Document the workaround in graphify's README under the deepagents platform section.

## Acceptance criteria
- `graphify` and `graphify-mcp` appear in `RECOMMENDED_SAFE_SHELL_COMMANDS`.
- A deepagents-code agent running the graphify skill can execute `graphify update .` without being blocked by safety middleware.
- The unit test passes.
- (If alternative path taken) `skill-deepagents.md` includes a "Prerequisites" section explaining the allow-list requirement.

## Out of scope
- Adding other graphify-adjacent commands (e.g., `dot`, `neato` for rendering) — can be addressed later if needed.
- Changes to the safety middleware logic itself.
