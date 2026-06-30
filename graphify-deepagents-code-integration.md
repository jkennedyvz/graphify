# Graphify + DeepAgents-Code Integration

## Context

graphify is a standalone Python tool (`graphifyy` on PyPI) that turns codebases, docs, PDFs, images, and videos into a persistent, queryable knowledge graph. It ships as a CLI with 30+ subcommands and an optional MCP server exposing 10 tools. graphify currently supports 18+ AI coding assistants through per-platform `SKILL.md` files that are copied into each assistant's config directory by `graphify install`. Each platform has its own skill file variant and install target (e.g., `~/.claude/skills/` for Claude Code, `~/.codex/skills/` for Codex, `~/.agents/skills/` for the generic Agent-Skills spec).

deepagents-code is an AI coding assistant TUI built on LangGraph. It uses a `SkillsMiddleware` that loads skills from up to 7 filesystem directories using the Agent Skills specification (YAML frontmatter in `SKILL.md`). Skills are invoked via `/skill:<name>` slash commands. deepagents-code also supports MCP servers through `.mcp.json` configuration, spawning external tools as subprocesses and exposing their tools to the agent.

The two systems already share compatible skill discovery paths: graphify's `agents` platform writes to `~/.agents/skills/graphify/SKILL.md`, and deepagents-code discovers skills from `~/.agents/skills/` (source #2 in its 7-source precedence). However, graphify has no explicit `deepagents` or `deepagents-code` platform target in its `_PLATFORM_CONFIG` registry, and the SKILL.md instructions invoke graphify via `/graphify` slash commands that deepagents-code does not recognize — deepagents-code uses `/skill:graphify` instead.

## Problem Statement

graphify lacks an explicit integration target for deepagents-code. While the `agents` platform writes to `~/.agents/skills/` which deepagents-code discovers, the skill instructions assume the host assistant supports `/graphify` as a top-level slash command — a convention used by Claude Code and CodeBuddy but not by deepagents-code, which dispatches skills via `/skill:<name>`. Additionally, graphify's PreToolUse hooks (which nudge the agent to query the graph before grepping) are written for Claude Code's settings format and have no equivalent for deepagents-code. The MCP integration path is also undocumented: graphify can run as an MCP server, and deepagents-code can consume MCP servers, but no `.mcp.json` template or installation guidance exists for connecting the two.

## Assumptions

* The existing `agents` platform target in `_PLATFORM_CONFIG` (`graphify/__main__.py:_PLATFORM_CONFIG`) is a sufficient filesystem-level foundation; the integration work adds a `deepagents` target that reuses the same skill content but adjusts the invocation instructions. **Why:** deepagents-code already discovers `~/.agents/skills/` and `~/.deepagents/<agent>/skills/`, so no new discovery mechanism is needed on the deepagents side.

* The Agent Skills specification frontmatter (`name`, `description`) used by graphify's existing SKILL.md files is already compatible with `SkillsMiddleware._parse_skill_metadata` (`libs/deepagents/deepagents/middleware/skills.py:_parse_skill_metadata`). **Why:** both systems follow the same specification (https://agentskills.io/specification), and the `agents` platform SKILL.md already uses compliant frontmatter.

* The `graphify` CLI is installed and available on `$PATH` (via `uv tool install graphifyy` or equivalent) before the skill is invoked. **Why:** the SKILL.md instructions instruct the agent to run `graphify` subcommands via the shell tool; the CLI binary must be resolvable.

* The `graphify` command is permitted by deepagents-code's shell execution policy. By default, `RECOMMENDED_SAFE_SHELL_COMMANDS` (`libs/code/deepagents_code/config.py:RECOMMENDED_SAFE_SHELL_COMMANDS`) does not include `graphify`, so the user must either set `--shell-allow-list=all` or add `graphify` explicitly. **Why:** without shell access, the skill-based integration path cannot execute graphify CLI subcommands.

* The LLM provider configured in deepagents-code has sufficient context window to hold the SKILL.md content plus the agent's working context. **Why:** the full SKILL.md body is injected as a prompt envelope (`libs/code/deepagents_code/skills/invocation.py:build_skill_invocation_envelope`), not progressively disclosed like Claude Code's skill tool.

## Functional Requirements

