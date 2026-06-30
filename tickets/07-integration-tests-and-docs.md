# 07 — Integration tests and install documentation

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** 01, 02, 03, 04
**Repo:** graphify, deepagents-code
**Design refs:** All Functional Requirements; NFRs → Service Quality (install/uninstall idempotency).

## Summary
Write end-to-end integration tests that verify the full install → skill discovery → invocation → query → uninstall cycle works between graphify and deepagents-code, and add user-facing documentation for the integration.

## Problem
Each prior ticket can be unit-tested in isolation, but the integration crosses two repos with multiple configuration surfaces (skill discovery, MCP config, shell allow-list, slash-command dispatch). Without end-to-end tests, regressions in one repo can silently break the integration.

## Scope
- [ ] **Integration test: skill-based path (Path A)**
  - Run `graphify install --platform deepagents` in a temp project.
  - Verify `SKILL.md` appears at the expected discovery path.
  - Start a deepagents-code session, verify the graphify skill appears in the system prompt's skill list.
  - Type `/skill:graphify`, verify the skill is invoked and the LLM receives the full SKILL.md instructions.
  - Verify `graphify update .` runs without being blocked by safety middleware (requires ticket 04).
  - Run `graphify uninstall --platform deepagents`, verify the skill is removed.
- [ ] **Integration test: MCP path (Path B)**
  - Run `graphify install --platform deepagents --mcp` in a temp project.
  - Verify `.mcp.json` contains a `graphify` server entry.
  - Start a deepagents-code session, verify MCP tools (`query_graph`, `get_node`, etc.) are available.
  - Call `query_graph` via the agent, verify results.
  - Run `graphify uninstall --platform deepagents --mcp`, verify the entry is removed from `.mcp.json`.
- [ ] **Idempotency test:** Run `graphify install --platform deepagents` twice; verify no duplicate files or config entries.
- [ ] **Clean uninstall test:** After full install (skill + MCP), run uninstall; verify no graphify artifacts remain.
- [ ] **Documentation:** Add a "DeepAgents-Code" section to graphify's `README.md` with:
  - Prerequisites (graphify installed, deepagents-code installed).
  - Quick start: `graphify install --platform deepagents` (skill path) and `--mcp` (MCP path).
  - Invocation: `/skill:graphify` or `/graphify` (if ticket 05 is done).
  - Uninstall: `graphify uninstall --platform deepagents`.
- [ ] **Documentation:** Add a section to graphify's `CHANGELOG.md` for the new platform support.

## Acceptance criteria
- All integration tests pass in CI (or a local test runner if cross-repo CI is not set up).
- The skill-based path works end-to-end: install → discover → invoke → query → uninstall.
- The MCP path works end-to-end: install → connect → call tool → uninstall.
- README.md has a DeepAgents-Code section with clear quick-start instructions.
- Install and uninstall are idempotent (verified by tests).

## Out of scope
- CI pipeline setup for cross-repo testing (can be a follow-up).
- Performance benchmarks (graphify's update speed is tracked separately).
