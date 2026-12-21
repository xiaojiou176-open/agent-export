# Surface & Archival Semantics (Archived from `AGENTS.md` / `CLAUDE.md`)

> On-demand reference for `AgentExport` product surfaces, truth tiers, artifact isolation, and CLI validation commands.
> Active engineering & host-safety rules live in `AGENTS.md`.

## Product Surfaces & Scope

- **Product Kernel**: Local-first export, archive, search, and repo-local governance workbench for AI agent transcripts.
- **Primary Front Door**: GitHub repo + CLI quickstart (`scaffold` + `connectors` → HTML receipt → `publish archive-index` archive shell proof).
- **Secondary Surfaces** (tracked alongside, not replacing the CLI front door):
  1. Local archive shell & reports shell
  2. Repo-owned integration pack (`integrate`, `doctor integrations`, `onboard`)
  3. Read-only governance stdio MCP bridge (`scripts/agent-export_mcp.py`)
- **Scope Boundary**: Phase 30 permits a local-first GUI / Web UI Decision Desk (`AgentExport ui cockpit`). Hosted/remote semantic search, hosted publish, remote MCP servers, and browser-side execution remain explicit non-goals.

## Source, Format & Retrieval Semantics

- **Codex Canonical Export** (aligned with CodexMonitor):
  - `thread/read` is primary; `thread/resume` is fallback only and marks the export `incomplete`.
  - Round-based `markdown` remains the default output format; output target semantics stay explicit.
- **Codex Local Direct-Read (`--source local`)**:
  - Resolves `thread-id -> sqlite -> rollout_path` or explicit `--rollout-path`.
  - Output is marked `degraded` (archival truth, not canonical truth).
- **Claude Code Connector (`export claude-code --session-path <PATH>`)**:
  - Imports local session JSONL into the shared archive core (not a second Markdown dialect).
  - Output is marked `degraded`.
- **Output Formats (`--format markdown|json|html`)**:
  - `markdown`, `json`, and `html` render over the same typed transcript core.
  - `html` is a static readable transcript document, not an execution shell.
  - Workspace conversations HTML includes a backlink to the local archive shell; Downloads HTML stays free of workspace-only links.
- **Archive & Reports Shells**:
  - `publish archive-index --workspace-root <repo>` scans workspace HTML transcripts, writes `.agents/Conversations/index.html` (metadata filtering + CLI retrieval guidance) and `.agents/Search/Reports/index.html` (report search + kind filtering).
- **Semantic & Hybrid Retrieval**:
  - `search semantic` uses embedding retrieval over the local archive corpus, requires local model assets, and never silently falls back to lexical search.
  - `search hybrid` blends semantic ranking with lexical metadata signals, reuses the persistent semantic index, and does not mutate `search semantic`.
  - `--save-report` writes static HTML retrieval reports under `.agents/Search/Reports/`.

## Integration Pack & Evidence Governance Semantics

- **Launcher Resolution**: `scripts/agent-export_mcp.py` resolves repo-local `target/release/agent-export`, then `target/debug/agent-export`, then `cargo run --manifest-path <repo>/Cargo.toml --bin agent-export --`, unless explicitly overridden by `AGENT_EXPORT_BIN` / `AGENT_EXPORT_ARGS`.
- **Target & Doctor Safety**:
  - `integrate` / `onboard` materialize repo-owned assets into explicit safe targets only and reject live host/global roots (`~/.codex`, `~/.claude*`, direct OpenClaw bundle/plugin roots).
  - `doctor integrations` stays strictly read-only, checks content drift, probes the launcher (reporting conservative `partial` if only `cargo run` fallback exists — never triggering a build), and validates platform-specific shapes (Codex `.codex/config.toml` `command/args`, Claude `.mcp.json` + `CLAUDE.md` + `.claude/commands/*.md`, OpenClaw manifests).
  - OpenClaw ships bundle content / plugin skeletons, not a repo-native runtime.
- **Artifact Corpus Isolation**:
  - `.agents/Conversations/` — transcript HTML/Markdown/JSON exports and archive shell
  - `.agents/Search/Reports/` — search-owned retrieval reports (not transcript inputs)
  - `.agents/Integration/Reports/` — integration-owned evidence (`report.html` + `report.json`, `index.html` + `index.json`, static `platform`/`readiness` facets); never re-ingested into transcript or search corpora.
- **Governance CLI**:
  - `evidence diff`, `evidence gate` (`pass/warn/fail`), `evidence explain`, `evidence baseline list|show|promote`, `evidence policy list|show`, `evidence promote`, `evidence history`, `evidence remediation`, `evidence current`, plus read-only governance MCP tools.

## Full CLI Validation Matrix

```bash
cargo fmt
cargo test
cargo run -- connectors
cargo run -- scaffold
cargo run -- export codex --thread-id <thread-id>
cargo run -- export codex --source local --thread-id <thread-id>
cargo run -- export claude-code --session-path /absolute/path/to/session.jsonl
cargo run -- export codex --thread-id <thread-id> --format json
cargo run -- export claude-code --session-path /absolute/path/to/session.jsonl --format json
cargo run -- export codex --thread-id <thread-id> --format html
cargo run -- export claude-code --session-path /absolute/path/to/session.jsonl --format html
cargo run -- publish archive-index --workspace-root /absolute/path/to/repo
cargo run -- search semantic --workspace-root /absolute/path/to/repo --query "how do I fix login issues"
cargo run -- search hybrid --workspace-root /absolute/path/to/repo --query "thread-1"
cargo run -- search semantic --workspace-root /absolute/path/to/repo --query "how do I fix login issues" --save-report
cargo run -- search hybrid --workspace-root /absolute/path/to/repo --query "thread-1" --save-report
cargo run -- evidence diff --left /absolute/path/to/report-a.json --right /absolute/path/to/report-b.json
cargo run -- evidence gate --baseline /absolute/path/to/report-a.json --candidate /absolute/path/to/report-b.json
cargo run -- evidence explain --report /absolute/path/to/report-b.json
cargo run -- evidence baseline list
cargo run -- evidence baseline show --name codex-main
cargo run -- evidence baseline promote --report /absolute/path/to/report-a.json --name codex-main
cargo run -- evidence policy list
cargo run -- evidence policy show --name codex
cargo run -- evidence promote --candidate /absolute/path/to/report-b.json --baseline-name codex-main
cargo run -- evidence history --baseline-name codex-main
cargo run -- integrate codex --target /absolute/path/to/codex-pack
cargo run -- integrate claude-code --target /absolute/path/to/claude-pack
cargo run -- integrate openclaw --target /absolute/path/to/openclaw-pack
cargo run -- doctor integrations --platform codex --target /absolute/path/to/codex-pack
cargo run -- doctor integrations --platform codex --target /absolute/path/to/codex-pack --explain
cargo run -- doctor integrations --platform codex --target /absolute/path/to/codex-pack --save-report
cargo run -- onboard codex --target /absolute/path/to/codex-pack --save-report
```