1. `graphify install --platform deepagents` copies a deepagents-specific SKILL.md to a skill directory that deepagents-code discovers (either `~/.deepagents/<agent>/skills/`, `~/.agents/skills/`, or `.deepagents/skills/` for project scope).
2. The SKILL.md frontmatter conforms to the Agent Skills specification (`name`, `description` fields) so `SkillsMiddleware._parse_skill_metadata` accepts it.
3. The skill is discoverable via `/skill:graphify` in the deepagents-code TUI and appears in autocomplete.
4. When invoked, the skill instructs the agent to run `graphify` CLI subcommands (extract, query, path, explain, update, etc.) via the shell tool.
5. `graphify install --platform deepagents` optionally writes a `.mcp.json` entry for the graphify MCP server so the agent can use graphify's MCP tools (query_graph, get_node, etc.) directly without shell round-trips.
6. The installation optionally installs git hooks (`graphify hook install`) that keep the graph updated on commit/checkout.
7. The skill instructions handle the fast path: if `graphify-out/graph.json` exists, the agent uses `graphify query` directly instead of rebuilding.
8. `graphify uninstall --platform deepagents` removes the skill and MCP config cleanly.

## Non-functional Requirements

### Security

**Tenant isolation**
Not applicable — both graphify and deepagents-code are single-user, local-first tools. No multi-tenant data paths are introduced by this integration.

**Authentication and authorization**
No end-user authentication is required for the skill-based integration path — the skill is a local markdown file loaded from the filesystem. The MCP integration path supports optional API-key authentication on the graphify server side (`graphify/serve.py:_ApiKeyMiddleware`, `GRAPHIFY_API_KEY` env or `--api-key` flag). On the deepagents-code side, project-level `.mcp.json` configs require trust approval (`libs/code/deepagents_code/mcp_trust.py:is_project_mcp_trusted`); untrusted project configs are dropped entirely to prevent SSRF (`libs/code/deepagents_code/mcp_tools.py:resolve_and_load_mcp_tools`).

**Secrets handling**
No secrets are stored by the integration. The optional `GRAPHIFY_API_KEY` is an environment variable read at server startup (`graphify/serve.py:_main`) and is not persisted to disk by graphify. The `.mcp.json` config written by `graphify install` contains only a command path and arguments, not credentials.

**Per-tenant rate limits / quotas**
Not applicable — single-user local tools.

### Service Quality

**Performance**
Graph hot-reload: the MCP server checks `graph.json` mtime+size on every tool call and reloads under a threading lock (`graphify/serve.py:_maybe_reload`). The reload is non-blocking to concurrent callers — the lock is held only during the graph swap, not during file I/O.

Skill discovery: `SkillsMiddleware.before_agent` loads skills once per agent session from 7 source directories (`libs/deepagents/deepagents/middleware/skills.py:SkillsMiddleware.before_agent`). Subsequent model calls read from the cached `SkillsState` — no re-scan per turn. The `/skill:graphify` invocation does a cache lookup first, falling back to a fresh filesystem walk only on cache miss (`libs/code/deepagents_code/app.py:_invoke_skill`).

Graph build: AST-only extraction (no LLM call) is used by watch and git-hook triggered rebuilds (`graphify/watch.py:_rebuild_code`). Full LLM extraction is opt-in via `--mode deep` or the default pipeline.

**Reliability**
Git hook rebuilds run fully detached (`graphify/hooks.py:_detached_launch`) so commit/checkout latency is unaffected. An advisory file lock (`fcntl.flock`) prevents concurrent rebuild pile-ups (`graphify/watch.py:_rebuild_lock`). Pending changes are queued to `.pending_changes` and drained in a late-arrival loop (up to 20 passes) after the rebuild completes (`graphify/watch.py:_drain_pending`).

The MCP server fails open on graph reload errors — a corrupt `graph.json` raises at load time and surfaces as an MCP error response, not a crash.

### Observability

graphify emits CLI-level stderr output during pipeline runs. The MCP server logs via Python `logging` module at the `WARNING` level by default. No structured metrics, distributed tracing, or alerting is present in either system.

deepagents-code logs skill load errors via Python `logging` module (`libs/deepagents/deepagents/middleware/skills.py:logger`). Skill invocation metadata is persisted in `message_kwargs["__skill"]` on the HumanMessage for session replay (`libs/code/deepagents_code/skills/invocation.py:build_skill_invocation_envelope`). No structured metrics or dashboards.

