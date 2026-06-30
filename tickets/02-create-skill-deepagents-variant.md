# 02 — Create `skill-deepagents.md` skill variant

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** 01
**Repo:** graphify
**Design refs:** Functional Requirements FR2; Process View Phase 1–3; Open Question (invocation prefix: `/graphify` vs `/skill:graphify`).

## Summary
Create a `skill-deepagents.md` template that uses deepagents-code's `/skill:graphify` invocation convention instead of the Claude Code `/graphify` convention used in `skill-agents.md`.

## Problem
The generic `skill-agents.md` tells the LLM to respond to `/graphify` — the Claude Code slash-command convention. deepagents-code dispatches skills via `/skill:<name>` (see `libs/code/deepagents_code/app.py:_handle_skill_command` → `parse_skill_command` → `_invoke_skill`). The SKILL.md frontmatter and instructions must use the deepagents-code convention so that when a user types `/skill:graphify`, the invoked skill's instructions are correct.

Additionally, deepagents-code's `SkillsMiddleware` uses progressive disclosure: only the skill's `name` and `description` from the SKILL.md frontmatter are injected into the system prompt; the LLM must `read_file` the SKILL.md path for full instructions. The SKILL.md must be structured so that its frontmatter `description` is actionable enough to trigger the agent to read it.

## Scope
- [ ] Create `graphify/skill-deepagents.md` alongside the existing `skill-agents.md`.
- [ ] Frontmatter must include `name`, `description`, and `license` fields matching deepagents-code's expected format (see `libs/code/deepagents_code/skills/invocation.py:build_skill_invocation_envelope`).
- [ ] Body must:
  - Use `/skill:graphify` as the invocation trigger in all examples.
  - Tell the LLM to run `graphify update .`, `graphify query`, `graphify wiki`, and `graphify uninstall` via Bash.
  - Match the existing `skill-agents.md` content for graphify CLI usage but adjust the invocation prefix.
  - Include the same "when to use this skill" triggers as `skill-agents.md`.
- [ ] Ensure the `description` field is concise but specific enough for the LLM to know when to invoke the skill (e.g., "Index, query, and navigate a knowledge graph of the current repository's codebase architecture, dependencies, and call graph").
- [ ] Update `_PLATFORM_CONFIG["deepagents"]["skill_file"]` to reference this file (from ticket 01).

## Acceptance criteria
- `skill-deepagents.md` exists in `graphify/` and is packaged in the wheel (check `[tool.hatch.build.targets.wheel]` includes or `include`/`force-include` in `pyproject.toml`).
- The frontmatter `description` is under 200 characters and clearly describes when to invoke.
- All invocation examples use `/skill:graphify`, not `/graphify`.
- `graphify install --platform deepagents` writes this file as `SKILL.md`.
- A deepagents-code agent that discovers the skill sees the correct `description` in its system prompt and can `read_file` the full instructions.

## Out of scope
- Adding `graphify` to `RECOMMENDED_SAFE_SHELL_COMMANDS` (ticket 04).
- `/graphify` top-level alias (ticket 05).
- MCP integration (ticket 03).
