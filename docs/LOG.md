# Log

What shipped and how it was checked, newest first. The `finish-task` skill adds an entry per change.
Repo memory: excluded from the published site.

## 2026-12-22: AI-native repo layout and CI

- **Shipped:** `AGENTS.md` (moved from `CLAUDE.md`, policy kept verbatim), pointers, shared skills,
  `.agents/protected-paths.txt`, `agent-guard` workflow, CODEOWNERS, `ci.yml` (`mkdocs build --strict`),
  `exclude_docs` for the memory files, `docs/PRODUCT.md`, ADR 0001, this log, `evals/README.md`. No page changed.
- **Checked:** `mkdocs build --strict` locally (memory files absent from the built site); `agent_guard.py layout .`
  passes; the public-guard identifier pattern finds nothing in the new files.