## Logical View

The integration spans two independently packaged Python projects. graphify is a CLI tool and MCP server that builds and serves knowledge graphs. deepagents-code is a LangGraph-based agent TUI that discovers and invokes skills. The two integration paths — skill-based and MCP-based — connect them at different layers.

### Context Diagram

```mermaid
graph LR
  subgraph local["Local Machine"]
    subgraph graphify_system["graphify"]
      cli["graphify CLI<br/>(Python, 30+ subcommands)"]
      mcp_server["graphify-mcp Server<br/>(stdio / HTTP)"]
    end
    subgraph dcode_system["deepagents-code"]
      tui["dcode TUI<br/>(Python, Textual)"]
      agent["LangGraph Agent<br/>(deepagents SDK)"]
    end
  end

  user["User"]
  llm["LLM Provider"]

  user --> tui
  user --> cli
  tui --> agent
  agent --> llm
  agent --> cli
  agent --> mcp_server
```

### Container Diagram

```mermaid
graph LR
  subgraph local["Local Machine"]
    subgraph graphify_system["graphify (graphifyy package)"]
      cli["graphify CLI<br/>(Python)<br/>graphify/__main__.py:main"]
      mcp_server["MCP Server<br/>(Python, mcp SDK)<br/>graphify/serve.py:_build_server"]
      graph_json["graph.json<br/>(NetworkX JSON file)"]
      skill_installer["Skill Installer<br/>graphify/__main__.py:install"]
    end

    subgraph dcode_system["deepagents-code (libs/)"]
      tui["dcode TUI<br/>(Python, Textual)<br/>libs/code/deepagents_code/app.py:DeepAgentsApp"]
      skills_mw["SkillsMiddleware<br/>(deepagents SDK)<br/>libs/deepagents/deepagents/middleware/skills.py:SkillsMiddleware"]
      cmd_registry["Command Registry<br/>libs/code/deepagents_code/command_registry.py:COMMANDS"]
      mcp_client["MCP Client<br/>libs/code/deepagents_code/mcp_tools.py:MCPSessionManager"]
      agent["LangGraph Agent<br/>libs/code/deepagents_code/agent.py:create_cli_agent"]
      langgraph_dev["LangGraph dev Server<br/>libs/code/deepagents_code/server.py:ServerProcess"]
      sqlite["Session DB<br/>(SQLite, aiosqlite)"]
    end

    skill_fs["Skill Filesystem<br/>~/.agents/skills/<br/>~/.deepagents/agent/skills/"]
    mcp_config[".mcp.json<br/>(project or user dir)"]
  end

  user["User"]
  llm["LLM Provider"]

  user --> tui
  user --> cli
  user --> skill_installer
  tui --> cmd_registry
  tui --> langgraph_dev
  langgraph_dev --> agent
  skills_mw --> skill_fs
  skill_installer --> skill_fs
  agent --> llm
  agent --> cli
  agent --> mcp_client
  mcp_client --> mcp_config
  mcp_config --> mcp_server
  mcp_server --> graph_json
  cli --> graph_json
  langgraph_dev --> sqlite
```

### Data Model

The integration relies on two key data contracts: the SKILL.md frontmatter (the contract between graphify's installer and deepagents-code's skill loader) and the graph node/edge schema (the data graphify produces and serves). Neither system uses ORM models — graphify is JSON-file-backed, deepagents-code uses LangGraph's checkpointer for session state.

```mermaid
erDiagram
  SKILL_MD_FRONTMATTER {
    string name PK
    string description
    string license
    string compatibility
    dict metadata
    list allowed_tools
  }
  SKILL_METADATA {
    string path PK
    string name
    string description
    string license
    string compatibility
    dict metadata
    list allowed_tools
    string source
  }
  GRAPH_NODE {
    string id PK
    string label
    string file_type
    string source_file
    string source_location
    int community
  }
  GRAPH_EDGE {
    string source FK
    string target FK
    string relation
    string confidence
    string source_file
  }
  PLATFORM_CONFIG_ENTRY {
    string platform PK
    string skill_file
    string skill_dst
    bool claude_md
    string skill_refs
  }
  SLASH_COMMAND {
    string name PK
    string description
    string bypass_tier
    string argument_hint
    list aliases
  }
  SKILL_MD_FRONTMATTER ||--|| SKILL_METADATA : "parsed into"
  GRAPH_NODE ||--o{ GRAPH_EDGE : "source of"
  GRAPH_NODE ||--o{ GRAPH_EDGE : "target of"
  PLATFORM_CONFIG_ENTRY ||--|| SKILL_MD_FRONTMATTER : "installs"
  SLASH_COMMAND ||--o| SKILL_MD_FRONTMATTER : "dispatches via /skill:name"
```

