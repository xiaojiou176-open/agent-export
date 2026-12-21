# AGENTS.md — AgentExport

> Local-first Rust CLI archive and governance workbench for AI agent transcripts.
> Architecture layers: `src/connectors/` (source ingestion) → `src/core/` (transcript, archive & governance contracts) → `src/output/` (Markdown/JSON/HTML renderers).

## Pre-Action Safety Invariants

1. **Direct Child Process Only (`docs/reference/host-safety-contract.md`)**: Spawn one directly owned app-server `std::process::Command` child and terminate only that `Child` handle in `Drop`. Keep process/host/desktop-control primitives (`killall`, `pkill`, `kill -9`, `process.kill`, `os.kill`, `killpg`, `osascript`, `System Events`, `AppleEvent`, `loginwindow`, `showForceQuitPanel`, `detached: true`/`.unref()`) out of runtime code.
2. **Launcher Override Validation**: `--app-server-command` accepts direct executables and repo-owned test doubles only; `AppServerLaunchConfig::validate_host_safety()` rejects shell launchers (`sh`, `bash`, `zsh`, `open`, `powershell`), host-control utilities, and inline-eval flags (`python -c`, `node -e`) at both CLI parsing and spawn.
3. **Live Host-Root Protection**: `integrate` and `onboard` materialize assets only into explicit safe targets and reject live host/global roots (`~/.codex`, `~/.claude*`, direct OpenClaw bundle/plugin roots).
4. **Read-Only Doctor & Static Shells**: `doctor integrations` performs zero writes and never triggers a build when falling back to `cargo run` (reports conservative `partial`). Browser archive/reports/evidence shells and the stdio MCP bridge (`scripts/agent-export_mcp.py`) stay read-only and never execute installs or mutations.

## Core Engineering & Truth Invariants

- **Docs Before Code**: Document behavior, boundary, and state changes in `docs/` before implementing; update docs, code, and tests together.
- **Upstream & Truth-Tier Fidelity**: Align Codex canonical export with CodexMonitor (`thread/read` primary; `thread/resume` fallback marked `incomplete`) and official Codex upstream source. Mark `--source local` and `claude-code --session-path` exports `degraded` (archival, not canonical) over the shared core.
- **Format, Retrieval & Corpus Isolation**:
  - Default format is round-based `markdown`; workspace HTML links back to the archive shell while Downloads HTML omits workspace links.
  - `search semantic` requires local model assets and fails explicitly without falling back to lexical search; `search hybrid` reuses the persistent semantic index without altering `search semantic`.
  - Keep artifact directories strictly isolated: transcripts in `.agents/Conversations/`, retrieval reports in `.agents/Search/Reports/`, integration evidence in `.agents/Integration/Reports/` (reports never re-enter transcript/search corpora).
- **Local-First Scope**: Primary front door is CLI quickstart + archive shell proof; local-first GUI/Decision Desk is allowed (Phase 30); hosted/remote search, publish, MCP servers, and browser-side execution stay out of scope.

## Build & Verification Commands

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test                       # Includes tests/host_safety_contract.rs host-safety gate
cargo run -- connectors && cargo run -- scaffold
```

## On-Demand Docs

- `docs/reference/host-safety-contract.md` — full process & `--app-server-command` safety contract
- `docs/reference/surface-semantics.md` — full export, retrieval, corpus, governance, and CLI validation matrix
- `docs/adr/ADR-0001-source-layering.md`, `docs/adr/ADR-0002-codex-first-delivery.md`, `docs/integrations/README.md`, `docs/reference/codexmonitor-export-contract.md`, `docs/README.md`
