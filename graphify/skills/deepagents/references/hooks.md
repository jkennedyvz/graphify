# graphify reference: commit hook and native AGENTS.md integration

Load this when the user asked to install the post-commit hook or wire graphify into a project's AGENTS.md.

## For git commit hook

Install a post-commit hook that auto-rebuilds the graph after every commit. No background process needed - triggers once per commit, works with any editor.

```bash
graphify hook install    # install
graphify hook uninstall  # remove
graphify hook status     # check
```

After every `git commit`, the hook detects which code files changed (via `git diff HEAD~1`), re-runs AST extraction on those files, and rebuilds `graph.json` and `GRAPH_REPORT.md`. Doc/image changes are ignored by the hook - run `/skill:graphify --update` manually for those.

If a post-commit hook already exists, graphify appends to it rather than replacing it.

---

## For native AGENTS.md integration (DeepAgents-Code)

Run once per project to make graphify always-on in DeepAgents-Code sessions:

```bash
graphify deepagents install
```

This writes a `## graphify` section to the local `AGENTS.md` that instructs DeepAgents-Code to check the graph before answering codebase questions and rebuild it after code changes. No manual `/skill:graphify` needed in future sessions.

> **Note:** DeepAgents-Code does not support Claude Code's PreToolUse hook. After any code file edit, run `graphify update .` before answering architecture questions so the graph stays current.

```bash
graphify deepagents uninstall  # remove the section
```