**SKILL_MD_FRONTMATTER** — Tier 4 (Public)

| Field | Description | Type |
|-------|-------------|------|
| name | Skill identifier, max 64 chars, lowercase alphanumeric + hyphens, must match parent dir name | string |
| description | What the skill does and when to use it, max 1024 chars | string |
| license | License name or reference to bundled license file | string |
| compatibility | Environment requirements, max 500 chars | string |
| metadata | Arbitrary key-value mapping for additional metadata | dict |
| allowed_tools | Tool names the skill recommends using (experimental) | list |

**SKILL_METADATA** — Tier 4 (Public)

| Field | Description | Type |
|-------|-------------|------|
| path | Path to the SKILL.md file on the filesystem | string |
| name | Skill identifier, parsed from frontmatter | string |
| description | What the skill does, parsed from frontmatter | string |
| license | License name, parsed from frontmatter | string |
| compatibility | Environment requirements, parsed from frontmatter | string |
| metadata | Additional metadata, parsed from frontmatter | dict |
| allowed_tools | Recommended tool names, parsed from frontmatter | list |
| source | Origin of the skill: built-in, user, project, or claude (experimental) | string |

**GRAPH_NODE** — Tier 3 (Internal)

| Field | Description | Type |
|-------|-------------|------|
| id | Unique node identifier | string |
| label | Human-readable node name | string |
| file_type | One of: code, document, paper, image, rationale, concept | string |
| source_file | Path to the source file the node was extracted from | string |
| source_location | Line number or location within the source file | string |
| community | Community ID assigned by clustering | int |

**GRAPH_EDGE** — Tier 3 (Internal)

| Field | Description | Type |
|-------|-------------|------|
| source | Source node ID | string |
| target | Target node ID | string |
| relation | Relationship type: calls, imports, uses, etc. | string |
| confidence | One of: EXTRACTED, INFERRED, AMBIGUOUS | string |
| source_file | Path to the file where the relationship was found | string |

**PLATFORM_CONFIG_ENTRY** — Tier 4 (Public)

| Field | Description | Type |
|-------|-------------|------|
| platform | Platform name key in `_PLATFORM_CONFIG` | string |
| skill_file | Source skill markdown file in the graphify package | string |
| skill_dst | Destination path for SKILL.md installation | string |
| claude_md | Whether to also inject a section into CLAUDE.md | bool |
| skill_refs | Reference sidecar bundle name for progressive disclosure | string |

**SLASH_COMMAND** — Tier 4 (Public)

| Field | Description | Type |
|-------|-------------|------|
| name | Canonical command name (e.g., `/skill:graphify`) | string |
| description | Short user-facing description | string |
| bypass_tier | Queue-bypass classification: ALWAYS, CONNECTING, IMMEDIATE_UI, SIDE_EFFECT_FREE, QUEUED | string |
| argument_hint | Placeholder text for autocomplete | string |
| aliases | Alternative command names | list |

## Process View

The integration has two primary interaction paths, each with a distinct sequence of components. The skill-based path (Path A) is the default: the user installs graphify's skill, then invokes it via `/skill:graphify` to run CLI commands. The MCP-based path (Path B) is complementary: graphify runs as a persistent MCP server, and the agent calls its tools directly.

### Skill Installation and Invocation (Path A)

This flow covers `graphify install` writing the SKILL.md to a discovered directory, followed by the user typing `/skill:graphify` in the deepagents-code TUI, which loads the skill and sends its content to the LLM agent. The agent then executes graphify CLI subcommands via the shell tool.

