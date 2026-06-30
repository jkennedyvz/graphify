# Graphify + DeepAgents-Code Integration — Tickets

Local tracking for the work required to integrate graphify with deepagents-code.

Design doc: [`../graphify-deepagents-code-integration.md`](../graphify-deepagents-code-integration.md)

| # | Status | Ticket | Depends on | Repo |
|---|--------|--------|-----------|------|
| 01 | Ready | [Add `deepagents` platform target to `_PLATFORM_CONFIG`](01-add-deepagents-platform-target.md) | — | graphify |
| 02 | Ready | [Create `skill-deepagents.md` skill variant](02-create-skill-deepagents-variant.md) | 01 | graphify |
| 03 | Ready | [Add `.mcp.json` template and MCP install path](03-mcp-config-template-and-install.md) | 01 | graphify |
| 04 | Ready | [Add `graphify` to deepagents-code safe shell commands](04-add-graphify-to-safe-shell-commands.md) | — | deepagents-code |
| 05 | Ready | [Consider `/graphify` top-level slash alias](05-graphify-top-level-slash-alias.md) | 02, 04 | deepagents-code |
| 06 | Ready | [Add deepagents PreToolUse hook equivalent](06-deepagents-pretooluse-hook.md) | 01 | graphify |
| 07 | Ready | [Integration tests and install documentation](07-integration-tests-and-docs.md) | 01, 02, 03, 04 | both |

**Sequencing:** 01 and 04 can start in parallel. 02 and 03 follow 01. 05 follows 02 and 04. 06 follows 01. 07 is the closer and depends on all prior tickets.
