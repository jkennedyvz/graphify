# 05 — Consider `/graphify` top-level slash alias

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** 02, 04
**Repo:** deepagents-code
**Design refs:** Functional Requirements FR6; Open Questions (invocation prefix: `/graphify` vs `/skill:graphify`).

## Summary
Add a `/graphify` top-level slash command alias in deepagents-code so users can invoke the graphify skill by typing `/graphify` instead of `/skill:graphify`.

## Problem
deepagents-code supports `_STATIC_SKILL_ALIASES` in `libs/code/deepagents_code/command_registry.py` — a mapping of top-level slash commands to skill names. Currently it contains `remember` and `skill-creator`. Adding `graphify` would let users type `/graphify` (the convention used by Claude Code, Cursor, and other platforms graphify already targets) instead of `/skill:graphify` (deepagents-code's native convention).

This is a quality-of-life improvement, not a blocker. The skill works fine via `/skill:graphify`. But the alias reduces cognitive overhead for users who use graphify across multiple platforms.

## Scope
- [ ] Add `"graphify": "graphify"` to `_STATIC_SKILL_ALIASES` in `libs/code/deepagents_code/command_registry.py`.
- [ ] Add a unit test verifying that `/graphify` dispatches to the graphify skill.
- [ ] Update `skill-deepagents.md` to mention both invocation paths (`/graphify` and `/skill:graphify`).

### Decision needed
This ticket should be validated with the deepagents-code team before implementation:
- Is there a policy for which skills get top-level aliases? (Only built-in skills? Only LangChain-owned skills?)
- Does adding a third-party skill alias create a maintenance expectation?
- If the answer is "no aliases for third-party skills," close this ticket and document `/skill:graphify` as the only invocation path.

## Acceptance criteria
- `/graphify` dispatches to the graphify skill in a deepagents-code session.
- `/skill:graphify` continues to work (backward compatible).
- The unit test passes.
- `skill-deepagents.md` documents both invocation paths.

## Out of scope
- Aliases for other graphify-adjacent commands (e.g., `/graphify-query`, `/graphify-update`).
- Changes to the alias dispatch mechanism itself.