```mermaid
sequenceDiagram
  participant U as User
  participant CLI as graphify CLI
  participant FS as Skill Filesystem
  participant TUI as dcode TUI
  participant SMW as SkillsMiddleware
  participant AG as LangGraph Agent
  participant LLM as LLM Provider

  U->>CLI: graphify install --platform deepagents
  CLI->>FS: Write SKILL.md to ~/.agents/skills/graphify/
  CLI-->>U: Installation complete

  Note over TUI,SMW: Agent startup (later session)
  TUI->>SMW: before_agent — scan 7 source dirs
  SMW->>FS: ls + download SKILL.md files
  SMW-->>TUI: SkillsState (cached metadata)
  TUI->>TUI: build_skill_commands → autocomplete entries

  U->>TUI: /skill:graphify [args]
  TUI->>FS: load_skill_content(SKILL.md path)
  FS-->>TUI: SKILL.md body
  TUI->>AG: build_skill_invocation_envelope + send
  AG->>LLM: System prompt + skill content + user request
  LLM-->>AG: Plan: run graphify CLI commands
  AG->>CLI: graphify query "How does X work?"
  CLI-->>AG: Graph context (text)
  AG->>LLM: Context + question
  LLM-->>AG: Answer
  AG-->>TUI: Response with graph-informed answer
  TUI-->>U: Display answer
```

### MCP Server Integration (Path B)

This flow covers the MCP integration path: graphify runs as an MCP server (stdio transport), deepagents-code discovers it via `.mcp.json`, and the agent calls graphify's MCP tools directly instead of shelling out to the CLI.

```mermaid
sequenceDiagram
  participant U as User
  participant CLI as graphify-mcp entry point
  participant MCP_S as MCP Server
  participant GJ as graph.json
  participant TUI as dcode TUI
  participant MC as MCP Client
  participant AG as LangGraph Agent
  participant LLM as LLM Provider

  U->>CLI: graphify-mcp (stdio)
  CLI->>MCP_S: Start MCP server, load graph.json
  MCP_S->>GJ: Load graph
  GJ-->>MCP_S: NetworkX graph in memory

  Note over TUI,MC: Agent startup
  TUI->>MC: resolve_and_load_mcp_tools
  MC->>MC: Discover .mcp.json configs
  MC->>MC: Trust check (project configs)
  MC->>MCP_S: Spawn subprocess, MCP initialize
  MCP_S-->>MC: Tools registered (query_graph, get_node, etc.)
  MC-->>TUI: LangChain tool wrappers

  U->>TUI: "How does X work?"
  TUI->>AG: Send message
  AG->>LLM: System prompt + tools list
  LLM-->>AG: Call query_graph tool
  AG->>MCP_S: query_graph(question="How does X work?")
  MCP_S->>GJ: Maybe reload (mtime check)
  MCP_S->>GJ: BFS traversal
  GJ-->>MCP_S: Matching subgraph
  MCP_S-->>AG: Graph context (text)
  AG->>LLM: Tool result + question
  LLM-->>AG: Answer
  AG-->>TUI: Response
  TUI-->>U: Display answer
```

### Graph Build Pipeline

This flow covers the core graphify pipeline triggered when the user or agent runs `graphify <path>` for the first time. It crosses 6+ internal modules and optionally calls external LLM APIs.

```mermaid
sequenceDiagram
  participant AG as Agent / User
  participant CLI as graphify CLI
  participant D as detect.py
  participant E as extract.py
  participant B as build.py
  participant C as cluster.py
  participant R as report.py
  participant X as export.py
  participant LLM as LLM Provider (optional)
  participant GJ as graph.json

  AG->>CLI: graphify <path>
  CLI->>D: collect_files(root)
  D-->>CLI: Filtered file list
  CLI->>E: extract(path) per file
  E->>E: Tree-sitter AST parse
  E->>LLM: Optional: semantic labeling
  LLM-->>E: Labels + INFERRED edges
  E-->>CLI: {nodes, edges} dicts
  CLI->>B: build_graph(extractions)
  B-->>CLI: nx.Graph
  CLI->>C: cluster(G)
  C-->>CLI: Graph with community attr
  CLI->>R: analyze + render_report
  R-->>CLI: GRAPH_REPORT.md
  CLI->>X: export(G, out_dir)
  X->>GJ: Write graph.json
  X-->>CLI: graph.html, GRAPH_REPORT.md
  CLI-->>AG: Output written to graphify-out/
```

### Git Hook Auto-Rebuild

