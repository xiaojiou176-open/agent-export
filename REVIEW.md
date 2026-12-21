# Diff Review Checklist — AgentExport

1. **Host-Safety & Launcher Boundary**: Verify runtime process cleanup touches only the directly owned `Child` handle, no forbidden kill/desktop primitives entered `src/`, and `--app-server-command` rejects shells, host-control utilities, and inline-eval commands before spawn.
2. **Live Host-Root & Read-Only Doctor**: Confirm `integrate` / `onboard` reject live global roots (`~/.codex`, `~/.claude*`, direct OpenClaw bundle/plugin roots) and `doctor integrations` performs zero writes or implicit Cargo builds.
3. **Truth-Tier & Retrieval Honesty**: Verify Codex `thread/resume` fallback stays `incomplete`, `--source local` and `claude-code` stay `degraded`, and `search semantic` never silently falls back to lexical search.
4. **Corpus & HTML Isolation**: Check that `.agents/Search/Reports/` and `.agents/Integration/Reports/` cannot be re-ingested into transcript/search corpora, Downloads HTML omits workspace-only backlinks, and static HTML shells/MCP bridge remain read-only.
5. **Layering & Local-First Scope**: Ensure `connectors/` (fetch), `core/` (contracts/governance), and `output/` (render) stay cleanly separated and no hosted/remote backend or telemetry path is added.
