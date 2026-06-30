# 01 — Add `deepagents` platform target to `_PLATFORM_CONFIG`

**Epic:** Graphify + DeepAgents-Code Integration
**Depends on:** —
**Repo:** graphify
**Design refs:** Problem Statement; Functional Requirements FR1, FR8; Open Questions (skill destination path).

## Summary
Add a `deepagents` entry to `_PLATFORM_CONFIG` in `graphify/__main__.py` so that `graphify install --platform deepagents` writes the SKILL.md to a directory that deepagents-code discovers.

## Problem
graphify's `_PLATFORM_CONFIG` (`graphify/__main__.py:444`) has 20 platform entries (claude, codex, opencode, kilo, aider, etc.) but no `deepagents` target. The existing `agents` target writes to `~/.agents/skills/graphify/SKILL.md`, which deepagents-code does discover (source #2 in its 7-source precedence at `libs/code/deepagents_code/config.py:get_user_agent_skills_dir`). However, the `agents` target uses `skill-agents.md` which contains `/graphify` invocation instructions that don't match deepagents-code's `/skill:graphify` convention. A dedicated `deepagents` target allows shipping a platform-specific skill variant while keeping the generic `agents` target unchanged.

## Scope
- [ ] Add a `"deepagents"` entry to `_PLATFORM_CONFIG` with:
  - `skill_file`: `"skill-deepagents.md"` (created in ticket 02)
  - `skill_dst`: `Path(".deepagents") / "skills" / "graphify" / "SKILL.md"` for project scope, with user-scope fallback to `~/.agents/skills/graphify/SKILL.md` (the path deepagents-code already discovers)
  - `claude_md`: `False`
  - `skill_refs`: `"deepagents"` (or reuse `"agents"` if the reference sidecar is shared)
- [ ] Add user-scope vs project-scope resolution in `_platform_skill_destination` — deepagents-code discovers from both `~/.deepagents/<agent>/skills/` (source #1) and `~/.agents/skills/` (source #2). The user-scope path should target `~/.agents/skills/` since the agent name is not known at install time.
- [ ] Update `graphify install` and `graphify uninstall` to handle the new platform.
- [ ] Update the `--help` output and error messages that enumerate platforms.
- [ ] Add `_PLATFORM_ALIASES` entry if a friendlier alias is desired (e.g., `"deepagents-code"` → `"deepagents"`).

## Acceptance criteria
- `graphify install --platform deepagents` writes `SKILL.md` to `~/.agents/skills/graphify/SKILL.md` (user scope) or `.deepagents/skills/graphify/SKILL.md` (project scope with `--project`).
- `graphify uninstall --platform deepagents` removes the skill cleanly.
- `graphify install --help` lists `deepagents` in the available platforms.
- The `.graphify_version` stamp is written alongside the skill.

## Out of scope
- The content of `skill-deepagents.md` itself (ticket 02).
- MCP config writing (ticket 03).
- deepagents-code-side changes (ticket 04).