This flow covers the detached background rebuild triggered by git post-commit/post-checkout hooks. It crosses 4+ components and runs asynchronously so git operations are not delayed.

```mermaid
sequenceDiagram
  participant GIT as git
  participant HOOK as Hook Script
  participant PY as Python Subprocess
  participant E as extract.py
  participant B as build.py
  participant GJ as graph.json

  GIT->>HOOK: post-commit / post-checkout
  HOOK->>HOOK: Detect Python interpreter (3-probe)
  HOOK->>PY: _detached_launch (start_new_session)
  Note over HOOK: Returns immediately — git is not blocked
  PY->>PY: _rebuild_lock (fcntl.flock, non-blocking)
  PY->>PY: _drain_pending changes
  PY->>E: extract(changed_files only)
  E-->>PY: {nodes, edges}
  PY->>B: build_from_json (preserve semantic nodes)
  B-->>PY: Updated nx.Graph
  PY->>GJ: Write graph.json
  PY->>PY: Late-arrival drain (up to 20 passes)
  PY-->>GJ: Final graph.json
```

### Skill Discovery at Agent Startup

This flow covers the `SkillsMiddleware.before_agent` lifecycle — scanning 7 source directories, parsing YAML frontmatter, and caching skill metadata in agent state.

```mermaid
sequenceDiagram
  participant TUI as dcode TUI
  participant SMW as SkillsMiddleware
  participant BE as FilesystemBackend
  participant FS as Skill Filesystem
  participant ST as Agent State

  TUI->>SMW: before_agent (agent startup)
  SMW->>SMW: Check: skills_metadata in state?
  alt Not cached
    SMW->>BE: _list_skills_with_errors(source_1)
    BE->>FS: ls() — built-in skills dir
    BE->>FS: download_files(SKILL.md)
    FS-->>BE: File content
    BE-->>SMW: SkillMetadata list
    SMW->>BE: _list_skills_with_errors(source_2)
    BE->>FS: ls() — ~/.agents/skills/
    FS-->>BE: graphify/SKILL.md found
    BE-->>SMW: SkillMetadata for graphify
    SMW->>SMW: Merge (last-wins by name)
    SMW->>ST: SkillsStateUpdate (metadata + errors)
  else Already cached
    SMW-->>SMW: Skip — session resume
  end

  Note over SMW,ST: On every model call:
  SMW->>SMW: wrap_model_call — inject skill index into system prompt
  SMW->>ST: Read skills_metadata from state
  SMW-->>ST: Modified ModelRequest with skill list
```

### API Schema

#### `graphify install --platform deepagents [--project]`

Deploy the graphify skill to the deepagents-code skill discovery path.

**Arguments:**
* `--platform deepagents` (required): targets the deepagents-code platform
* `--project` (optional): install to project-local `.deepagents/skills/` instead of user-global `~/.agents/skills/`

**Effects:**
* Copies `skill-agents.md` (or a new `skill-deepagents.md` variant) to the target skill directory as `SKILL.md`
* Optionally copies `references/` sidecar directory for progressive disclosure
* Optionally writes `.mcp.json` entry for the graphify MCP server
* Writes `.graphify_version` stamp file for upgrade detection

**Exit codes:** 0 on success, 1 on error (unknown platform, permission denied)

#### `graphify uninstall --platform deepagents [--purge]`

Remove the graphify skill from the deepagents-code skill discovery path.

**Arguments:**
* `--platform deepagents` (required): targets the deepagents-code platform
* `--purge` (optional): also remove `graphify-out/` directory

**Effects:**
* Removes `SKILL.md` and `references/` from the target skill directory
* Removes `.graphify_version` stamp
* Optionally removes `.mcp.json` graphify entry

**Exit codes:** 0 on success, 1 on error

#### `graphify-mcp --transport stdio`

Start the graphify MCP server in stdio mode for deepagents-code subprocess spawning. This is a separate entry point from the `graphify` CLI, defined in `pyproject.toml:[project.scripts]` as `graphify-mcp = "graphify.serve:_main"`.

**Arguments:**
* `--transport stdio` (default): stdio transport for subprocess mode
* `--transport http`: Streamable HTTP transport (alternative)
* `--api-key <key>`: optional API key for HTTP transport
* `--stateless`: stateless mode for CI/load-balanced deployments

