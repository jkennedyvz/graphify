# 06 — Add deepagents PreToolUse hook equivalent

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** 01
**Repo:** graphify
**Design refs:** Functional Requirements FR7; NFRs → Observability; Open Questions (graph staleness: hook vs opt-in).

## Summary
Add a mechanism to keep the graphify knowledge graph current when code files change during a deepagents-code session, equivalent to Claude Code's PreToolUse hook that runs `graphify update .` after file edits.

## Problem
The project's `AGENTS.md` already instructs the agent to run `graphify update .` after modifying code files. However, this is a soft instruction that the LLM may forget or skip. Claude Code solves this with a PreToolUse hook (`.claude/hooks.json`) that automatically runs `graphify update .` after file writes. deepagents-code does not have an identical hook system, so an alternative mechanism is needed.

Options to evaluate (may choose one or combine):

1. **Skill instruction reinforcement:** Strengthen the `skill-deepagents.md` instructions to make `graphify update .` after edits a hard requirement with explicit language. Cheapest to implement, weakest guarantee.

2. **deepagents-code middleware hook:** If deepagents-code exposes a post-tool-execution callback or middleware extension point, register a hook that runs `graphify update .` after `edit_file` / `write_file` tool calls. Requires a deepagents-code-side change.

3. **File-watcher daemon:** Ship a `graphify watch` subcommand that uses `watchdog` or `inotify` to re-run `graphify update .` on file changes. Independent of deepagents-code but adds a process to manage.

4. **MCP tool wrapper:** If using the MCP path (ticket 03), wrap `query_graph` / `get_node` to check graph staleness and auto-refresh before serving results. Only works when MCP is active.

## Scope
- [ ] Evaluate the four options above and select the preferred approach.
- [ ] Implement the selected approach.
- [ ] If option 1 (skill reinforcement): update `skill-deepagents.md` with explicit "After any file edit, run `graphify update .` before answering architecture questions" language.
- [ ] If option 2 (middleware hook): identify the extension point in deepagents-code and add a post-edit hook. May require a separate deepagents-code ticket.
- [ ] If option 3 (file watcher): add `graphify watch` subcommand with `--daemon` flag, add `watchdog` to dependencies (or stdlib `asyncio` + polling).
- [ ] If option 4 (MCP staleness check): add a `_check_staleness()` method in `graphify/serve.py` that compares file mtimes against the last `graphify update` timestamp, and auto-runs `update` if stale.
- [ ] Add tests for the selected approach.

## Acceptance criteria
- After a code file is edited during a deepagents-code session, the graphify knowledge graph is updated (either automatically or via a strongly-enforced skill instruction) before the next architecture query.
- The mechanism does not introduce significant latency to normal editing workflows.
- The mechanism is documented in `skill-deepagents.md`.

## Out of scope
- Real-time incremental graph updates (graphify's `update` is currently a full re-parse; incremental is a future enhancement).
- deepagents-code middleware architecture changes (if option 2 requires significant changes, defer to a separate epic).