**MCP tools exposed (10):**
* `query_graph(question, mode?, depth?, token_budget?, context_filter?)` — BFS/DFS graph search
* `get_node(label)` — full node details
* `get_neighbors(label, relation_filter?)` — direct neighbors
* `get_community(community_id)` — all nodes in a community
* `god_nodes(top_n?)` — most-connected nodes (default 10)
* `graph_stats()` — node/edge/community counts
* `shortest_path(source, target, max_hops?)` — path between concepts
* `list_prs(base?, repo?)` — open GitHub PRs with graph impact
* `get_pr_impact(pr_number, repo?)` — detailed PR graph impact
* `triage_prs(base?, repo?)` — actionable PRs with blast radius

**MCP resources exposed (6):**
* `graphify://report` — full GRAPH_REPORT.md
* `graphify://stats` — graph statistics
* `graphify://god-nodes` — top 10 connected nodes
* `graphify://surprises` — cross-community connections
* `graphify://audit` — confidence breakdown
* `graphify://questions` — suggested questions

#### `/skill:graphify [args]`

Invoke the graphify skill from the deepagents-code TUI.

**Arguments:**
* `args` (optional): user request appended after the skill body (e.g., a question about the codebase)

**Effects:**
* Loads `SKILL.md` from the discovered skill path
* Wraps content in `SkillInvocationEnvelope` (`libs/code/deepagents_code/skills/invocation.py:build_skill_invocation_envelope`)
* Sends composed prompt to the LangGraph agent
* Agent executes graphify CLI subcommands via the shell tool based on SKILL.md instructions

**Autocomplete:** appears as `/skill:graphify` in the command registry (`libs/code/deepagents_code/command_registry.py:build_skill_commands`)

## Open Questions

* Should the `deepagents` platform target in `_PLATFORM_CONFIG` write to `~/.agents/skills/` (user-global, shared with the generic `agents` target) or to `~/.deepagents/<agent>/skills/` (deepagents-specific, requires knowing the agent name)? **Why it matters:** the chosen path determines whether `graphify install --platform agents` and `graphify install --platform deepagents` are redundant or complementary, and whether the agent name (`deepagents`) needs to be hardcoded or configurable.

* Should a new `skill-deepagents.md` variant be created, or should the existing `skill-agents.md` be adapted to handle both `/graphify` (Claude Code convention) and `/skill:graphify` (deepagents-code convention) invocation styles? **Why it matters:** a separate variant is cleaner but increases maintenance; a unified variant risks confusing the agent with irrelevant invocation instructions.

* Should the `.mcp.json` entry written by `graphify install --platform deepagents` use stdio transport (subprocess, default) or HTTP transport (persistent server)? **Why it matters:** stdio is simpler (no port management, auto-spawned by deepagents-code) but restarts the graph load on every session; HTTP is persistent but requires the user to manage a long-running server process.

* What is the recommended way for users to grant `graphify` shell access in deepagents-code — should the integration document `--shell-allow-list=all` as a prerequisite, or should `graphify` be added to `RECOMMENDED_SAFE_SHELL_COMMANDS` in deepagents-code's config? **Why it matters:** `graphify` is not in the default safe shell command list (`libs/code/deepagents_code/config.py:RECOMMENDED_SAFE_SHELL_COMMANDS`), so the skill-based path will be blocked at agent execution time unless the user changes their shell policy. The choice between documentation-only (graphify side) and code change (deepagents-code side) affects which project owns the fix.

* Should the integration add a `graphify` entry to `_STATIC_SKILL_ALIASES` in deepagents-code so that `/graphify` works as a top-level alias (like `/remember` and `/skill-creator`), or should users strictly use `/skill:graphify`? **Why it matters:** a top-level alias improves discoverability but requires a code change in deepagents-code, not just graphify.

* What is the expected behavior when `graphify-out/graph.json` does not exist and the user invokes `/skill:graphify` with a question? **Why it matters:** the current SKILL.md fast-path skips to `graphify query` only if the graph exists; without it, the agent must run the full pipeline first, which may take minutes for large codebases and consume significant context window.

* Should the MCP integration path be the default (written to `.mcp.json` automatically by `graphify install`) or opt-in (requiring `--mcp` flag)? **Why it matters:** auto-enabling MCP spawns a subprocess per session and requires trust approval for project-level configs; opt-in is safer but requires the user to know about the flag.
